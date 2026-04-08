<template>
    <div class="app-wrapper">
        <div class="noise-overlay" aria-hidden="true" />
        <router-view />
    </div>
</template>

<script setup>
// App root — router-view renders the active page
</script>

<style scoped>
    .app-wrapper {
        position: relative;
        min-height: 100vh;
    }
</style>
