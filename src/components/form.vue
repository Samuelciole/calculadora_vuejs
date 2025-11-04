
<script setup>
const props = defineProps({
  num: Number,
  num2: Number,
  operacao: String,
  resultado: [Number, String]
})

const emit = defineEmits(['update:num', 'update:num2', 'update:operacao'])
</script>

<template>
  <form>
    <input
      :value="props.num"
      @input="emit('update:num', Number($event.target.value))"
      type="number"
      class="form-control mb-3"
      placeholder="Número 1"
    />

    <input
      :value="props.num2"
      @input="emit('update:num2', Number($event.target.value))"
      type="number"
      class="form-control mb-3"
      placeholder="Número 2"
    />

    <select
      :value="props.operacao"
      @change="emit('update:operacao', $event.target.value)"
      class="form-select mb-3"
    >
      <option>Adição</option>
      <option>Subtração</option>
      <option>Multiplicação</option>
      <option>Divisão</option>
    </select>

    <p><strong>Resultado:</strong> {{ props.resultado }}</p>
  </form>
</template>

<style scoped>
form {
  margin-top: 20px;
}
</style>
