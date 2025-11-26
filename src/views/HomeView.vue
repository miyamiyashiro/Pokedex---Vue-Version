<script setup>
import { ref, onMounted } from 'vue';
import { PokemonService } from '../services/PokemonService.js';
import PokemonCard from '../components/PokemonCard.vue';

//dados
// "ref" cria variáveis que o Vue fica vigiando. Se mudarem, a tela atualiza sozinha.
const pokemons = ref([]);      
const searchText = ref("");    
const offset = ref(0);
const limit = 20;

//metodos

const loadList = async () => {
  try {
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
  offset.value += limit; 
  loadList();
  window.scrollTo(0, 0); 
};

const prevPage = () => {
  if (offset.value >= limit) { 
    offset.value -= limit;
    loadList();
    window.scrollTo(0, 0);
  }
};

const searchPokemon = async () => {
  if (!searchText.value.trim()) {
    loadList();
    return;
  }

  try {
    const pokemon = await PokemonService.getPokemonByName(searchText.value.trim());
    pokemons.value = [pokemon]; 
  } catch (error) {
    alert("Pokémon não encontrado!");
  }
};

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
