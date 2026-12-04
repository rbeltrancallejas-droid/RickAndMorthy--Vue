<script setup>
import { ref, onMounted } from 'vue'

const characters = ref([])
const search = ref('')
const page = ref(1)
const totalPages = ref(1)
const loading = ref(false)
const error = ref('')

const fetchCharacters = async () => {
  loading.value = true
  error.value = ''
  try {
    const res = await fetch(
      `https://rickandmortyapi.com/api/character/?page=${page.value}&name=${search.value}`
    )
    if (!res.ok) throw new Error('No se encontraron personajes')
    const data = await res.json()
    characters.value = data.results
    totalPages.value = data.info.pages
  } catch (err) {
    characters.value = []
    error.value = err.message
  } finally {
    loading.value = false
  }
}

const handleSearch = () => {
  page.value = 1
  fetchCharacters()
}

const changePage = (newPage) => {
  if (newPage >= 1 && newPage <= totalPages.value) {
    page.value = newPage
    fetchCharacters()
  }
}

onMounted(fetchCharacters)
</script>

<template>
  <div class="container">
    <h1>Rick and Morty - Vue App</h1>

    <div class="search-box">
      <input
        v-model="search"
        @keyup.enter="handleSearch"
        type="text"
        placeholder="Buscar personaje (ej. Rick, Morty)..."
      />
      <button @click="handleSearch">Buscar</button>
    </div>

    <p v-if="loading" class="status">Cargando personajes...</p>
    <p v-if="error" class="status error">{{ error }}</p>

    <div class="grid" v-if="!loading && characters.length">
      <div class="card" v-for="char in characters" :key="char.id">
        <img :src="char.image" :alt="char.name" />
        <div class="card-info">
          <h2>{{ char.name }}</h2>
          <p><strong>Estado:</strong> {{ char.status }}</p>
          <p><strong>Especie:</strong> {{ char.species }}</p>
          <p><strong>Origen:</strong> {{ char.origin.name }}</p>
        </div>
      </div>
    </div>

    <div class="pagination" v-if="characters.length">
      <button @click="changePage(page - 1)" :disabled="page === 1">
        Anterior
      </button>
      <span>Página {{ page }} de {{ totalPages }}</span>
      <button @click="changePage(page + 1)" :disabled="page === totalPages">
        Siguiente
      </button>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 20px;
  font-family: system-ui, sans-serif;
  text-align: center;
}
.search-box {
  margin: 20px 0;
  display: flex;
  justify-content: center;
  gap: 10px;
}
input {
  padding: 10px;
  width: 260px;
  border: 1px solid #ccc;
  border-radius: 6px;
}
button {
  padding: 10px 16px;
  background-color: #42b883;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
  margin-top: 20px;
}
.card {
  background: #1e1e2e;
  color: #fff;
  border-radius: 10px;
  overflow: hidden;
  text-align: left;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
}
.card img {
  width: 100%;
  display: block;
}
.card-info {
  padding: 14px;
}
.card-info h2 {
  margin: 0 0 8px;
  font-size: 1.1rem;
  color: #42b883;
}
.card-info p {
  margin: 4px 0;
  font-size: 0.9rem;
}
.pagination {
  margin-top: 25px;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 15px;
}
.error {
  color: #e74c3c;
}
</style>
