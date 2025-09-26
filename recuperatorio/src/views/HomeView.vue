<template>
  <h1>KIOSCO</h1>
  <form>
    <label for="P1">Producto 1:</label>
    <input type="number" v-model="P1">
    <label for="P2">Producto 2:</label>
    <input type="number" v-model="P2">
    <label for="P3">Producto 3:</label>
    <input type="number" v-model="P3">
    <input type="button" @click="calcular()" value="calcular">
    <h3>Precio total: ${{ suma }}</h3>
    <label for="pago">Ingrese monto a pagar:</label>
    <input type="number" v-model="pago">
    <input type="button" @click="calculo()" value="calculo">
    <h3>Su vuelto es de: ${{ resta }}</h3>
  </form>
</template>
<script setup>
import { ref } from 'vue';

var P1 = ref ()
var P2 = ref ()
var P3 = ref ()
var suma = ref ("")
var pago = ref ()
var resta = ref ("")

function calcular (){
 suma.value=P1.value+P2.value+P3.value
}
function calculo (){
  resta.value=pago.value-suma.value
}

</script>
