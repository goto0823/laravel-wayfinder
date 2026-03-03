<template>
    <div class="flex items-center justify-center min-h-screen">
        <h1 class="text-4xl font-bold">{{ message }}</h1>
    </div>
</template>

<script setup>
import { ref } from 'vue';

const message = ref('Hello Vue + Laravel!');
</script>
