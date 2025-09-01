<template>
  <v-app>
    <v-container>
      <v-toolbar>
        <v-toolbar-title>Pacientes</v-toolbar-title>
        <v-spacer />
        <v-btn color="blue" @click="showCreatePatient = true">Novo paciente</v-btn>
      </v-toolbar>
      <v-data-table
      :headers="headers"
      :items="patients"
       class="elevation-1">

      <template #item.actions="{ item }">
        <v-btn icon @click="">
          <v-icon>mdi-pencil</v-icon>
        </v-btn>
        <v-btn icon @click="">
          <v-icon>mdi-delete</v-icon>
        </v-btn>
      </template>
      </v-data-table>

      <v-dialog v-model="showCreatePatient" max-width="500px">
        <v-card>
          <v-card-title>
            <span class="text-h6">Novo Paciente</span>
          </v-card-title>
          <v-card-text>
            <v-form ref="form">
              <v-text-field v-model="newPatient.firstName" label="Nome" required />
              <v-text-field v-model="newPatient.lastName" label="Sobrenome" required />
              <v-text-field v-model="newPatient.document" label="Documento" required />
              <v-text-field v-model="newPatient.dateOfBirth" label="Data de Nascimento" type="date" required />
            </v-form>
          </v-card-text>
          <v-card-actions>
            <v-spacer />
                        <v-btn color="gray" @click="showCreatePatient = false">Fechar</v-btn>
            <v-btn color="blue" @click="createPatient">Salvar</v-btn>
          </v-card-actions>
        </v-card>
      </v-dialog>

    </v-container>
    </v-app>
</template>


<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { api } from './services/api';


  const headers = [
    { title: 'Nome', value: 'name'},
    { title: 'Documento', value: 'document' },
    { title: 'Data de Nascimento', value: 'dateOfBirth' },
    { title: 'Ações', value: 'actions', sortable: false }
  ];

  const patients= ref([]);
  const showCreatePatient = ref(false);
  const newPatient = ref({
  firstName: '',
  lastName: '',
  document: '',
  dateOfBirth: ''
});

  const API_URL = '/api/patients';

  const loadPatients = async () => {
    try{
      const response = await api.get(API_URL);
      patients.value = response.data.map((p:any) =>({
        name: `${p.firstName} ${p.lastName}`,
        document: p.document,
        dateOfBirth: p.dateOfBirth
      } 
      ));
    }
    catch{
      console.log('Erro ao buscar dados da API!')
    }
  }
  onMounted(loadPatients);

  const createPatient = async () => {
    try {
      await api.post(API_URL, newPatient.value);
      showCreatePatient.value = false; 
    } catch {
      console.log('Erro ao criar paciente!')
    }
  }


</script>
