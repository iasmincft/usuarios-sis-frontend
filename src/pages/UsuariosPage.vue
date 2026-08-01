<template>
  <q-page class="q-pa-lg ">
    <div class="row justify-end">
      <q-btn
        label="Cadastrar Usuário"
        color="secondary"
        icon="add"
        @click="cadastro = true"/>
    </div>

    <div class="q-pt-lg">
      <q-card>
        <ListaUsuarios @editar="abrirModalEdicao" />
      </q-card>
    </div>

    <q-dialog v-model="cadastro">
      <CadastroUsuario @close="cadastro = false"/>
    </q-dialog>

    <q-dialog v-model="modalEdicaoAberto">
        <EditarUsuario 
            :usuarioEditando="usuarioEditando" 
            @close="modalEdicaoAberto = false"
            @atualizado="recarregarLista"
        />
    </q-dialog>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'
import CadastroUsuario from '@/components/usuarios/CadastroUsuario.vue';
import ListaUsuarios from '@/components/usuarios/ListaUsuarios.vue';
import EditarUsuario from '@/components/usuarios/EditarUsuario.vue';

const cadastro = ref(false)
const modalEdicaoAberto = ref(false);
const usuarioEditando = ref(null);

const abrirModalEdicao = (usuario) => {
    usuarioEditando.value = usuario; 
    modalEdicaoAberto.value = true; 
}

const recarregarLista = () => {
window.location.reload(); 
}
</script>