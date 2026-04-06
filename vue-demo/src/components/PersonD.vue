<script setup>
import { person } from '../data/store';


</script>

<template>
<p>
    <label>First Name:<input type="text" v-model="person.fname"></label>
   <label>Last Name:<input type="text" v-model="person.lname"></label>
    <label>Age:<input type="number" v-model="person.age"></label>
   <button class="success" @click="person.print">Print Person</button> 
</p>

</template>

<style scoped>
p{
font-size: 20px;
color:green
}

</style>