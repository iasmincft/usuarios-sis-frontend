<template>
    <q-table
        title="Usuários Cadastrados"
        :rows="usuarios"
        :columns="colunas"
        row-key="id"
        :loading="carregando"
    >
        <template v-slot:body-cell-acoes="props">
            <q-td :props="props">
                <q-btn 
                    flat 
                    round 
                    color="primary" 
                    icon="edit" 
                    @click="$emit('editar', props.row)" 
                >
                    <q-tooltip>Editar Usuário</q-tooltip>
                </q-btn>

                <q-btn 
                    flat 
                    round 
                    color="negative" 
                    icon="delete" 
                    @click="confirmarExclusao(props.row.id)" 
                >
                    <q-tooltip>Excluir Usuário</q-tooltip>
                </q-btn>
            </q-td>
        </template>

        <template v-slot:no-data>
            <div class="full-width row flex-center q-gutter-sm">
                <span>Nenhum usuário encontrado.</span>
            </div>
        </template>
    </q-table>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useQuasar } from 'quasar'

const $q = useQuasar();

const usuarios = ref([]);
const carregando = ref(true);
const colunas = [
    { 
        name: 'id', 
        align: 'left', 
        label: 'ID', 
        field: 'id', 
        sortable: true 
    },
    { 
        name: 'name', 
        align: 'left', 
        label: 'Nome', 
        field: 'name', 
        sortable: true 
    },
    { 
        name: 'email', 
        align: 'left', 
        label: 'E-mail', 
        field: 'email', 
        sortable: true 
    },
    { 
        name: 'acoes', 
        align: 'center', 
        label: 'Ações', 
        field: 'acoes' 
    }
]

const buscarUsuarios = async () => {
    try {
        carregando.value = true;
        const response = await fetch('http://localhost:3000/usuarios', {
            method: 'GET',
            headers: {
                'Content-Type': 'application/json'
            }
        })
        if (!response.ok) {
            throw new Error('Erro ao buscar a lista de usuários')
        }

        usuarios.value = await response.json();

    } catch (error) {
        console.error(error)
        $q.notify({
            color: 'negative',
            message: 'Erro ao carregar a lista de usuários',
            position: 'top'
        })
    } finally {
        carregando.value = false
    }
}

const confirmarExclusao = (id) => {
    $q.dialog({
        title: 'Confirmação',
        message: 'Tem certeza que deseja excluir este usuário?',
        cancel: true,
        persistent: true
    }).onOk(async () => {

        try {
            carregando.value = true;
            const response = await fetch(`http://localhost:3000/usuarios/${id}`, {
                method: 'DELETE',
            });

            if (!response.ok) throw new Error('Erro ao excluir');

            $q.notify({
                color: 'positive',
                message: 'Usuário excluído com sucesso!',
                position: 'top'
            });

            buscarUsuarios();

        } catch (error) {
            console.error(error);
            $q.notify({
                color: 'negative',
                message: 'Erro ao excluir o usuário.',
                position: 'top'
            });
            carregando.value = false;
        }
    });
}

onMounted(() => {
    buscarUsuarios()
})

</script>