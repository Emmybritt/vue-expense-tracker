<script setup>
import AddTrasaction from "./components/AddTrasaction.vue";
import Balance from "./components/Balance.vue";
import Header from "./components/Header.vue";
import IncomeExpenses from "./components/IncomeExpenses.vue";
import TransactionList from "./components/TransactionList.vue";
import { ref, computed, onMounted } from "vue";
import { useToast } from "vue-toastification";

const toast = useToast();

const transactions = ref([]);

//get total income and expenses
const total = computed(() =>
  transactions.value.reduce((acc, transaction) => acc + transaction.amount, 0)
);

onMounted(() => {
  const localStorageTransactions = JSON.parse(
    localStorage.getItem("transactions")
  );
  if (localStorageTransactions && Array.isArray(localStorageTransactions)) {
    transactions.value = localStorageTransactions;
  }
});

//get income
const income = computed(() =>
  transactions.value
    .filter((t) => t.amount > 0)
    .reduce((acc, t) => acc + t.amount, 0)
);

//get expenses
const expenses = computed(() => income.value - total.value);

const addTrasaction = ({ text, amount }) => {
  const id = Math.floor(Math.random() * 10000000);
  transactions.value.push({ id, text, amount });
  toast.success("Transaction added successfully");
  localStorage.setItem("transactions", JSON.stringify(transactions.value));
};

const deleteTransaction = (id) => {
  transactions.value = transactions.value.filter((t) => t.id !== id);
  toast.success("Transaction deleted successfully");
  localStorage.setItem("transactions", JSON.stringify(transactions.value));
};
</script>

<template>
  <Header />
  <div class="container">
    <Balance :total="total" />
    <IncomeExpenses :income="income" :expenses="expenses" />
    <TransactionList
      :deleteTransaction="deleteTransaction"
      :transactions="transactions"
    />
    <AddTrasaction @add-trasaction-emit="addTrasaction" />
  </div>
</template>

<style scoped></style>
