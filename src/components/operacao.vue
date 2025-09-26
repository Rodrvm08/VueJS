<script setup>
    defineProps({ modelValue: String })
    const emit = defineEmits(['update:modelValue'])
</script>
<template>
    <select class="container" :value="modelValue" @change="event => emit('update:modelValue', event.target.value)">
        <option value="+">Soma</option>
        <option value="-">Subtração</option>
        <option value="*">Multiplicação </option>
        <option value="/">Divisão</option>
    </select>
</template>
<style scoped>
    .container {
        border-radius: 5px;
    }

    option {
        text-align: center;
    }
</style>