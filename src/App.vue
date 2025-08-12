<!-- Hauptkomponente der Anwendung, wird in main.js eingebunden. Hier die Grundstruktur der App -> Navigation, Footer, Layout -->

<script setup>
// import HelloWorld from './components/HelloWorld.vue'
import Headline from './components/Headline.vue'
import Card from './components/Card.vue'
</script>

<template>
  <Headline msg="To Do" />
  <Card msg="Card" />
</template>

<style scoped>
</style>
