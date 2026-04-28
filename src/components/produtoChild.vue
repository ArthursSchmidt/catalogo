<script setup>
  import buttonChild from './buttonChild.vue';
    defineProps(['id' , 'nome' , 'preco' , 'categoria'])
    defineEmits(['corrigirpreco'])
</script>

<template>
  <li>
    ID: {{ id }} - {{ nome }} - R$ {{ preco }} ({{ categoria }})
    <buttonChild @clique="$emit('corrigirpreco' , id)">
      Corrigir Preço
    </buttonChild>
  </li>
</template>

<style scoped>

</style>
