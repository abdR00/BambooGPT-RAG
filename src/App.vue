<template>
  <div :class="['app', theme]">
    <!-- Sidebar -->
    <div :class="['sidebar', { collapsed: sidebarCollapsed }]">
      <div class="sidebar-header">
        <button class="new-chat-btn" @click="startNewChat">
          <i class="fas fa-plus"></i> New chat
        </button>
      </div>

      <div class="chat-history">
        <div
          v-for="chat in chatHistory"
          :key="chat.id"
          :class="['chat-item', { active: currentChatId === chat.id }]"
        >
          <div class="chat-info" @click="loadChat(chat.id)">
            <i class="fas fa-message"></i>
            <span class="chat-title">{{ chat.title }}</span>
          </div>
          <i
            class="fas fa-trash delete-btn"
            title="Delete chat"
            @click.stop="deleteChat(chat.id)"
          ></i>
        </div>

        <div v-if="chatHistory.length" class="clear-all">
          <button @click="clearAllChats">
            <i class="fas fa-trash"></i> Clear all
          </button>
        </div>
      </div>

      <div class="sidebar-footer">
        <div class="sidebar-menu-item" @click="toggleTheme">
          <i :class="theme === 'dark' ? 'fas fa-sun' : 'fas fa-moon'"></i>
          {{ theme === 'dark' ? 'Light mode' : 'Dark mode' }}
        </div>
        <div class="sidebar-menu-item" @click="showUploadModal = true">
          <i class="fas fa-upload"></i> Upload Documents
        </div>
        <div class="sidebar-menu-item" @click="showSettings = true">
          <i class="fas fa-cog"></i> Settings
        </div>
      </div>
    </div>

    <!-- Main Content -->
    <div class="main-content">
      <div class="chat-header">
        <button class="hamburger-menu" @click="toggleSidebar">
          <i class="fas fa-bars"></i>
        </button>
        <h1>Bambo GPT</h1>
        <button
        class="btn btn-secondary health-btn"
        @click="checkHealth"
        :disabled="checkingHealth"
      >
        <i
          v-if="healthStatus === 'healthy'"
          class="fas fa-check-circle"
          style="color: #19c37d;"
        ></i>
        <i
          v-else-if="healthStatus === 'error'"
          class="fas fa-times-circle"
          style="color: #e53935;"
        ></i>
        <i
          v-else
          class="fas fa-heartbeat"
          :class="{ 'fa-pulse': checkingHealth }"
        ></i>
        <span v-if="healthStatus === 'healthy'"> Healthy</span>
        <span v-else-if="healthStatus === 'error'"> Unhealthy</span>
        <span v-else> Health Check</span>
      </button>
      </div>

      <div class="chat-container" ref="chatContainer">
        <!-- Empty state -->
        <div v-if="messages.length === 0" class="welcome-screen">
          <h6 class="welcome-title">Hello, how can I help you?</h6>
          <div class="feature-grid d-flex">
            <div class="feature-card">
              <div class="feature-icon"><i class="fas fa-lightbulb"></i></div>
              <h3 class="feature-title">Examples</h3>
              <div class="feature-examples">
                <div class="feature-example" @click="setPrompt('What documents do you have access to?')">
                  "What documents do you have access to?"
                </div>
                <div class="feature-example" @click="setPrompt('Can you summarize uploaded documents?')">
                  "Can you summarize uploaded documents?"
                </div>
                <div class="feature-example" @click="setPrompt('Find info about machine learning concepts')">
                  "Find info about machine learning concepts"
                </div>
              </div>
            </div>

            <div class="feature-card">
              <div class="feature-icon"><i class="fas fa-bolt"></i></div>
              <h3 class="feature-title">Capabilities</h3>
              <div class="feature-examples">
                <div class="feature-example">Remembers context from your documents</div>
                <div class="feature-example">Provides source-based answers</div>
                <div class="feature-example">Supports multiple file formats</div>
              </div>
            </div>

            <div class="feature-card">
              <div class="feature-icon"><i class="fas fa-exclamation-triangle"></i></div>
              <h3 class="feature-title">Limitations</h3>
              <div class="feature-examples">
                <div class="feature-example">May generate incorrect info</div>
                <div class="feature-example">Limited to uploaded documents</div>
                <div class="feature-example">Cannot browse the internet</div>
              </div>
            </div>
          </div>
        </div>

        <!-- Messages -->
        <div v-else class="messages">
          <div
            v-for="message in messages"
            :key="message.id"
            :class="['message', message.type]"
          >
          <div :class="['message-avatar', message.type === 'user' ? 'user-avatar' : 'bot-avatar']">
              <i :class="message.type === 'user' ? 'fas fa-user' : 'fas fa-robot'"></i>
          </div>
            <div class="message-content">
              <div v-html="formatMessage(message.content)"></div>
              <div class="message-actions">
                <button
                  v-if="message.type === 'bot'"
                  class="icon-btn"
                  title="Copy response"
                  @click="copyToClipboard(message.content, $event)"
                >
                  <i class="fas fa-copy"></i>
                </button>
                <button
                  v-if="message.type === 'user'"
                  class="icon-btn"
                  title="Edit prompt"
                  @click="editUserMessage(message)"
                >
                  <i class="fas fa-pencil-alt"></i>
                </button>
              </div>
            </div>
          </div>
          
        </div>
      </div>

      <!-- Input Area -->
      <div class="input-area">
        <div class="input-container">
          <textarea
            v-model="inputMessage"
            placeholder="Ask Anything ..."
            class="message-input"
            @keydown.enter.prevent="handleEnterKey"
            @input="adjustTextareaHeight"
            ref="messageInput"
          ></textarea>
          <button
            class="send-button"
            :disabled="!inputMessage.trim() || loading"
            @click="sendMessage"
          >
            <i class="fas fa-paper-plane"></i>
          </button>
        </div>
      </div>
    </div>

    <!-- Upload Modal -->
    <div v-if="showUploadModal" class="modal-overlay" @click="showUploadModal = false">
      <div class="modal" @click.stop>
        <h3 style="margin-bottom: 16px;">Upload Documents</h3>
        <div 
          class="upload-area"
          :class="{ dragover: dragOver }"
          @click="() => $refs.fileInput.click()"
          @dragover.prevent="dragOver = true"
          @dragleave.prevent="dragOver = false"
          @drop.prevent="handleFileDrop"
        >
          <i class="fas fa-cloud-upload-alt" style="font-size: 24px; margin-bottom: 8px; opacity: 0.6;"></i>
          <div>Click to upload or drag and drop documents</div>
          <small style="opacity: 0.6;">Supports PDF, TXT, DOCX, and more</small>
          <input 
            ref="fileInput"
            type="file"
            multiple
            accept=".pdf,.txt,.docx,.doc"
            style="display:none"
            @change="handleFileUpload"
          />
        </div>
        <div style="display:flex; gap:8px; justify-content:flex-end; margin-top:16px;">
          <button class="btn btn-secondary" @click="showUploadModal = false">Cancel</button>
        </div>
      </div>
    </div>
    <!-- Confirmation Modal -->
<div v-if="showConfirmModal" class="modal-overlay" @click="showConfirmModal = false">
  <div class="modal confirm-modal" @click.stop>
    <h3>Delete chat?</h3>
    <p style="margin: 10px 0;">{{ confirmMessage }}</p>
    <div class="modal-actions">
      <button class="btn btn-secondary" @click="showConfirmModal = false">Cancel</button>
      <button
        class="btn btn-danger"
        @click="confirmAction(); showConfirmModal = false;"
      >
        Delete
      </button>
    </div>
  </div>
</div>

  </div>
</template>

<script setup>
import { ref, onMounted, nextTick } from 'vue'
import axios from 'axios'
import { marked } from 'marked'
import hljs from 'highlight.js'
import 'highlight.js/styles/github-dark.css'

const theme = ref('dark')
const sidebarCollapsed = ref(false)
const messages = ref([])
const inputMessage = ref('')
const loading = ref(false)
const chatHistory = ref([])
const currentChatId = ref(null)
const showUploadModal = ref(false)
const messageInput = ref(null)
const chatContainer = ref(null)
const dragOver = ref(false)
const healthStatus = ref(null)
const checkingHealth = ref(false)
const showConfirmModal = ref(false)
const confirmAction = ref(null)
const confirmMessage = ref('')



// 👇 Your backend
const apiBaseUrl = 'http://192.168.100.6:5000'

// Markdown + syntax highlight
function formatMessage(content) {
  return marked.parse(content, {
    highlight: (code, lang) => {
      const language = hljs.getLanguage(lang) ? lang : 'plaintext'
      return hljs.highlight(code, { language }).value
    }
  })
}


// 🪄 Inject a Copy button into every code block after rendering
nextTick(() => {
  document.querySelectorAll('pre code').forEach(block => {
    if (!block.parentElement.querySelector('.copy-code-btn')) {
      const btn = document.createElement('button')
      btn.className = 'copy-code-btn'
      btn.innerHTML = '<i class="fas fa-copy"></i>'
      btn.title = 'Copy code'
      btn.onclick = () => {
        navigator.clipboard.writeText(block.textContent)
        btn.innerHTML = '<i class="fas fa-check"></i>'
        setTimeout(() => (btn.innerHTML = '<i class="fas fa-copy"></i>'), 1200)
      }
      block.parentElement.style.position = 'relative'
      block.parentElement.appendChild(btn)
    }
  })
})


onMounted(() => {
  const savedTheme = localStorage.getItem('theme')
  if (savedTheme) theme.value = savedTheme

  const savedChats = localStorage.getItem('chatHistory')
  if (savedChats) chatHistory.value = JSON.parse(savedChats)
})


function toggleTheme() {
  theme.value = theme.value === 'dark' ? 'light' : 'dark'
  localStorage.setItem('theme', theme.value)
}

function toggleSidebar() {
  sidebarCollapsed.value = !sidebarCollapsed.value
}

function setPrompt(prompt) {
  inputMessage.value = prompt
  nextTick(() => messageInput.value?.focus())
}

function copyToClipboard(text, event) {
  navigator.clipboard.writeText(text)
  const btn = event.currentTarget
  btn.innerHTML = '<i class="fas fa-check"></i> Copied!'
  setTimeout(() => (btn.innerHTML = '<i class="fas fa-copy"></i>'), 1200)
}

function editUserMessage(message) {
  inputMessage.value = message.content
  messages.value = messages.value.filter(m => m.id !== message.id)
  nextTick(() => messageInput.value?.focus())
}

async function sendMessage() {
  if (!inputMessage.value.trim() || loading.value) return
  const userMessage = { id: Date.now(), type: 'user', content: inputMessage.value }
  messages.value.push(userMessage)
  const query = inputMessage.value
  inputMessage.value = ''
  loading.value = flase

  try {
    const res = await axios.post(`${apiBaseUrl}/chat`, { query })
    messages.value.push({ id: Date.now() + 1, type: 'bot', content: res.data.response })
  } catch {
    messages.value.push({ id: Date.now() + 1, type: 'bot', content: 'Error connecting to API.' })
  } finally {
    loading.value = false
    scrollToBottom()
  }
}

// 🧠 Create a new chat
function startNewChat() {
  const newChat = {
    id: Date.now(),
    title: 'New Chat',
    messages: []
  }
  chatHistory.value.unshift(newChat) // newest on top
  currentChatId.value = newChat.id
  messages.value = []
  saveChats()
}


// 💾 Save chat history to localStorage
function saveChats() {
  localStorage.setItem('chatHistory', JSON.stringify(chatHistory.value))
}

// 🧾 Load a chat
function loadChat(id) {
  const chat = chatHistory.value.find(c => c.id === id)
  if (chat) {
    currentChatId.value = id
    messages.value = chat.messages || []
  }
}

// ❌ Delete a specific chat
function deleteChat(id) {
  chatHistory.value = chatHistory.value.filter(c => c.id !== id)
  if (currentChatId.value === id) {
    messages.value = []
    currentChatId.value = null
  }
  saveChats()
}

// 🧹 Clear all chats
function clearAllChats() {
  confirmMessage.value = 'This will delete all chat history permanently.'
  confirmAction.value = () => {
    chatHistory.value = []
    messages.value = []
    currentChatId.value = null
    localStorage.removeItem('chatHistory')
  }
  showConfirmModal.value = true
}


// 💬 Save current chat messages after each send
function saveCurrentChat() {
  if (!currentChatId.value) return
  const chat = chatHistory.value.find(c => c.id === currentChatId.value)
  if (chat) {
    chat.messages = messages.value
    saveChats()
  }
}

sendMessage = async function() {
  if (!inputMessage.value.trim() || loading.value) return
  const userMessage = { id: Date.now(), type: 'user', content: inputMessage.value }
  messages.value.push(userMessage)
  const query = inputMessage.value
  inputMessage.value = ''
  loading.value = true

  // ✅ Update chat title dynamically if this is the first message
  const currentChat = chatHistory.value.find(c => c.id === currentChatId.value)
  if (currentChat && (!currentChat.messages || currentChat.messages.length === 0)) {
    const trimmed = query.trim().replace(/\s+/g, ' ')
    currentChat.title =
      trimmed.length > 40 ? trimmed.slice(0, 40) + '…' : trimmed
    saveChats()
  }

  try {
    const res = await axios.post(`${apiBaseUrl}/chat`, { query })
    messages.value.push({
      id: Date.now() + 1,
      type: 'bot',
      content: res.data.response
    })
  } catch {
    messages.value.push({
      id: Date.now() + 1,
      type: 'bot',
      content: 'Error connecting to API.'
    })
  } finally {
    loading.value = false
    scrollToBottom()
    saveCurrentChat()
  }
}




function handleEnterKey(e) {
  if (!e.shiftKey) sendMessage()
}

function adjustTextareaHeight() {
  nextTick(() => {
    if (messageInput.value) {
      messageInput.value.style.height = 'auto'
      messageInput.value.style.height = Math.min(messageInput.value.scrollHeight, 200) + 'px'
    }
  })
}

function scrollToBottom() {
  nextTick(() => {
    if (chatContainer.value)
      chatContainer.value.scrollTop = chatContainer.value.scrollHeight
  })
}

async function handleFileUpload(event) {
  const files = event.target.files
  if (files.length > 0) await uploadFiles(files)
}

async function handleFileDrop(event) {
  dragOver.value = false
  const files = event.dataTransfer.files
  if (files.length > 0) await uploadFiles(files)
}

async function uploadFiles(files) {
  loading.value = true
  try {
    const formData = new FormData()
    Array.from(files).forEach(file => formData.append('files', file))
    await axios.post(`${apiBaseUrl}/upload_files`, formData, {
      headers: { 'Content-Type': 'multipart/form-data' }
    })
    alert(`Successfully uploaded ${files.length} file(s)`)
    showUploadModal.value = false
  } catch {
    alert('Error uploading files. Please try again.')
  } finally {
    loading.value = false
  }
}

async function checkHealth() {
  checkingHealth.value = true
  healthStatus.value = null
  try {
    const res = await axios.get(`${apiBaseUrl}/health`)
    if (res.data.status?.toLowerCase().includes('healthy')) {
      healthStatus.value = 'healthy'
    } else {
      healthStatus.value = 'error'
    }
  } catch {
    healthStatus.value = 'error'
  } finally {
    checkingHealth.value = false
    setTimeout(() => (healthStatus.value = null), 2500) // auto hide
  }
}

</script>

<style scoped>
@import "./assets/style.css";
</style>
