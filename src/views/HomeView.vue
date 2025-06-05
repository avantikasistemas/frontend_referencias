<template>
  <LayoutView>

    <div class="container">
      
      <div class="header-container">
        <div class="header-left">
          <img class="img-title" :src="logo" :alt="logo">
          <h2>CREACIÓN DE REFERENCIAS</h2>
        </div>
      </div>

      <!-- Checkbox para habilitar el acordeón de productos (ahora primero) -->
      <!-- <div style="margin: 20px 20px 0 20px; display: flex; align-items: center;">
        <input type="checkbox" id="habilitarProductos" v-model="mostrarAcordeonProductos" style="margin-right: 8px;">
        <label for="habilitarProductos" style="margin: 0;">Habilitar productos manualmente</label>
      </div> -->

      <!-- Inputs de archivo y botón cargar, ocultar si el checkbox está activo (ahora después del checkbox) -->
      <div 
        v-if="!mostrarAcordeonProductos"
        style="display: flex; align-items: center; margin: 20px 20px;"
      >
        <input 
          type="file" 
          class="form-control"
          ref="fileInput"
          @change="onFileChange"
          style="margin-right: 10px;"
        >
        <!-- Botón de descargar template a la derecha del input file -->
        <button 
          class="logout-button template-button" 
          style="height: 38px; margin-right: 10px;" 
          @click="descargarArchivo"
        >
          Descargar Template
        </button>
        <button 
          class="logout-button" 
          style="height: 38px; margin-right: 10px;" 
          @click="procesarArchivo"
          :disabled="!archivoSeleccionado || isLoading"
        >
          <span v-if="isLoading" class="spinner"></span>
          <span v-else>Cargar</span>
        </button>
      </div>

      <!-- Tabla de referencias cargadas debajo del input file y botón -->
      <div 
        v-if="!mostrarAcordeonProductos && referencias && referencias.length > 0 && referencias.some(p => 
          p.codigo || p.descripcion || p.generico || p.clase || p.contable ||
          p.grupo || p.subgrupo || p.nit || p.porcentaje_iva || p.costo_unitario ||
          p.maneja_inventario || p.und_1 || p.can_1 || p.und_2 || p.can_2 ||
          p.und_3 || p.can_3 || p.und_vta || p.und_com || p.porcentaje_iva_compra ||
          p.maneja_lotes || p.subgrupo2 || p.subgrupo3 || p.controlado || 
          p.maneja_series || p.codigo_enlace || p.calificacion_abc
        )"
        class="productos-table-scroll"
        style="margin: 0 20px 20px 20px;"
      >
        <table class="table table-bordered">
          <thead>
            <tr>
              <th>Código</th>
              <th>Descripción</th>
              <th>Genérico</th>
              <th>Clase</th>
              <th>Contable</th>
              <th>Grupo</th>
              <th>Subgrupo</th>
              <th>NIT</th>
              <th>% IVA</th>
              <th>Costo Unitario</th>
              <th>Maneja Inventario</th>
              <th>Und 1</th>
              <th>Can 1</th>
              <th>Und 2</th>
              <th>Can 2</th>
              <th>Und 3</th>
              <th>Can 3</th>
              <th>Und Vta</th>
              <th>Und Com</th>
              <th>% IVA Compra</th>
              <th>Maneja Lotes</th>
              <th>Subgrupo2</th>
              <th>Subgrupo3</th>
              <th>Controlado</th>
              <th>Maneja Series</th>
              <th>Código Enlace</th>
              <th>Calificación ABC</th>
              <th>Descripción 2</th>
              <th>Descripción 3</th>
              <th>Eliminar</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(row, idx) in referencias" :key="idx">
              <td>{{ row.codigo }}</td>
              <td>{{ row.descripcion }}</td>
              <td>{{ row.generico }}</td>
              <td>{{ row.clase }}</td>
              <td>{{ row.contable }}</td>
              <td>{{ row.grupo }}</td>
              <td>{{ row.subgrupo }}</td>
              <td>{{ row.nit }}</td>
              <td>{{ row.porcentaje_iva }}</td>
              <td>{{ row.costo_unitario }}</td>
              <td>{{ row.maneja_inventario }}</td>
              <td>{{ row.und_1 }}</td>
              <td>{{ row.can_1 }}</td>
              <td>{{ row.und_2 }}</td>
              <td>{{ row.can_2 }}</td>
              <td>{{ row.und_3 }}</td>
              <td>{{ row.can_3 }}</td>
              <td>{{ row.und_vta }}</td>
              <td>{{ row.und_com }}</td>
              <td>{{ row.porcentaje_iva_compra }}</td>
              <td>{{ row.maneja_lotes }}</td>
              <td>{{ row.subgrupo2 }}</td>
              <td>{{ row.subgrupo3 }}</td>
              <td>{{ row.controlado }}</td>
              <td>{{ row.maneja_series }}</td>
              <td>{{ row.codigo_enlace }}</td>
              <td>{{ row.calificacion_abc }}</td>
              <td>{{ row.descripcion_2 }}</td>
              <td>{{ row.descripcion_3 }}</td>
              <td>
                <button type="button" class="delete-button" @click="eliminarRow(idx)">❌</button>
              </td>
            </tr>
          </tbody>
        </table>
        <div style="margin-top: 16px;">
          <button 
            type="submit" 
            class="submit-button align-start" 
            :disabled="isLoading"
            style="height: 38px; margin-bottom: 10px;"
            @click="guardar_referencias"
          >
            <span v-if="isLoading" class="spinner"></span>
            <span v-else>Registrar Referencias</span>
          </button>
        </div>
      </div>

      <!-- Acordeón de productos solo si el checkbox está activo -->
      <!-- <div v-if="mostrarAcordeonProductos" class="accordion" id="productosAccordion">
          <div class="accordion-item" style="margin: 20px 20px;">
            <h2 class="accordion-header" id="headingProductos">
                <button 
                    class="accordion-button collapsed" 
                    type="button" 
                    data-bs-toggle="collapse" 
                    data-bs-target="#collapseProductos" 
                    aria-expanded="false" 
                    aria-controls="collapseProductos"
                    >
                    Referencias
                </button>
            </h2>
            <div 
                id="collapseProductos" 
                class="accordion-collapse collapse" 
                aria-labelledby="headingProductos" 
                data-bs-parent="#productosAccordion"
            >
                <div class="accordion-body">
                    <div class="filter-container">
                      <div class="form-container">
                          <form @submit.prevent="guardar_referencias" class="form-flex">
                              <div class="acordeon-table-scroll">
                                <table class="table table-bordered">
                                  <thead>
                                    <tr>
                                      <th>Código</th>
                                      <th>Descripción</th>
                                      <th>Genérico</th>
                                      <th>Clase</th>
                                      <th>Contable</th>
                                      <th>Grupo</th>
                                      <th>Subgrupo</th>
                                      <th>NIT</th>
                                      <th>% IVA</th>
                                      <th>Costo Unitario</th>
                                      <th>Maneja Inventario</th>
                                      <th>Und 1</th>
                                      <th>Can 1</th>
                                      <th>Und 2</th>
                                      <th>Can 2</th>
                                      <th>Und 3</th>
                                      <th>Can 3</th>
                                      <th>Und Vta</th>
                                      <th>Und Com</th>
                                      <th>% IVA Compra</th>
                                      <th>Maneja Lotes</th>
                                      <th>Subgrupo2</th>
                                      <th>Subgrupo3</th>
                                      <th>Controlado</th>
                                      <th>Maneja Series</th>
                                      <th>Código Enlace</th>
                                      <th>Calificación ABC</th>
                                      <th>Eliminar</th>
                                    </tr>
                                  </thead>
                                  <tbody>
                                    <tr v-for="(row, index) in referencias" :key="index">
                                      <td><input type="text" class="input-field" v-model="row.codigo" /></td>
                                      <td><input type="text" class="input-field" v-model="row.descripcion" /></td>
                                      <td><input type="text" class="input-field" v-model="row.generico" /></td>
                                      <td><input type="text" class="input-field" v-model="row.clase" /></td>
                                      <td><input type="text" class="input-field" v-model="row.contable" /></td>
                                      <td><input type="text" class="input-field" v-model="row.grupo" /></td>
                                      <td><input type="text" class="input-field" v-model="row.subgrupo" /></td>
                                      <td><input type="text" class="input-field" v-model="row.nit" /></td>
                                      <td><input type="text" class="input-field" v-model="row.porcentaje_iva" /></td>
                                      <td><input type="text" class="input-field" v-model="row.costo_unitario" /></td>
                                      <td><input type="text" class="input-field" v-model="row.maneja_inventario" /></td>
                                      <td><input type="text" class="input-field" v-model="row.und_1" /></td>
                                      <td><input type="text" class="input-field" v-model="row.can_1" /></td>
                                      <td><input type="text" class="input-field" v-model="row.und_2" /></td>
                                      <td><input type="text" class="input-field" v-model="row.can_2" /></td>
                                      <td><input type="text" class="input-field" v-model="row.und_3" /></td>
                                      <td><input type="text" class="input-field" v-model="row.can_3" /></td>
                                      <td><input type="text" class="input-field" v-model="row.und_vta" /></td>
                                      <td><input type="text" class="input-field" v-model="row.und_com" /></td>
                                      <td><input type="text" class="input-field" v-model="row.porcentaje_iva_compra" /></td>
                                      <td><input type="text" class="input-field" v-model="row.maneja_lotes" /></td>
                                      <td><input type="text" class="input-field" v-model="row.subgrupo2" /></td>
                                      <td><input type="text" class="input-field" v-model="row.subgrupo3" /></td>
                                      <td><input type="text" class="input-field" v-model="row.controlado" /></td>
                                      <td><input type="text" class="input-field" v-model="row.maneja_series" /></td>
                                      <td><input type="text" class="input-field" v-model="row.codigo_enlace" /></td>
                                      <td><input type="text" class="input-field" v-model="row.calificacion_abc" /></td>
                                      <td>
                                        <button type="button" class="delete-button" @click="eliminarRow(index)">❌</button>
                                      </td>
                                    </tr>
                                  </tbody>
                                </table>
                              </div>
                              <hr>
                              <div style="margin-top: 16px;">
                                <button 
                                  class="round-button" 
                                  style="position:static; width:40px; height:40px; font-size:18px;" 
                                  type="button"
                                  @click="agregarRow"
                                >
                                  <i class="fa-solid fa-plus"></i>
                                </button>
                              </div>
                              <div class="column-group">
                                  <button 
                                    type="submit" 
                                    class="submit-button align-start" 
                                    :disabled="isLoading"
                                  >
                                    <span v-if="isLoading" class="spinner"></span>
                                    <span v-else>Registrar Referencias</span>
                                  </button>
                              </div>
                          </form>
                      </div> 
                    </div>
                </div>
            </div>
          </div>
      </div> -->
    </div>

    <!-- Modal de éxito -->
    <div class="modal fade" id="exitoModal" tabindex="-1" aria-labelledby="exitoModalLabel" aria-hidden="true" data-bs-backdrop="static" ref="exitoModal">
        <div class="modal-dialog modal-dialog-centered">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="exitoModalLabel">Modal Registro</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    {{ msg }}
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Cerrar</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal de error -->
    <div class="modal fade" id="errorModal" tabindex="-1" aria-labelledby="errorModalLabel" aria-hidden="true" data-bs-backdrop="static" ref="errorModal">
        <div class="modal-dialog modal-dialog-centered">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="errorModalLabel">Error</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    {{ errorMsg }}
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Cerrar</button>
                </div>
            </div>
        </div>
    </div>

  </LayoutView>

</template>

<script setup>
import apiUrl from "../../config.js";
import LayoutView from '../views/Layouts/LayoutView.vue';
import { ref, onMounted, watch } from "vue";
import { useRouter } from "vue-router";
import axios from "axios";
import { Modal } from 'bootstrap';
import logo from "@/assets/favicon.png";

const referencias = ref(
  [
    {
      "codigo": "",
      "descripcion": "",
      "generico": "",
      "clase": "",
      "contable": "",
      "grupo": "",
      "subgrupo": "",
      "nit": "",
      "porcentaje_iva": "",
      "costo_unitario": "",
      "maneja_inventario": "",
      "und_1": "",
      "can_1": "",
      "und_2": "",
      "can_2": "",
      "und_3": "",
      "can_3": "",
      "und_vta": "",
      "und_com": "",
      "porcentaje_iva_compra": "",
      "maneja_lotes": "",
      "subgrupo2": "",
      "subgrupo3": "",
      "controlado": "",
      "maneja_series": "",
      "codigo_enlace": "",
      "calificacion_abc": "",
      "descripcion_2": "",
      "descripcion_3": ""
    }
  ]
);
const mostrarAcordeonProductos = ref(false);

const modalInstance = ref(null);
const modalErrorInstance = ref(null);

const msg = ref("");
const errorMsg = ref("");

const isLoading = ref(false);

const fileInput = ref(null);
const archivoSeleccionado = ref(null);

const router = useRouter();

// Maneja el cambio de archivo
function onFileChange(event) {
  archivoSeleccionado.value = event.target.files[0] || null;
}

// Procesa el archivo seleccionado
function procesarArchivo() {
  if (archivoSeleccionado.value) {
    isLoading.value = true; // Activa el spinner y desactiva el botón
    const reader = new FileReader();
    reader.onload = async function(e) {
      const base64 = e.target.result.split(',')[1]; // Quita el prefijo data:...
      try {
        const response = await axios.post(
          `${apiUrl}/cargar_archivo`, // Cambia el endpoint si es necesario
          {
            archivo: base64,
            nombre: archivoSeleccionado.value.name
          },
          {
            headers: {
              Accept: "application/json"
            }
          }
        );
        if (response.status === 200) {
          referencias.value = response.data.data;
        }
      } catch (error) {
        console.error('Error al cargar los datos:', error);
        modalErrorInstance.value.show();
        errorMsg.value = error.response.data.message;
      } finally {
        isLoading.value = false; // Desactiva el spinner y habilita el botón
      }
    };
    reader.readAsDataURL(archivoSeleccionado.value);
  } else {
    console.log("No se ha seleccionado ningún archivo.");
  }
}

const guardar_referencias = async () => {
    isLoading.value = true; // Activa el spinner y desactiva el botón
    try {
        const response = await axios.post(
            `${apiUrl}/guardar_referencias`, 
            {
                referencias: referencias.value
            },
            {
                headers: {
                    Accept: "application/json"
                }
            }
        );
        if (response.status === 200) {
            // Cerrar la modal de productos si está activa antes de mostrar la de éxito
            msg.value = response.data.message;
            modalInstance.value.show();
        }
    } catch (error) {
        // Cerrar la modal de productos si está activa antes de mostrar la de error
        console.error('Error al cargar los datos:', error);
        modalErrorInstance.value.show();
        errorMsg.value = error.response.data.message;
    } finally {
        isLoading.value = false; // Desactiva el spinner y habilita el botón
    }
};

function agregarRow() {
    referencias.value.push({
      "codigo": "",
      "descripcion": "",
      "generico": "",
      "clase": "",
      "contable": "",
      "grupo": "",
      "subgrupo": "",
      "nit": "",
      "porcentaje_iva": "",
      "costo_unitario": "",
      "maneja_inventario": "",
      "und_1": "",
      "can_1": "",
      "und_2": "",
      "can_2": "",
      "und_3": "",
      "can_3": "",
      "und_vta": "",
      "und_com": "",
      "porcentaje_iva_compra": "",
      "maneja_lotes": "",
      "ref_anulada": "",
      "subgrupo2": "",
      "subgrupo3": "",
      "controlado": "",
      "maneja_series": "",
      "codigo_enlace": "",
      "calificacion_abc": ""
    });
};

function eliminarRow(index) {
    referencias.value.splice(index, 1);
};



// ✅ Función para descargar el archivo del template excel
const descargarArchivo = () => {
  const link = document.createElement('a');
  link.href = '/template_crear_referencias.xlsx'; // Ruta relativa desde /public
  link.download = 'template_crear_referencias.xlsx'; // Nombre sugerido al descargar
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
};

// ✅ Watcher para mostrarAcordeonProductos
watch(mostrarAcordeonProductos, (nuevoValor) => {
  if (nuevoValor) {
    // Si se habilita el checkbox, reinicia referencias a su estado inicial
    referencias.value = [{
      "codigo": "",
      "descripcion": "",
      "generico": "",
      "clase": "",
      "contable": "",
      "grupo": "",
      "subgrupo": "",
      "nit": "",
      "porcentaje_iva": "",
      "costo_unitario": "",
      "maneja_inventario": "",
      "und_1": "",
      "can_1": "",
      "und_2": "",
      "can_2": "",
      "und_3": "",
      "can_3": "",
      "und_vta": "",
      "und_com": "",
      "porcentaje_iva_compra": "",
      "maneja_lotes": "",
      "ref_anulada": "",
      "subgrupo2": "",
      "subgrupo3": "",
      "controlado": "",
      "maneja_series": "",
      "codigo_enlace": "",
      "calificacion_abc": ""
    }];
  } else {
    // Si se deshabilita el checkbox, limpia el input file
    if (fileInput.value) {
      fileInput.value.value = "";
    }
    archivoSeleccionado.value = null;
  }
});

// ✅ Función mounted que carga información ANTES de que la página renderice
onMounted(() => {
  modalInstance.value = new Modal(exitoModal);
  modalErrorInstance.value = new Modal(errorModal);
});

</script>

<style scoped>

.container {
  max-width: 90%;
  margin: 0 auto;
  padding: 0;
}
.header, .form-container {
  background-color: #ffffff;
  padding: 24px;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
.header h1 {
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 16px;
}
.header-container {
  margin: 20px 20px;
  display: flex;
  align-items: center;
  justify-content: space-between; /* Separa los elementos a los extremos */
}
.header-left {
  display: flex;
  align-items: center; /* Alinea verticalmente la imagen y el título */
  gap: 10px; /* Espaciado entre la imagen y el título */
}
.header-container h2{
  font-size: 1.3rem;
}

/* Nuevo: contenedor para los botones a la derecha */
.header-buttons {
  display: flex;
  gap: 10px; /* Espacio entre los botones */
  align-items: center;
}

.accordion {
  margin-top: 1px;
}

.accordion-button{
    font-size: 14px;
    padding: 10px;
}

.accordion-body .filter-container h2 {
    font-size: 1.2rem;
}

/* Botón redondo */
.round-button {
    position: fixed;
    right: 30px;
    top: 130px;
    width: 60px;
    height: 60px;
    border-radius: 50%;
    background-color: #ffd95e;
    color: white;
    border: none;
    font-size: 24px;
    cursor: pointer;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
    z-index: 1000;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s ease;
}

.round-button:hover {
    background-color: #ffd858;
    transform: scale(1.1);
}

.img-title {
  width: 60px;
  height: 50px;
  margin-right: 10px;
}
.search-input {
  width: 100%;
  padding: 8px;
  border: 1px solid #d1d5db;
  border-radius: 4px;
}
.form-container h2 {
  font-size: 20px;
  font-weight: bold;
  margin-bottom: 16px;
}
.form-flex {
  display: flex;
  flex-direction: column; /* Asegura que las filas se apilen verticalmente */
  gap: 16px; /* Espaciado entre filas */
}
.form-group {
  flex: 1 1 33.3%; /* Cada campo ocupa el 33.3% del ancho */
  min-width: 150px; /* Evita que se vuelvan demasiado pequeños */
}

.form-group:nth-child(2), /* Producto */
.form-group:nth-child(3) { /* Proveedor */
  flex: 2 1 40%; /* Ocupan más espacio proporcionalmente */
}

.form-group label {
  display: block;
  color: #4b5563;
  margin-bottom: 4px;
}


.input-field {
  width: 100%;
  padding: 8px;
  border: 1px solid #d1d5db;
  border-radius: 4px;
}

.submit-button {
  width: 100%;
  margin-top: 10px;
  padding: 10px;
  background: #ffd95e;
  color: black;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
  font-size: 0.9em;
}

.submit-button:hover {
  background: #ffe387;
}

.clean-button {
  margin-top: 10px;
  padding: 10px;
  background: #940404;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
  font-size: 0.9em;
}

.clean-button:hover {
  background: #f84f4f;
}

.container-n {
    width: 80%; /* Igual que el contenedor superior */
    margin: 0 auto; /* Centra horizontalmente el contenedor */
    height: calc(100vh - 120px); /* Ajusta la altura para que la tabla ocupe el espacio restante */
    padding: 16px;
    background-color: #ffffff;
    display: flex;
    flex-direction: column;
    align-self: center;
    overflow: hidden; /* Evita el scroll en toda la página */
}

.h3-title{
  font-size: 1.3rem;
}

.table-container {
    flex-grow: 1; /* Permite que la tabla ocupe todo el espacio restante */
    overflow-y: auto; /* Activa el scroll interno en la tabla */
    max-height: 100%; /* Se ajusta a la altura disponible */
}

table {
    width: 100%;
    border-collapse: collapse;
    position: relative;
}
/* Dejar fija la cabecera */
thead {
    /* position: sticky; */
    top: 0;
    background-color: #e5e7eb; /* Fijar color de fondo para que no sea transparente */
    z-index: 10; /* Asegurar que esté sobre el contenido */
}
th {
    background-color: #fff7dd; /* Nuevo color para el encabezado de la tabla */
    color: black; /* Asegura que el texto sea legible */
}

.modal-body table th {
    background-color: #fff7dd; /* Nuevo color para el encabezado de la tabla dentro del modal */
    color: black; /* Asegura que el texto sea legible */
}

th, td {
    border: 1px solid #e5e7eb;
    padding: 8px;
    text-align: center; /* Centra el texto en la cabecera y las filas */
    font-size: 0.75rem;
}

.no-registros {
    text-align: center;
    font-weight: bold;
    color: #888;
    padding: 16px;
    font-size: 1rem;
}

.row-group {
  display: flex;
  flex-direction: row; /* Mantiene los elementos en la misma fila */
  gap: 16px;
  align-items: flex-end;
  width: 100%; /* Cada fila ocupa el ancho completo */
}

.column-group {
  display: flex;
  flex-direction: column; /* Coloca los elementos uno debajo del otro */
  gap: 16px; /* Espaciado entre los elementos */
  width: 100%; /* Ocupa todo el ancho disponible */
}

.form-group {
  width: 100%; /* Cada campo ocupa el ancho completo */
}

.form-group.small-width {
  width: 25%; /* Reduce el ancho del campo negociador */
}

textarea.input-field {
  resize: none; /* Evita que el usuario cambie el tamaño del textarea */
}

.submit-button {
  width: auto; /* Ajusta el ancho del botón al contenido */
  align-self: flex-start; /* Alinea el botón al inicio */
}

.delete-button {
  background: white;
  border: none;
  border-radius: 5px;
  padding: 8px;
  cursor: pointer;
  transition: background 0.3s;
}

.delete-button:hover {
  background: #ffc4c4;
}

.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 20px;
  gap: 2px;
  font-size: 142px; /* Reduce el tamaño de la fuente */
  padding: 78px;
}

.pagination label {
  margin-right: 10px;
  font-size: 1rem;
}

.pagination select {
  margin-right: 20px;
  padding: 4px;
  font-size: 0.8rem;
  height: 30px;
}

.pagination button {
  background-color: #2778bf;
  color: white;
  border: none;
  padding: 4px 8px;
  margin: 0 5px;
  border-radius: 5px;
  cursor: pointer;
  font-size: 13px;
  height: 30px;
  transition: background 0.3s;
}

.pagination button:hover {
  background-color: #4385be;
}


.pagination button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

.pagination span {
  margin: 0 10px;
  font-size: 1rem;
}

.modal-body p {
  word-wrap: break-word; /* Permite que las palabras largas se dividan en varias líneas */
  overflow-wrap: break-word; /* Asegura que el texto se ajuste al contenedor */
  white-space: pre-wrap; /* Mantiene los saltos de línea y ajusta el texto al ancho del contenedor */
}

.modal-body {
    max-height: 400px; /* Limita la altura máxima del contenido */
    overflow-y: auto; /* Activa el scroll vertical si el contenido excede la altura */
}

.logout-button {
    background-color: #ffd95e; /* Azul similar a otros elementos */
    color: black;
    border: none;
    padding: 8px 16px;
    border-radius: 5px;
    cursor: pointer;
    font-size: 0.9em;
    transition: background 0.3s;
}

.logout-button:hover {
    background-color: #ffe387; /* Azul más claro al pasar el cursor */
}

.logout-button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

.template-button {
    width: 200px;
    background-color: #679b3a;
}

.template-button:hover {
    background-color: #487223;
}

.error .input-field {
    border-color: red;
    background-color: #ffe6e6;
}

.error-text {
    color: red;
    font-size: 0.85em;
    margin-top: 4px;
}

.spinner {
    border: 2px solid #f3f3f3; /* Color gris claro */
    border-top: 2px solid #2778bf; /* Azul */
    border-radius: 50%;
    width: 16px;
    height: 16px;
    animation: spin 1s linear infinite;
    display: inline-block;
    margin-right: 8px;
}

@keyframes spin {
    0% {
        transform: rotate(0deg);
    }
    100% {
        transform: rotate(360deg);
    }
}

/* Scroll para la tabla de productos en la modal */
.productos-table-scroll {
  max-height: 350px;
  overflow-y: auto;
}

/* Ajuste para el botón agregar dentro de la modal */
#productosModal .round-button {
  margin-left: 0;
  margin-top: 0;
  background-color: #2778bf;
  color: white;
  border: none;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: background 0.3s;
}

#productosModal .round-button:hover {
  background-color: #4385be;
}

.acordeon-table-scroll {
  width: 100%;
  overflow-x: auto;
  /* Opcional: para que no se vea un borde feo */
  background: #fff;
  border-radius: 6px;
  margin-bottom: 10px;
}

/* Cambia el color de la cabecera de la tabla a amarillo */
.productos-table-scroll th {
    background-color: #fff7dd; /* Amarillo pastel, puedes cambiarlo */
    color: #333;
    font-weight: bold;
    border-bottom: 2px solid #fff7dd;
}

/* Efecto hover para filas de la tabla */
.productos-table-scroll tbody tr:hover {
    background-color: #fff9e3;
    transition: background 0.2s;
    cursor: pointer;
}

@media (max-width: 768px) {
  .form-group {
      flex: 1 1 calc(50% - 16px); /* 2 columnas en pantallas medianas */
  }
}

@media (max-width: 480px) {
  .form-group {
      flex: 1 1 100%; /* 1 columna en pantallas pequeñas */
  }
}

</style>
