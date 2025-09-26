 <template>
  <div>
    <h1>SUELDO A COMISIÓN</h1>

    <label>Ingrese su sueldo básico:</label>
    <input type="number" v-model.number="sb" /><br /><br />

    <label>Ingrese su monto de ventas:</label>
    <input type="number" v-model.number="mv" /><br /><br />

    <button @click="calcular">Calcular Sueldo Total</button>

    <div v-if="total > 0">
      <p>Sueldo básico: ${{ sb.toFixed(2) }}</p>
      <p>Porcentaje de comisión: {{ (porcentaje * 100).toFixed(1) }}%</p>
      <p>Sueldo total: ${{ total.toFixed(2) }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue"

const sb = ref(0)
const mv = ref(0)
const porcentaje = ref(0)
const total = ref(0)

function calcular() {
  if (mv.value <= 10000) {
    porcentaje.value = 0.02
  } else if (mv.value <= 50000) {
    porcentaje.value = 0.035
  } else if (mv.value <= 100000) {
    porcentaje.value = 0.05
  } else {
    porcentaje.value = 0
  }

  total.value = sb.value + mv.value * porcentaje.value
}
</script>
