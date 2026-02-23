<template>
  <div>
    <input type="text" v-model="text">
    <button @click="text = 'hello'">click</button>
  </div>
</template>

<script lang="ts" setup>
const text: Ref<string> = ref('')
</script>

<style>

</style>