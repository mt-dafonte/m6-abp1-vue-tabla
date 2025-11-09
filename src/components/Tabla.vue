<script>
export default {
  name: "Tabla",
  data() {
    return {
      usuarios: [
        {
          nombre: "Matías",
          apellido: "Navarro",
          fechaNacimiento: "1965-04-23",
          edad: 60,
        },
        {
          nombre: "Martín",
          apellido: "Araneda",
          fechaNacimiento: "1972-03-16",
          edad: 53,
        },
        {
          nombre: "Francisca",
          apellido: "Tomic",
          fechaNacimiento: "1958-10-07",
          edad: 67,
        },
      ],
    };
  },
};
</script>



<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4 text-primary">Tabla de Usuarios</h1>

    <table class="table table-bordered table-striped text-center">
      <thead class="table-primary">
        <tr>
          <th>Nombre</th>
          <th>Apellido</th>
          <th>Fecha de Nacimiento</th>
          <th>Edad</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(usuario, index) in usuarios" :key="index">
          <td>{{ usuario.nombre }}</td>
          <td>{{ usuario.apellido }}</td>
          <td>{{ usuario.fechaNacimiento }}</td>
          <td>{{ usuario.edad }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>