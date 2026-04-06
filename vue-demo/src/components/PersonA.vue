<script setup>

import { inject } from 'vue';
import PersonB from './PersonB.vue';
const xyz=inject('identity')
</script>

<template>
<p>
    hello {{ xyz.fname }} {{ xyz.lname }}-{{ xyz.age }}
</p>

<PersonB/>
</template>

<style scoped>


</style>