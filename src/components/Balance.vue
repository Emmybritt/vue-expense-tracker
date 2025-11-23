<script setup>
import { defineProps } from "vue";
const { total } = defineProps({
  total: {
    type: Number,
    required: true,
    default: 0,
  },
});
</script>
<template>
  <h4>Your Balance</h4>
  <h1 id="balance">{{ total }}$</h1>
</template>
