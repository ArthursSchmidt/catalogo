<script setup>
import { ref } from 'vue'
import produtoChild from './components/produtoChild.vue';
import buttonChild from './components/buttonChild.vue';
import { listaProdutos } from './date/produtos';


  const preco = ref(0);
  const posicaoProduto = ref(-1);
  const alterando = ref(false);

function corrigirPreco(idProduto){
  posicaoProduto.value = produtos.value.findIndex(p => p.id === idProduto);
  preco.value = produtos.value[posicaoProduto.value].preco;
  alterando.value = true;
}

function salvarPreco(){
  produtos.value[posicaoProduto.value].preco = preco.value;
  alterando.value = false;
}
</script>

<template>
  <div class="container">
    <ul>
      <li>
      <produtoChild v-for="produto in produtos" :key="produto.id" :id="produto.id" :nome="produto.nome" :preco="produto.preco" :categoria="produto.categoria" @corrigirpreco="corrigirPreco">

      </produtoChild>
      </li>
    </ul>
    <div v-show="alterando">
      <label> preço</label>
      <input type="number" v-model.number="preco">
      <buttonChild @click="salvarPreco">
        Salvar
      </buttonChild>
    </div>
  </div>
</template>

<style scoped>

</style>
