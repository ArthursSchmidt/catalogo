<script setup>
import buttonChild from './buttonChild.vue';
  defineProps(['id' , 'nome' , 'preco' , 'categoria'])
  function teste() {
    alert("hello world")
  }
</script>

<template>
  <li>
    ID: {{ id }} - {{ nome }} - R$ {{ preco }} ({{ categoria }})
    <buttonChild @clique="teste">
      Corrigir Preço
    </buttonChild>
  </li>
</template>

<style scoped>

</style>
