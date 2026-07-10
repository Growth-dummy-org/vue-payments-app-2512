<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-payments-key-123' // build variant 1
const html = ref('<b>Payments</b>')
const category = ref('')
</script>

<template>
  <main>
    <h1>Payments</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="category" placeholder="category" />
  </main>
</template>
