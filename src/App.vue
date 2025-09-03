<script lang="ts" setup>
import { ref, onMounted, nextTick } from 'vue'

const languages = [
  { label: '🐍 Python', value: 'Python' },
  { label: '☕ Java', value: 'Java' },
  { label: '🟨 JavaScript', value: 'JavaScript' },
  { label: '🔵 C', value: 'C' },
  { label: '🟦 C++', value: 'C++' }
]
const selectedLanguage = ref('JavaScript')
const code = ref(`function greet(name) {
  console.log("Hola, " + name + "!");
}

greet("Mundo");`)
const output = ref('> La salida de la ejecución aparecerá aquí.')
const numberOfLines = ref<number[]>([1, 2, 3, 4, 5])

const lineNumbersRef = ref<HTMLElement | null>(null)
const textareaRef = ref<HTMLTextAreaElement | null>(null)

const updateLineCount = () => {
  const lines = code.value.split('\n').length
  numberOfLines.value = Array.from({ length: lines }, (_, i) => i + 1)
}

const syncScroll = () => {
  if (textareaRef.value && lineNumbersRef.value) {
    lineNumbersRef.value.scrollTop = textareaRef.value.scrollTop
  }
}

const runCode = () => {
  output.value = `> Ejecutando código en ${selectedLanguage.value.toUpperCase()}...\n\n${code.value}`
}

onMounted(() => {
  updateLineCount()
})
</script>

<template>
  <v-app>
    <v-main class="main-container">
      <!-- Header -->
      <v-row class="header">
        <v-col cols="auto" class="logo-section">
          <v-icon color="#58a6ff" size="32">mdi-code-tags</v-icon>
          <span class="logo-text">CodeRunner</span>
        </v-col>

        <v-col cols="auto" class="header-actions">
          <v-menu>
            <template #activator="{ props }">
              <v-btn
                v-bind="props"
                class="language-selector"
              >
                <span class="language-selector-label">
                  {{ languages.find(lang => lang.value === selectedLanguage)?.label }}
                </span>
                <v-icon end>mdi-chevron-down</v-icon>
              </v-btn>
            </template>
            <v-list class="language-menu">
              <v-list-item
                v-for="lang in languages"
                :key="lang.value"
                @click="selectedLanguage = lang.value"
              >
                <v-list-item-title class="language-option">
                  {{ lang.label }}
                </v-list-item-title>
              </v-list-item>
            </v-list>
          </v-menu>

          <v-btn
            @click="runCode"
            class="run-button"
            elevation="2"
          >
            EJECUTAR
          </v-btn>
        </v-col>
      </v-row>

      <!-- Code Editor -->
      <div class="code-editor">
        <!-- Line Numbers -->
        <div
          ref="lineNumbersRef"
          class="line-numbers"
          aria-hidden="true"
        >
          <div v-for="line in numberOfLines" :key="line" class="line-number">
            {{ line }}
          </div>
        </div>

        <!-- Textarea nativo para código -->
        <textarea
          ref="textareaRef"
          v-model="code"
          @input="updateLineCount"
          @scroll="syncScroll"
          spellcheck="false"
          class="code-textarea"
          rows="15"
        />
      </div>

      <!-- Console Output -->
      <v-card class="console-output" flat>
        <v-card-title class="console-title">
          <v-icon size="18" class="mr-2">mdi-console</v-icon> Consola
        </v-card-title>
        <v-card-text class="console-text">
          {{ output }}
        </v-card-text>
      </v-card>
    </v-main>
  </v-app>
</template>

<style scoped>
.main-container {
  background-color: #0d1117;
  min-height: 100vh;
  padding: 2rem;
  color: white;
  font-family: 'Fira Code', monospace;
}

.header {
  margin-bottom: 1.5rem;
  align-items: center;
  justify-content: space-between;
}

.logo-section {
  display: flex;
  align-items: center;
}

.logo-text {
  color: #58a6ff;
  font-size: 1.25rem;
  font-weight: bold;
  margin-left: 0.5rem;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.language-selector {
  color: white;
  background-color: #21262d;
  border: 1px solid #58a6ff;
  border-radius: 12px;
  min-width: 200px;
  font-weight: bold;
  text-transform: uppercase;
  transition: 0.3s;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.language-selector-label {
  font-size: 0.9rem;
  color: white;
  font-family: monospace;
}

.language-menu {
  background-color: #161b22;
}

.language-option {
  color: black !important;
  font-weight: bold;
  font-family: monospace;
}

.run-button {
  background-color: #2ea043;
  color: white;
  font-weight: bold;
  border-radius: 8px;
  transition: background-color 0.3s;
}

.run-button:hover {
  background-color: #238636;
}

/* Editor con textarea nativo */

.code-editor {
  background-color: #161b22;
  border: 1px solid #30363d;
  display: flex;
  overflow: hidden;
  border-radius: 8px;
  min-height: 400px;
  font-family: 'Fira Code', monospace;
  font-size: 14px;
  line-height: 1.5;
}

.line-numbers {
  width: 40px;
  background-color: #0d1117;
  color: #8b949e;
  font-family: monospace;
  padding: 1rem 0.25rem;
  text-align: right;
  line-height: 1.5;
  overflow-y: auto;
  user-select: none;
}

.line-number {
  font-size: 0.75rem;
  line-height: 1.5;
}

.code-textarea {
  flex-grow: 1;
  background-color: transparent;
  color: #c9d1d9;
  font-family: 'Fira Code', monospace;
  font-size: 14px;
  padding: 1rem;
  border: none;
  outline: none;
  resize: none;
  overflow-y: auto;
  white-space: pre;
  tab-size: 2;
  caret-color: #58a6ff;
  line-height: 1.5;
}

/* Consola */

.console-output {
  background-color: #000;
  color: #39ff14;
  font-family: 'Courier New', monospace;
  border: 1px solid #30363d;
  margin-top: 2rem;
  border-radius: 8px;
  min-height: 250px;
}

.console-title {
  font-weight: bold;
  font-size: 0.95rem;
  border-bottom: 1px solid #444;
  padding: 0.75rem;
}

.console-text {
  white-space: pre-wrap;
  font-size: 0.95rem;
  overflow: auto;
  padding: 1rem;
}
</style>