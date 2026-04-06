<script setup>
const props = defineProps(['fname', 'lname', 'age'])


</script>

<template>
  
<h2>hello {{ fname }} {{ lname }} - {{ age }}</h2>

</template>
<style scoped>
h2{
    color: red;
}

</style>