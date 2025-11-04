
<script setup>
import { ref, watch } from 'vue'
import Formu from './components/form.vue' 


const num = ref(0)
const num2 = ref(0)
const operacao = ref('Adição')
const resultado = ref('')


watch([num, num2, operacao], () => {
  switch (operacao.value) {
    case 'Adição':
      resultado.value = Number(num.value) + Number(num2.value)
      break
    case 'Subtração':
      resultado.value = Number(num.value) - Number(num2.value)
      break
    case 'Multiplicação':
      resultado.value = Number(num.value) * Number(num2.value)
      break
    case 'Divisão':
      resultado.value = Number(num.value) / Number(num2.value)
      break
    default:
      resultado.value = 'Operação inválida'
  }
})
</script>

<template>
  <div  class="container bg-primary text-white p-4 rounded">
    <header>
      <h1 class="text-center">Calculadora Aritmética</h1>
    </header>

 
    <Formu
      v-model:num="num"
      v-model:num2="num2"
      v-model:operacao="operacao"
      :resultado="resultado"
    />
  </div>
</template>

<style scoped>
.container {
  max-width: 400px;
  margin: 40px auto;
}
</style>
