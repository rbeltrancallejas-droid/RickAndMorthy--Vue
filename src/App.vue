<script setup>
import { onMounted, ref } from 'vue'

const characters = ref([])
const search = ref('')
const page = ref(1)
const totalPages = ref(1)
const loading = ref(false)
const error = ref('')
let activeRequest

const fetchCharacters = async () => {
  activeRequest?.abort()
  const controller = new AbortController()
  activeRequest = controller
  loading.value = true
  error.value = ''

  const params = new URLSearchParams({
    page: String(page.value),
    name: search.value.trim(),
  })

  try {
    const response = await fetch(
      `https://rickandmortyapi.com/api/character/?${params}`,
      { signal: controller.signal }
    )

    if (response.status === 404) {
      throw new Error('No encontramos personajes con ese nombre. Prueba otra búsqueda.')
    }
    if (!response.ok) {
      throw new Error('No se pudieron cargar los personajes. Inténtalo más tarde.')
    }

    const data = await response.json()
    characters.value = data.results
    totalPages.value = data.info.pages
  } catch (requestError) {
    if (requestError.name === 'AbortError') return

    characters.value = []
    error.value =
      requestError instanceof TypeError
        ? 'No fue posible conectar con la API. Revisa tu conexión e inténtalo de nuevo.'
        : requestError.message
  } finally {
    if (activeRequest === controller) {
      activeRequest = undefined
      loading.value = false
    }
  }
}

const handleSearch = () => {
  page.value = 1
  fetchCharacters()
}

const clearSearch = () => {
  search.value = ''
  handleSearch()
}

const changePage = (newPage) => {
  if (!loading.value && newPage >= 1 && newPage <= totalPages.value) {
    page.value = newPage
    fetchCharacters()
  }
}

const statusClass = (status) => {
  if (status === 'Alive') return 'alive'
  if (status === 'Dead') return 'dead'
  return 'unknown'
}

const statusLabel = (status) => {
  if (status === 'Alive') return 'Vivo'
  if (status === 'Dead') return 'Muerto'
  return 'Desconocido'
}

onMounted(fetchCharacters)
</script>

<template>
  <main class="page-shell">
    <div class="page-content">
      <header class="hero">
        <a
          class="brand"
          href="https://rickandmortyapi.com/"
          target="_blank"
          rel="noreferrer"
          aria-label="Rick and Morty API, abre en una pestaña nueva"
        >
          <span class="brand-mark" aria-hidden="true">R&amp;M</span>
          <span>Multiverso<span class="brand-dot">.</span></span>
        </a>

        <div class="hero-copy">
          <p class="eyebrow"><span class="eyebrow-dot"></span> ARCHIVO INTERDIMENSIONAL</p>
          <h1>Personajes de <span>Rick y Morty</span></h1>
          <p class="hero-description">
            Explora las vidas, especies y dimensiones de quienes habitan este
            universo.
          </p>
        </div>

        <form class="search-panel" role="search" @submit.prevent="handleSearch">
          <label class="sr-only" for="character-search">Buscar personaje por nombre</label>
          <svg
            class="search-icon"
            viewBox="0 0 24 24"
            fill="none"
            aria-hidden="true"
          >
            <circle cx="10.8" cy="10.8" r="6.8" />
            <path d="m16 16 4.5 4.5" />
          </svg>
          <input
            id="character-search"
            v-model="search"
            type="search"
            placeholder="Prueba con Rick, Morty..."
            autocomplete="off"
          />
          <button
            v-if="search"
            class="clear-button"
            type="button"
            aria-label="Limpiar búsqueda"
            @click="clearSearch"
          >
            Limpiar
          </button>
          <button class="search-button" type="submit" :disabled="loading">
            {{ loading ? 'Buscando...' : 'Buscar' }}
          </button>
        </form>

        <p class="api-note">
          Datos en vivo desde
          <a
            href="https://rickandmortyapi.com/documentation"
            target="_blank"
            rel="noreferrer"
          >Rick and Morty API</a>
        </p>
      </header>

      <section
        class="results-section"
        aria-labelledby="results-title"
        :aria-busy="loading"
      >
        <div class="section-heading">
          <div>
            <p class="section-kicker">EL REGISTRO</p>
            <h2 id="results-title">Explora el multiverso</h2>
          </div>
          <span v-if="characters.length && !loading" class="result-count">
            {{ characters.length }} personajes
          </span>
        </div>

        <p v-if="loading" class="message loading-message" role="status">
          <span class="spinner" aria-hidden="true"></span>
          Consultando otras dimensiones...
        </p>

        <div v-else-if="error" class="message error-message" role="alert">
          <span>{{ error }}</span>
          <button type="button" class="retry-button" @click="fetchCharacters">
            Reintentar
          </button>
        </div>

        <div v-else-if="characters.length" class="character-grid">
          <article
            v-for="character in characters"
            :key="character.id"
            class="character-card"
          >
            <div class="character-image-wrap">
              <img
                class="character-image"
                :src="character.image"
                :alt="`Retrato de ${character.name}`"
                loading="lazy"
              />
              <span :class="['status-badge', statusClass(character.status)]">
                <span class="status-dot"></span>
                {{ statusLabel(character.status) }}
              </span>
            </div>
            <div class="character-info">
              <h3>{{ character.name }}</h3>
              <p class="character-species">{{ character.species }}</p>
              <div class="character-origin">
                <span class="origin-label">ORIGEN</span>
                <span class="origin-name">{{ character.origin.name }}</span>
              </div>
            </div>
          </article>
        </div>

        <div v-else class="message empty-message">
          No hay personajes para mostrar por ahora.
        </div>

        <nav
          v-if="characters.length && totalPages > 1"
          class="pagination"
          aria-label="Paginación de personajes"
        >
          <button
            class="page-button"
            type="button"
            :disabled="loading || page === 1"
            @click="changePage(page - 1)"
          >
            <span aria-hidden="true">&larr;</span> Anterior
          </button>
          <span class="page-indicator">
            <span class="page-current">{{ String(page).padStart(2, '0') }}</span>
            <span class="page-divider">/</span>
            {{ String(totalPages).padStart(2, '0') }}
          </span>
          <button
            class="page-button"
            type="button"
            :disabled="loading || page === totalPages"
            @click="changePage(page + 1)"
          >
            Siguiente <span aria-hidden="true">&rarr;</span>
          </button>
        </nav>
      </section>

      <footer class="page-footer">
        <span>Hecho para curiosos de otras dimensiones.</span>
        <span>Rick and Morty API</span>
      </footer>
    </div>
  </main>
</template>

<style scoped>
.page-shell {
  min-height: 100vh;
  overflow: hidden;
  background:
    radial-gradient(ellipse at 50% 0%, rgba(86, 101, 190, 0.18), transparent 42rem),
    #080b14;
}

.page-content {
  width: min(1180px, calc(100% - 48px));
  margin: 0 auto;
}

.hero {
  position: relative;
  padding: 28px 0 70px;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  color: #f4f6fb;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 0.02em;
  text-decoration: none;
}

.brand-mark {
  display: grid;
  width: 38px;
  height: 38px;
  place-items: center;
  border: 1px solid rgba(164, 244, 97, 0.36);
  border-radius: 12px;
  background: rgba(164, 244, 97, 0.1);
  color: #b6fa79;
  font-size: 11px;
  letter-spacing: -0.06em;
}

.brand-dot {
  color: #b6fa79;
}

.hero-copy {
  max-width: 720px;
  margin: 74px auto 34px;
  text-align: center;
}

.eyebrow,
.section-kicker,
.origin-label {
  color: #a7b0c1;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.18em;
}

.eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  margin: 0 0 18px;
  color: #bbf38b;
}

.eyebrow-dot,
.status-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #b6fa79;
  box-shadow: 0 0 12px rgba(182, 250, 121, 0.7);
}

h1 {
  margin: 0;
  color: #f5f7fb;
  font-size: clamp(36px, 6vw, 66px);
  font-weight: 700;
  letter-spacing: -0.055em;
  line-height: 1.04;
}

h1 span {
  color: #b6fa79;
}

.hero-description {
  max-width: 510px;
  margin: 20px auto 0;
  color: #a3adbf;
  font-size: 15px;
  line-height: 1.7;
}

.search-panel {
  display: flex;
  align-items: center;
  gap: 12px;
  width: min(590px, 100%);
  min-height: 64px;
  margin: 0 auto;
  padding: 8px 9px 8px 20px;
  border: 1px solid #30394b;
  border-radius: 16px;
  background: rgba(18, 24, 38, 0.92);
  box-shadow: 0 18px 60px rgba(0, 0, 0, 0.24);
  transition: border-color 160ms ease, box-shadow 160ms ease;
}

.search-panel:focus-within {
  border-color: rgba(182, 250, 121, 0.65);
  box-shadow: 0 0 0 4px rgba(182, 250, 121, 0.08);
}

.search-icon {
  flex: 0 0 20px;
  width: 20px;
  stroke: #8d98ac;
  stroke-width: 1.7;
}

.search-panel input {
  flex: 1;
  width: 100%;
  min-width: 0;
  padding: 8px 0;
  border: 0;
  outline: 0;
  background: transparent;
  color: #f4f6fb;
  font: inherit;
  font-size: 14px;
}

.search-panel input::placeholder {
  color: #778297;
}

.search-panel input::-webkit-search-cancel-button {
  display: none;
}

.search-button,
.clear-button,
.page-button,
.retry-button {
  border: 0;
  cursor: pointer;
  font: inherit;
  font-weight: 650;
  transition: background 160ms ease, color 160ms ease, transform 160ms ease;
}

.search-button {
  min-height: 44px;
  padding: 0 20px;
  border-radius: 11px;
  background: #b6fa79;
  color: #111a0a;
  font-size: 13px;
}

.search-button:hover:not(:disabled) {
  transform: translateY(-1px);
  background: #c9ff97;
}

.search-button:disabled {
  cursor: wait;
  opacity: 0.72;
}

.clear-button {
  padding: 8px 4px;
  background: transparent;
  color: #aab4c6;
  font-size: 12px;
}

.clear-button:hover {
  color: #fff;
}

.api-note {
  margin: 16px 0 0;
  color: #778297;
  font-size: 11px;
  text-align: center;
}

.api-note a {
  color: #a9b5ca;
  text-decoration-color: #667187;
  text-underline-offset: 3px;
}

.api-note a:hover {
  color: #b6fa79;
}

.results-section {
  padding: 32px 0 52px;
  border-top: 1px solid rgba(134, 148, 173, 0.16);
}

.section-heading {
  display: flex;
  align-items: end;
  justify-content: space-between;
  gap: 20px;
  margin-bottom: 24px;
}

.section-kicker {
  margin: 0 0 9px;
  color: #8290a8;
}

h2 {
  margin: 0;
  color: #f1f4fa;
  font-size: clamp(22px, 3vw, 28px);
  letter-spacing: -0.035em;
}

.result-count {
  padding: 7px 11px;
  border: 1px solid rgba(134, 148, 173, 0.22);
  border-radius: 999px;
  color: #aab4c6;
  font-size: 11px;
  white-space: nowrap;
}

.character-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(100%, 240px), 1fr));
  gap: 18px;
}

.character-card {
  overflow: hidden;
  border: 1px solid rgba(134, 148, 173, 0.17);
  border-radius: 16px;
  background: #111725;
  transition: transform 180ms ease, border-color 180ms ease, box-shadow 180ms ease;
}

.character-card:hover {
  transform: translateY(-4px);
  border-color: rgba(182, 250, 121, 0.42);
  box-shadow: 0 16px 38px rgba(0, 0, 0, 0.25);
}

.character-image-wrap {
  position: relative;
  overflow: hidden;
  aspect-ratio: 1.2;
  background: #202a3a;
}

.character-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 350ms ease;
}

.character-card:hover .character-image {
  transform: scale(1.035);
}

.status-badge {
  position: absolute;
  right: 12px;
  bottom: 12px;
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 7px 10px;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 999px;
  background: rgba(8, 11, 20, 0.82);
  color: #e4e9f2;
  font-size: 11px;
  font-weight: 600;
  backdrop-filter: blur(10px);
}

.status-badge .status-dot {
  width: 6px;
  height: 6px;
}

.status-badge.dead .status-dot {
  background: #ff6f79;
  box-shadow: 0 0 10px rgba(255, 111, 121, 0.65);
}

.status-badge.unknown .status-dot {
  background: #aab4c6;
  box-shadow: none;
}

.character-info {
  padding: 17px 17px 18px;
}

h3 {
  overflow: hidden;
  margin: 0;
  color: #f2f5fa;
  font-size: 17px;
  font-weight: 650;
  letter-spacing: -0.02em;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.character-species {
  margin: 5px 0 17px;
  color: #9aa6ba;
  font-size: 12px;
}

.character-origin {
  display: flex;
  flex-direction: column;
  gap: 5px;
  padding-top: 12px;
  border-top: 1px solid rgba(134, 148, 173, 0.14);
}

.origin-label {
  color: #7f8ba0;
  font-size: 9px;
}

.origin-name {
  overflow: hidden;
  color: #d3dae6;
  font-size: 12px;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.message {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  min-height: 150px;
  padding: 24px;
  border: 1px dashed rgba(134, 148, 173, 0.25);
  border-radius: 16px;
  color: #aab4c6;
  font-size: 14px;
  text-align: center;
}

.error-message {
  flex-wrap: wrap;
  color: #ffc0c4;
}

.spinner {
  width: 17px;
  height: 17px;
  border: 2px solid rgba(182, 250, 121, 0.25);
  border-top-color: #b6fa79;
  border-radius: 50%;
  animation: spin 750ms linear infinite;
}

.retry-button {
  padding: 8px 12px;
  border: 1px solid rgba(255, 192, 196, 0.3);
  border-radius: 9px;
  background: transparent;
  color: #ffc0c4;
  font-size: 12px;
}

.retry-button:hover {
  background: rgba(255, 192, 196, 0.08);
}

.pagination {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 22px;
  margin-top: 30px;
}

.page-button {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  min-height: 42px;
  padding: 0 14px;
  border: 1px solid rgba(134, 148, 173, 0.24);
  border-radius: 10px;
  background: #111725;
  color: #e0e6f0;
  font-size: 12px;
}

.page-button:hover:not(:disabled) {
  border-color: rgba(182, 250, 121, 0.5);
  color: #b6fa79;
}

.page-button:disabled {
  cursor: not-allowed;
  opacity: 0.4;
}

.page-indicator {
  color: #8793a8;
  font-size: 12px;
  font-variant-numeric: tabular-nums;
}

.page-current {
  color: #f2f5fa;
  font-weight: 700;
}

.page-divider {
  padding: 0 5px;
  color: #58647a;
}

.page-footer {
  display: flex;
  justify-content: space-between;
  gap: 16px;
  padding: 18px 0 26px;
  border-top: 1px solid rgba(134, 148, 173, 0.14);
  color: #778297;
  font-size: 10px;
}

.page-footer span:last-child {
  color: #99a5b9;
}

.sr-only {
  position: absolute;
  overflow: hidden;
  width: 1px;
  height: 1px;
  padding: 0;
  border: 0;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
}

.search-button:focus-visible,
.clear-button:focus-visible,
.page-button:focus-visible,
.retry-button:focus-visible,
.brand:focus-visible,
.api-note a:focus-visible {
  outline: 2px solid #b6fa79;
  outline-offset: 3px;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

@media (max-width: 640px) {
  .page-content {
    width: min(100% - 32px, 480px);
  }

  .hero {
    padding-top: 20px;
    padding-bottom: 48px;
  }

  .hero-copy {
    margin-top: 62px;
  }

  .hero-description {
    max-width: 380px;
    font-size: 14px;
  }

  .search-panel {
    gap: 8px;
    padding-left: 14px;
  }

  .search-button {
    padding: 0 14px;
  }

  .character-grid {
    gap: 13px;
  }

  .character-info {
    padding: 14px;
  }
}

@media (max-width: 380px) {
  .page-content {
    width: calc(100% - 24px);
  }

  .clear-button {
    font-size: 11px;
  }

  .search-button {
    padding: 0 10px;
  }

  .section-heading {
    align-items: start;
    flex-direction: column;
    gap: 12px;
  }

  .page-footer {
    flex-direction: column;
    gap: 6px;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
  }
}
</style>
