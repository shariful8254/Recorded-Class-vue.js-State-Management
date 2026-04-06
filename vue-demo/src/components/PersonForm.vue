<script setup>

const fn=defineModel("fname")
const ln=defineModel("lname")
const age=defineModel("age")



   
    </script>

<template>
<p>
  <label>First Name:<input type="text" v-model="fn"></label>
   <label>Last Name:<input type="text" v-model="ln"></label>
    <label>Age:<input type="number" v-model="age"></label>


</p>

</template>

<style scoped>

</style>