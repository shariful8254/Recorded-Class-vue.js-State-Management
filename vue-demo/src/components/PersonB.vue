<script setup>
import { inject } from 'vue';
const xyz=inject('identity')
</script>

<template>
<p>
    hello {{ xyz.fname }} {{ xyz.lname }}-{{ xyz.age }}
</p>

</template>

<style scoped>
p{
font-size: 30px;
color:red
}

</style>