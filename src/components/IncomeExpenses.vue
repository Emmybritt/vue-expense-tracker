<script setup>
import { defineProps } from "vue";

const { income, expenses } = defineProps({
  income: {
    type: Number,
    required: true,
    default: 0,
  },
  expenses: {
    type: Number,
    required: true,
    default: 0,
  },
});
</script>
<template>
  <div class="inc-exp-container">
    <div>
      <h4>Income</h4>
      <p id="money-plus" class="money plus">+${{ income.toFixed(2) }}</p>
    </div>
    <div>
      <h4>Expense</h4>
      <p id="money-minus" class="money minus">-${{ expenses.toFixed(2) }}</p>
    </div>
  </div>
</template>
