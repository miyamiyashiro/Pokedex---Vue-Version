<script setup>
import { useRouter } from 'vue-router';

const props = defineProps({
  pokemon: {
    type: Object,
    required: true
  }
})

const router = useRouter();

const openDetail = () => {
  router.push(`/pokemon/${props.pokemon.name}`);
}
</script>

<template>
  <div class="pokemon-card" @click="openDetail">
    <img :src="pokemon.image" :alt="`Imagem do ${pokemon.name}`" class="pokemon-image">
    
    <h2 class="pokemon-name">{{ pokemon.name }}</h2>
    
    <p class="pokemon-type">Tipo: {{ pokemon.types }}</p>
    <p class="pokemon-stats">{{ pokemon.stats }}</p>
  </div>
</template>

<style scoped>
.pokemon-card {
  cursor: pointer; 
}
</style>