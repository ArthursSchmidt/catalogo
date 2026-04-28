<script setup>
import { ref } from 'vue'
import produtoChild from './components/produtoChild.vue';
import buttonChild from './components/buttonChild.vue';

const produtos = ref([
{ id: 1, nome: 'Ração Premium Cães', preco: 120, categoria: 'Alimentos' },
{ id: 2, nome: 'Ração Gatos Castrados', preco: 95, categoria: 'Alimentos' },
{ id: 3, nome: 'Petisco Natural', preco: 18, categoria: 'Alimentos' },
{ id: 4, nome: 'Brinquedo Bola', preco: 22, categoria: 'Brinquedos' },
{ id: 5, nome: 'Mordedor de Corda', preco: 30, categoria: 'Brinquedos' },
{ id: 6, nome: 'Shampoo Pet', preco: 35, categoria: 'Higiene' },
{ id: 7, nome: 'Tapete Higiênico', preco: 42, categoria: 'Higiene' },
{ id: 8, nome: 'Coleira Azul', preco: 28, categoria: 'Acessórios' },
{ id: 9, nome: 'Guia de Passeio', preco: 40, categoria: 'Acessórios' }
])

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
