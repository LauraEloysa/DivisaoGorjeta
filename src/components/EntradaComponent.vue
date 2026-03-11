<script setup>
import { useDivisao } from '@/composable/UseDivisao';

const {calculate, tip, bill, people} = useDivisao()

</script>

<template>
        <div class="panel">
                <h2>Entradas</h2>
                <input v-model="bill" class="input" placeholder="Valor" />
                <input v-model="tip" class="input" placeholder="Porcentagem" />
                <input v-model="people" class="input" placeholder="Pessoas" />
                <button class="small-btn" @click="calculate">Calcular</button>
            </div>
</template>