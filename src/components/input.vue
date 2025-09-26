<script setup>
    defineProps({ modelValue: Number, placeholder: String })
    const emit = defineEmits(['update:modelValue'])

    function updateValue(event) {
        emit('update:modelValue', Number(event.target.value))
    }
</script>
<template>
    <input class="container" type="number" :value="modelValue" @input="updateValue">
</template>
<style scoped>
    .container{
        display: flex;
        border-radius: 5px;
        width: 50px;
        margin-bottom: 10px;
    }
</style>
