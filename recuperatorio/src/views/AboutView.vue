<template>
  <h1>INGRESO A INGENERIA EN SISTEMAS</h1>
   <form>
    <label for="F">Ingrse nota de Fisica:</label>
    <input type="number" v-model="notas.F">
    <label for="Q">Ingrese nota de Quimica:</label>
    <input type="number" v-model="notas.Q">
    <label for="M">Ingrse nota de Matematica:</label>
    <input type="number" v-model="notas.M">
    <input type="button" @click="registrar()" value="registrar">

   </form>
   <h1 v-if="F>=7 & Q>=7 & M>=7" >ADMITIDO</h1>

   <h1 v-else>DEBE RECUPERAR</h1>

   <li v-for="d,index in lista" :key="index"
   lista="index+1">
     <h2>Fisica: {{ d.F }}</h2>
     <h2>Quimica: {{ d.Q }}</h2>
     <h2>Matematica: {{ d.M }}</h2>
   </li>
</template>
<script setup>
import { ref } from 'vue';

var notas = ref ({F: "",
                  Q: "",
                  M: ""})
var lista = ref ([])
var estudiantes = ref ("")
var aprobados = ref ("")
var desaprobados = ref ("")

function registrar (){
  lista.value.push (notas.value)
}
</script>
