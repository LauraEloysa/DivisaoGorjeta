<script setup>
import { useDivisao } from '@/composable/UseDivisao';

const {total, tipValue, perPerson, message} = useDivisao();
</script>


<template>
    <div class="panel">
        <h2>Resultado</h2>
        <div class="result">Total: {{ total }}</div>
        <div class="result">Gorjeta: {{ tipValue }}</div>
        <div class="result">Por pessoa: {{ perPerson }}</div>
        <div class="result">{{ message }}</div>
    </div>
</template>