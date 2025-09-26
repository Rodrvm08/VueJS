<script setup>
    import { reactive, computed } from 'vue';
    import Ninput from './input.vue';
    import operacao from './operacao.vue';

    const dados = reactive({
        ValA: 0,
        valB: 0,
        operacao: '+'
    })

    const resultado = computed(() => {
        switch (dados.operacao) {
            case '+':
                return dados.ValA + dados.valB
            case '-':
                return  dados.ValA - dados.valB
            case '*':
                return  dados.ValA * dados.valB
            case '/':
                return  dados.valB !== 0
                ? (dados.ValA / dados.valB).toFixed(2)
                : 'Erro: divisão por 0'
            default:
                return 0
        }
    })

</script>
<template>
    <div class="calculadora">
        <h1>Calculadora</h1>
        <Ninput :modelValue="dados.ValA" @update:modelValue="val => dados.ValA = val" placeholder="Digite o primeiro valor" />
        <Ninput :modelValue="dados.valB" @update:modelValue="val => dados.valB = val" placeholder="Digite o segundo valor" />
        <operacao :modelValue="dados.operacao" @update:modelValue="val => dados.operacao = val" />
        <p><strong>{{ resultado }}</strong></p>
    </div>
</template>
<style scoped>
    .calculadora {
        max-width: 200px;
        margin: auto;
        width: 50%;
        padding: 10px;
        border: solid 5px rebeccapurple;
        border-radius: 10px;
    }

    h1{
        text-align: center;
    }
</style>
