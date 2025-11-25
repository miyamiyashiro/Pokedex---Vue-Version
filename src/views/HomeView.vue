<script setup>
import { ref, onMounted } from 'vue';
import { PokemonService } from '../services/PokemonService.js';
import PokemonCard from '../components/PokemonCard.vue';

// --- DADOS (O Estado da sua aplicação) ---
// "ref" cria variáveis que o Vue fica vigiando. Se mudarem, a tela atualiza sozinha.
const pokemons = ref([]);      // Nossa lista de pokémons (começa vazia)
const searchText = ref("");    // O que está escrito na barra de busca
const offset = ref(0);
const limit = 20;

// --- MÉTODOS (As Ações) ---

// Carrega a lista inicial (Igual ao seu loadPokemonList antigo)
const loadList = async () => {
  try {
    // Passamos o limite e o offset atual
    const list = await PokemonService.getPokemonList(limit, offset.value);
    
    pokemons.value = [];
    for (const item of list) {
      const pokemonDetails = await PokemonService.getPokemonByName(item.name);
      pokemons.value.push(pokemonDetails);
    }
  } catch (error) {
    console.error("Erro ao carregar lista:", error);
  }
};

const nextPage = () => {
  offset.value += limit; // Pula para os próximos 20
  loadList();
  window.scrollTo(0, 0); // Sobe a tela pro topo
};

const prevPage = () => {
  if (offset.value >= limit) { // Só volta se não estiver na primeira página
    offset.value -= limit;
    loadList();
    window.scrollTo(0, 0);
  }
};

// Realiza a busca (Igual ao seu searchPokemon antigo)
const searchPokemon = async () => {
  // Se a busca estiver vazia, recarrega a lista completa
  if (!searchText.value.trim()) {
    loadList();
    return;
  }

  try {
    const pokemon = await PokemonService.getPokemonByName(searchText.value.trim());
    // Atualiza a lista para ter SÓ esse pokémon
    pokemons.value = [pokemon]; 
  } catch (error) {
    alert("Pokémon não encontrado!");
  }
};

// --- CICLO DE VIDA ---
// onMounted é executado assim que a página nasce (substituto do seu DOMContentLoaded)
onMounted(() => {
  loadList();
});
</script>

<template>
  <header>
    <h1>Pokemons maneiros</h1>

    <section class="search-bar">
      <input 
        type="text" 
        v-model="searchText" 
        placeholder="Digite o seu pokemon favorito!"
        @keyup.enter="searchPokemon"
      >
      <button @click="searchPokemon">Buscar</button>
    </section>
  </header>

  <main id="pokemon-list">
    <PokemonCard 
      v-for="item in pokemons" 
      :key="item.name" 
      :pokemon="item" 
    />

    <div class="pagination" v-if="!searchText">
    <button @click="prevPage" :disabled="offset === 0">Anterior</button>
    <button @click="nextPage">Próximo</button>
  </div>
  </main>
</template>

<style scoped>
/* Estilos específicos desta tela, baseados no seu CSS antigo */
header {
  background-color: violet;
  color: black;
  padding: 15px 0;
  text-align: center;
  margin-bottom: 20px;
}

.search-bar {
  margin: 20px auto;
  display: flex;
  justify-content: center;
  gap: 10px;
}

#pokemon-list {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
  margin: 20px;
}

input {
  padding: 10px;
  border-radius: 8px;
  border: 1px solid #ccc;
  width: 250px;
}

button {
  background-color: pink;
  color: black;
  border: none;
  border-radius: 8px;
  padding: 10px 15px;
  cursor: pointer;
}

button:hover {
  background-color: rgb(75, 165, 213);
}
</style>