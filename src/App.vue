<script setup>
import { NConfigProvider, darkTheme } from 'naive-ui'
import ScoreBoard from './components/ScoreBoard.vue'
</script>

<template>
  <NConfigProvider :theme="darkTheme">
    <ScoreBoard />
  </NConfigProvider>
</template>
