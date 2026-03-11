<template>
    <div class="app">
        <h1 class="title">Calculadora de Gorjeta e Divisao</h1>

        <div class="layout">
            <EntradaComponent />
            <ResultadoComponent />
        </div>
    </div>
</template>

<script setup>
  import EntradaComponent from './components/EntradaComponent.vue';
  import ResultadoComponent from './components/ResultadoComponent.vue';
</script>

<style scoped>
@import './assets/css/global.css';
</style>