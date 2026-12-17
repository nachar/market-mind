
<script setup>
import { ref, computed } from 'vue'
import { STOCKS } from '@/global/symbols'

const selected_stocks = ref([])
const loading = ref(false)
const clearing = ref(false)
const progress = ref(0)
const completed_requests = ref(0)
const total_requests = ref(0)
const current_task = ref('')
const notification = ref(null)
const results = ref([])

const REQUEST_INTERVAL = 65_000

const all_selected = computed(() => {
  return STOCKS.length > 0 &&
    selected_stocks.value.length === STOCKS.length
})

const is_busy = computed(() => loading.value || clearing.value)

function toggle_all() {
  selected_stocks.value = all_selected.value
    ? []
    : STOCKS.map(stock => stock.symbol)
}

function toggle_stock(symbol) {
  if (selected_stocks.value.includes(symbol)) {
    selected_stocks.value = selected_stocks.value.filter(
      item => item !== symbol
    )
  } else {
    selected_stocks.value.push(symbol)
  }
}

function delay(ms) {
  return new Promise(resolve => setTimeout(resolve, ms))
}

function format_date(date) {
  const year = date.getFullYear()
  const month = String(date.getMonth() + 1).padStart(2, '0')
  const day = String(date.getDate()).padStart(2, '0')

  return `${year}-${month}-${day}`
}

function get_news_dates() {
  const to = new Date()
  const from = new Date()

  from.setDate(from.getDate() - 7)

  return {
    from: format_date(from),
    to: format_date(to)
  }
}

function show_notification(type, message) {
  notification.value = { type, message }
}

async function clear_database() {
  if (is_busy.value) return

  const confirmed = window.confirm(
    '¿Estás seguro de que quieres limpiar toda la base de datos?'
  )

  if (!confirmed) return

  clearing.value = true
  notification.value = null

  try {
    await $fetch('/api/database/clear/', {
      method: 'DELETE'
    })

    show_notification('success', 'Base de datos limpiada correctamente.')
  } catch (error) {
    console.error('Error limpiando la base de datos:', error)

    show_notification(
      'error',
      error.data?.statusMessage || error.message || 'Error al limpiar la base de datos.'
    )
  } finally {
    clearing.value = false
  }
}

async function populate_database() {
  if (is_busy.value || selected_stocks.value.length === 0) return

  loading.value = true
  notification.value = null
  results.value = []

  completed_requests.value = 0
  total_requests.value = selected_stocks.value.length * 3
  progress.value = 0

  const { from, to } = get_news_dates()

  const selected = STOCKS.filter(stock =>
    selected_stocks.value.includes(stock.symbol)
  )

  const requests = [
    {
      name: 'Histórico anual',
      url: '/api/market/stock-history-year/'
    },
    {
      name: 'Histórico diario',
      url: '/api/market/stock-history-day/'
    },
    {
      name: 'Noticias',
      url: '/api/news/stock-news'
    }
  ]

  try {
    for (const stock of selected) {
      for (const request of requests) {
        current_task.value = `${stock.name} (${stock.symbol}) - ${request.name}`

        try {
          const query = request.name === 'Noticias'
            ? { symbol: stock.symbol, from, to }
            : { symbol: stock.symbol }

          await $fetch(request.url, { query })

          results.value.push({
            symbol: stock.symbol,
            task: request.name,
            status: 'success'
          })
        } catch (error) {
          console.error(
            `Error en ${request.name} para ${stock.symbol}:`,
            error
          )

          results.value.push({
            symbol: stock.symbol,
            task: request.name,
            status: 'error',
            message: error.data?.statusMessage || error.message
          })
        } finally {
          completed_requests.value++
          progress.value = Math.round(
            (completed_requests.value / total_requests.value) * 100
          )
        }

        // Esperar 65 segundos entre requests, no después del último.
        if (completed_requests.value < total_requests.value) {
          await delay(REQUEST_INTERVAL)
        }
      }
    }

    const successful = results.value.filter(
      result => result.status === 'success'
    ).length

    const failed = results.value.filter(
      result => result.status === 'error'
    ).length

    show_notification(
      failed === 0 ? 'success' : 'warning',
      `Proceso terminado. ${successful} requests correctos y ${failed} con errores.`
    )
  } finally {
    loading.value = false
    current_task.value = ''
  }
}
</script>

<template>
  <div class="database-manager">
    <header class="header">
      <div>
        <h2>Market Mind · Database Manager</h2>
        <p>Gestión de datos de mercado y noticias.</p>
      </div>

      <button
        class="button button-danger"
        :disabled="is_busy"
        @click="clear_database"
      >
        {{ clearing ? 'Limpiando...' : 'Limpiar base de datos' }}
      </button>
    </header>

    <section class="stocks-section">
      <div class="section-header">
        <div>
          <h3>Seleccionar acciones</h3>
          <p>
            {{ selected_stocks.length }} de {{ STOCKS.length }} seleccionadas
          </p>
        </div>

        <button
          class="button button-secondary"
          :disabled="is_busy"
          @click="toggle_all"
        >
          {{ all_selected ? 'Deseleccionar todas' : 'Seleccionar todas' }}
        </button>
      </div>

      <div class="stocks-list">
        <label
          v-for="stock in STOCKS"
          :key="stock.symbol"
          class="stock-item"
          :class="{ selected: selected_stocks.includes(stock.symbol) }"
        >
          <input
            type="checkbox"
            :value="stock.symbol"
            :checked="selected_stocks.includes(stock.symbol)"
            :disabled="is_busy"
            @change="toggle_stock(stock.symbol)"
          />

          <span class="stock-symbol">{{ stock.symbol }}</span>
          <span class="stock-name">{{ stock.name }}</span>
        </label>
      </div>

      <button
        class="button button-primary populate-button"
        :disabled="is_busy || selected_stocks.length === 0"
        @click="populate_database"
      >
        {{ loading ? 'Poblando base de datos...' : 'Poblar base de datos' }}
      </button>
    </section>

    <section v-if="loading || results.length" class="progress-section">
      <div class="progress-header">
        <h3>Progreso</h3>
        <strong>{{ progress }}%</strong>
      </div>

      <div class="progress-track">
        <div
          class="progress-bar"
          :style="{ width: `${progress}%` }"
        />
      </div>

      <p class="progress-count">
        {{ completed_requests }} / {{ total_requests }} requests completados
      </p>

      <p v-if="current_task" class="current-task">
        Ejecutando: {{ current_task }}
      </p>

      <div v-if="results.length" class="results">
        <div
          v-for="(result, index) in results"
          :key="`${result.symbol}-${result.task}-${index}`"
          class="result-item"
        >
          <span>
            {{ result.symbol }} · {{ result.task }}
          </span>

          <span
            :class="result.status === 'success' ? 'status-success' : 'status-error'"
          >
            {{ result.status === 'success' ? 'Correcto' : 'Error' }}
          </span>
        </div>
      </div>
    </section>

    <div
      v-if="notification"
      class="notification"
      :class="`notification-${notification.type}`"
    >
      {{ notification.message }}
    </div>
  </div>
</template>

<style scoped>
.database-manager {
  display: flex;
  flex-direction: column;
  gap: 24px;
  padding: 24px;
  color: #e5e7eb;
  background: #111827;
  border: 1px solid #374151;
  border-radius: 12px;
}

.header,
.section-header,
.progress-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

h2, h3, p {
  margin: 0;
}

h2 {
  font-size: 20px;
}

h3 {
  font-size: 16px;
}

.header p,
.section-header p,
.progress-count,
.current-task {
  margin-top: 6px;
  color: #9ca3af;
  font-size: 13px;
}

.button {
  padding: 10px 16px;
  border: 0;
  border-radius: 7px;
  font-weight: 600;
  cursor: pointer;
}

.button:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.button-primary {
  color: white;
  background: #2563eb;
}

.button-secondary {
  color: #e5e7eb;
  background: #374151;
}

.button-danger {
  color: white;
  background: #b91c1c;
}

.stocks-section,
.progress-section {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.stocks-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
  gap: 8px;
  max-height: 420px;
  overflow-y: auto;
  padding: 4px;
}

.stock-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px;
  background: #1f2937;
  border: 1px solid #374151;
  border-radius: 7px;
  cursor: pointer;
}

.stock-item.selected {
  border-color: #3b82f6;
  background: #1e3a5f;
}

.stock-item input {
  accent-color: #3b82f6;
}

.stock-symbol {
  min-width: 62px;
  font-weight: 700;
}

.stock-name {
  overflow: hidden;
  color: #9ca3af;
  font-size: 13px;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.populate-button {
  align-self: flex-start;
}

.progress-track {
  height: 12px;
  overflow: hidden;
  background: #374151;
  border-radius: 10px;
}

.progress-bar {
  height: 100%;
  background: #3b82f6;
  border-radius: 10px;
  transition: width 0.3s ease;
}

.results {
  display: flex;
  flex-direction: column;
  gap: 6px;
  max-height: 240px;
  overflow-y: auto;
}

.result-item {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  padding: 8px 10px;
  background: #1f2937;
  border-radius: 5px;
  font-size: 13px;
}

.status-success {
  color: #4ade80;
}

.status-error {
  color: #f87171;
}

.notification {
  padding: 14px;
  border-radius: 7px;
  font-size: 14px;
}

.notification-success {
  color: #86efac;
  background: #14532d;
}

.notification-warning {
  color: #fde68a;
  background: #713f12;
}

.notification-error {
  color: #fca5a5;
  background: #7f1d1d;
}

@media (max-width: 640px) {
  .header,
  .section-header {
    align-items: flex-start;
    flex-direction: column;
  }

  .button-danger,
  .button-secondary {
    width: 100%;
  }

  .database-manager {
    padding: 16px;
  }
}
</style>
