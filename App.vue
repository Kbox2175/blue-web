<template>
  <div class="app-container">
    <!-- 顶部导航栏 -->
    <header class="app-header">
      <h1>番茄病虫害识别系统</h1>
      <p>基于AI的智能识别与诊断</p>
    </header>

    <!-- 主要内容区域 -->
    <main class="app-main">
      <!-- 左侧：图片上传区域 -->
      <section class="upload-section">
        <h2>上传图片</h2>
        <div class="upload-area" @click="triggerFileInput">
          <input 
            type="file" 
            ref="fileInput" 
            @change="handleFileChange"
            accept="image/*"
            style="display: none"
          />
          <div v-if="!selectedFile" class="upload-placeholder">
            <svg width="64" height="64" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
              <polyline points="7 10 12 15 17 10"/>
              <line x1="12" y1="15" x2="12" y2="3"/>
            </svg>
            <p>点击或拖拽上传图片</p>
          </div>
          <div v-else class="image-preview">
            <img :src="imagePreview" alt="预览图片" />
            <button class="remove-btn" @click="removeFile">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/>
                <line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>
        </div>
        <div class="button-group">
          <button 
            class="btn btn-primary" 
            @click="identifyDisease" 
            :disabled="!selectedFile || isLoading"
          >
            {{ isLoading ? '识别中...' : '识别病虫害' }}
          </button>
          <button 
            class="btn btn-secondary" 
            @click="chatWithImage" 
            :disabled="!selectedFile || isLoading"
          >
            {{ isLoading ? '分析中...' : '详细分析' }}
          </button>
        </div>
      </section>

      <!-- 右侧：聊天和结果区域 -->
      <section class="chat-section">
        <div class="chat-header">
          <h2>识别结果</h2>
          <button class="clear-btn" @click="clearChat">清空</button>
        </div>
        <div class="chat-messages" ref="chatMessages">
          <div v-for="(message, index) in messages" :key="index" :class="['message', message.type]">
            <div class="message-content">
              {{ message.content }}
            </div>
          </div>
        </div>
        <div class="chat-input">
          <input 
            v-model="inputMessage" 
            @keyup.enter="sendMessage"
            placeholder="输入问题..."
            :disabled="isLoading"
          />
          <button 
            @click="sendMessage" 
            :disabled="!inputMessage || isLoading"
          >
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="22" y1="2" x2="11" y2="13"/>
              <polygon points="22 2 15 22 11 13 2 9 22 2"/>
            </svg>
          </button>
        </div>
      </section>
    </main>

    <!-- 底部信息 -->
    <footer class="app-footer">
      <p>© 2026 番茄病虫害识别系统</p>
    </footer>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'App',
  data() {
    return {
      selectedFile: null,
      imagePreview: '',
      messages: [],
      inputMessage: '',
      isLoading: false
    }
  },
  methods: {
    triggerFileInput() {
      this.$refs.fileInput.click()
    },
    handleFileChange(event) {
      const file = event.target.files[0]
      if (file) {
        this.selectedFile = file
        this.imagePreview = URL.createObjectURL(file)
      }
    },
    removeFile() {
      this.selectedFile = null
      this.imagePreview = ''
      this.$refs.fileInput.value = ''
    },
    async identifyDisease() {
      if (!this.selectedFile) return

      this.isLoading = true
      try {
        const formData = new FormData()
        formData.append('file', this.selectedFile)

        const response = await axios.post('/api/chat/identify', formData, {
          headers: {
            'Content-Type': 'multipart/form-data'
          },
          responseType: 'arraybuffer'
        })

        const result = new TextDecoder('utf-8').decode(response.data)
        this.messages.push({ type: 'bot', content: result })
        this.scrollToBottom()
      } catch (error) {
        this.messages.push({ type: 'bot', content: '识别失败，请重试' })
        console.error('识别错误:', error)
      } finally {
        this.isLoading = false
      }
    },
    async chatWithImage() {
      if (!this.selectedFile) return

      this.isLoading = true
      try {
        const formData = new FormData()
        formData.append('file', this.selectedFile)

        const response = await axios.post('/api/chat/photo', formData, {
          headers: {
            'Content-Type': 'multipart/form-data'
          }
        })

        this.messages.push({ type: 'bot', content: response.data })
        this.scrollToBottom()
      } catch (error) {
        this.messages.push({ type: 'bot', content: '分析失败，请重试' })
        console.error('分析错误:', error)
      } finally {
        this.isLoading = false
      }
    },
    async sendMessage() {
      if (!this.inputMessage) return

      const message = this.inputMessage
      this.messages.push({ type: 'user', content: message })
      this.inputMessage = ''
      this.isLoading = true

      try {
        const response = await axios.post('/api/chat/word', message, {
          headers: {
            'Content-Type': 'application/json'
          }
        })

        this.messages.push({ type: 'bot', content: response.data })
        this.scrollToBottom()
      } catch (error) {
        this.messages.push({ type: 'bot', content: '发送失败，请重试' })
        console.error('发送错误:', error)
      } finally {
        this.isLoading = false
      }
    },
    clearChat() {
      this.messages = []
    },
    scrollToBottom() {
      setTimeout(() => {
        const chatMessages = this.$refs.chatMessages
        if (chatMessages) {
          chatMessages.scrollTop = chatMessages.scrollHeight
        }
      }, 100)
    }
  }
}
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
}

.app-header {
  background: #2c3e50;
  color: white;
  padding: 20px;
  text-align: center;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.app-header h1 {
  margin: 0;
  font-size: 2rem;
  font-weight: 600;
}

.app-header p {
  margin: 5px 0 0 0;
  font-size: 1rem;
  opacity: 0.9;
}

.app-main {
  flex: 1;
  display: flex;
  gap: 20px;
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
  box-sizing: border-box;
}

.upload-section {
  flex: 1;
  min-width: 300px;
  background: white;
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.upload-section h2 {
  margin-top: 0;
  color: #333;
  font-size: 1.5rem;
  margin-bottom: 20px;
}

.upload-area {
  border: 2px dashed #ddd;
  border-radius: 8px;
  padding: 40px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  min-height: 300px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.upload-area:hover {
  border-color: #3498db;
  background: #f8f9fa;
}

.upload-placeholder svg {
  color: #3498db;
  margin-bottom: 16px;
}

.upload-placeholder p {
  color: #666;
  margin: 0;
}

.image-preview {
  position: relative;
  max-width: 100%;
  max-height: 300px;
}

.image-preview img {
  max-width: 100%;
  max-height: 300px;
  border-radius: 8px;
  object-fit: contain;
}

.remove-btn {
  position: absolute;
  top: -10px;
  right: -10px;
  background: #e74c3c;
  color: white;
  border: none;
  border-radius: 50%;
  width: 30px;
  height: 30px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 4px rgba(0,0,0,0.2);
  transition: all 0.3s ease;
}

.remove-btn:hover {
  background: #c0392b;
  transform: scale(1.1);
}

.button-group {
  margin-top: 24px;
  display: flex;
  gap: 12px;
}

.btn {
  flex: 1;
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-primary {
  background: #3498db;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background: #2980b9;
  transform: translateY(-2px);
}

.btn-secondary {
  background: #95a5a6;
  color: white;
}

.btn-secondary:hover:not(:disabled) {
  background: #7f8c8d;
  transform: translateY(-2px);
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

.chat-section {
  flex: 2;
  min-width: 400px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  display: flex;
  flex-direction: column;
}

.chat-header {
  padding: 20px;
  border-bottom: 1px solid #eee;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.chat-header h2 {
  margin: 0;
  color: #333;
  font-size: 1.5rem;
}

.clear-btn {
  background: #ecf0f1;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: all 0.3s ease;
}

.clear-btn:hover {
  background: #bdc3c7;
}

.chat-messages {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.message {
  max-width: 80%;
  padding: 12px 16px;
  border-radius: 18px;
  animation: fadeIn 0.3s ease;
}

.message.user {
  align-self: flex-end;
  background: #3498db;
  color: white;
  border-bottom-right-radius: 4px;
}

.message.bot {
  align-self: flex-start;
  background: #ecf0f1;
  color: #333;
  border-bottom-left-radius: 4px;
}

.chat-input {
  padding: 20px;
  border-top: 1px solid #eee;
  display: flex;
  gap: 12px;
}

.chat-input input {
  flex: 1;
  padding: 12px 16px;
  border: 1px solid #ddd;
  border-radius: 24px;
  font-size: 1rem;
  outline: none;
  transition: all 0.3s ease;
}

.chat-input input:focus {
  border-color: #3498db;
  box-shadow: 0 0 0 2px rgba(52, 152, 219, 0.2);
}

.chat-input button {
  background: #3498db;
  color: white;
  border: none;
  border-radius: 50%;
  width: 48px;
  height: 48px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
}

.chat-input button:hover:not(:disabled) {
  background: #2980b9;
  transform: scale(1.05);
}

.chat-input button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

.app-footer {
  background: #2c3e50;
  color: white;
  padding: 16px;
  text-align: center;
  font-size: 0.9rem;
  opacity: 0.9;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 响应式设计 */
@media (max-width: 768px) {
  .app-main {
    flex-direction: column;
    padding: 10px;
  }

  .upload-section,
  .chat-section {
    min-width: auto;
  }

  .button-group {
    flex-direction: column;
  }
}
</style>
