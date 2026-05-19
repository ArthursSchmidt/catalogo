<script setup>
  import buttonChild from './ButtonChild.vue';
    defineProps(['id' , 'nome' , 'preco' , 'categoria'])
    defineEmits(['corrigirpreco'])
    import { formataPreco } from '@/utils/produtoUtils';
</script>

<template>
  <li>
    ID: {{ id }} - {{ nome }} - R$ {{ formataPreco(preco) }} ({{ categoria }})
    <buttonChild @clique="$emit('corrigirpreco' , id)">
      Corrigir Preço
    </buttonChild>
  </li>
</template>

<style scoped>

</style>
