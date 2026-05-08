<script setup>
import { ref } from 'vue';
import { listaProdutos } from '@/date/produtos';
import { formataPreco } from '@/utils/produtoUtils';
const produtos = ref(listaProdutos)
produtos.value = produtos.value.filter(p => p.categoria === 'Alimentos')
</script>

<template>
<div class="container">
  <h1>
    alimentos
  </h1>
  <div class="produtos">
    <div v-for="produto in produtos" :key="produto.id" class="produto-card">
      <div>
        <h2>
          {{ produto.nome }}
        </h2>
        <p>
          Preço: {{ formataPreco(produto.preco) }}
        </p>
      </div>
      <img :src="produto.imagem" :alt="produto.nome" class="produto.imagem">
    </div>
  </div>
</div>
</template>
<style scoped>

</style>
