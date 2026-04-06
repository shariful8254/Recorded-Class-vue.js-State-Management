<script setup>
import { person } from '../data/store';


</script>

<template>
<p>
    hello {{ person.fname }} {{ person.lname }}-{{ person.age }}
</p>

</template>

<style scoped>
p{
font-size: 30px;
color:blue
}

</style>