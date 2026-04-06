<script setup>
import PersonIdentify from './components/PersonIdentify.vue'
import PersonA from './components/PersonA.vue'
import {reactive, ref,provide} from 'vue'
import Country from './components/Country.vue'
import PersonForm from './components/PersonForm.vue'
import PersonC from './components/PersonC.vue'
import{person} from "./data/store";
import PersonD from './components/PersonD.vue'

//const fn=ref("shariful")
//const ln=ref("islam")

//const age=ref("30")

//const countryName= ref('bangladesh')

//const person=reactive({
  //fname:'jhone',
  //lname:'doe',
 // age:34
//})

//provide('identity',person)

</script>

<template>

  
  <h1>State Management& props</h1>
  <!--
  <h2>props</h2>
 <PersonIdentify fname="jone" lname="doe" age="50"/>
<person-identify fname="jone" lname="doe" age="30"/>
  <person-identify :fname="fn" :lname="ln" :age="age" />

  <p>
    <input type="number" v-model.number="age">
  </p>

  <h2>country = {{ countryName }}</h2>
<p>

 <country v-model="countryName"/>
</p>

<p>
  <h2>Multi v-model</h2>
</p>

<p>
  <PersonForm  v-model:fname="fn" v-model:lname="ln" v-model:age="age"/>
</p>-->

<!--<PersonA/>-->

<P>
First Name={{ person.fname }}<br>
Last Name={{ person.lname }}<br>
Age={{ person.age }}

</P>

<PersonC/>
<PersonD/>
</template>

<style scoped>

</style>
