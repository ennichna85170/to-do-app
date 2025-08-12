<script setup>
import { ref } from 'vue'

defineProps({
  msg: String,
})

const count = ref(0)
</script>

<template>
  <!-- div class="counter">
    <button type="button" @click="count++">count is {{ count }}</button>
  </div -->

  <div class="card">
    <button type="button">add new</button>
  </div>


</template>

<style scoped>
.card {
    height: 12rem;
    background-color:cornflowerblue;
}
</style>
