<script setup>
import { ref, onMounted } from 'vue';
import { useRoute, useRouter } from 'vue-router'; // Ferramentas de navegação
import { PokemonService } from '../services/PokemonService.js';

const route = useRoute();   // Para ler o nome que está na URL
const router = useRouter(); // Para conseguir clicar em "Voltar"
const pokemon = ref(null);  // Começa vazio até carregar
const loading = ref(true);

onMounted(async () => {
  // Pega o nome que passamos na URL (ex: /pokemon/pikachu -> "pikachu")
  const name = route.params.name;
  
  try {
    pokemon.value = await PokemonService.getPokemonByName(name);
  } catch (error) {
    alert("Erro ao carregar detalhes!");
  } finally {
    loading.value = false; // Terminou de carregar
  }
});

const goBack = () => {
  router.push('/'); // Volta para a página inicial
};
</script>

<template>
  <div class="pokemon-detail-container">
    
    <div v-if="pokemon" class="pokemon-detail-card">
      <img :src="pokemon.image" :alt="pokemon.name">
      <h1>{{ pokemon.name }}</h1>
      <p><strong>Tipo:</strong> {{ pokemon.types }}</p>
      <p><strong>Atributos:</strong></p>
      <p>{{ pokemon.stats }}</p>
    </div>

    <div v-else-if="loading">
      <p>Carregando...</p>
    </div>

    <button id="back-btn" @click="goBack">← Voltar</button>

  </div>
</template>

<style scoped>
/* O mesmo estilo do seu detail.js antigo */
.pokemon-detail-container {
  text-align: center;
  margin-top: 40px;
}

.pokemon-detail-card {
  display: inline-block;
  background-color: rgb(163, 210, 235);
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 0 15px rgba(0,0,0,0.2);
  text-align: center;
  width: 300px;
  margin-top: 20px;
}

.pokemon-detail-card img {
  width: 150px;
  height: 150px;
}

#back-btn {
  background-color: violet;
  color: white;
  border: none;
  border-radius: 8px;
  padding: 10px 15px;
  cursor: pointer;
  font-size: 16px;
}
</style>