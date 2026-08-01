<template>
    <q-card style="min-width: 350px">
        <q-card-section>
            <div class="text-h6">Editar Usuário</div>
        </q-card-section>

        <q-card-section class="q-pt-none">
            <q-form @submit="salvarEdicao">
                <div class="q-pb-md">
                    <q-input 
                        filled dense 
                        v-model="formUsuario.name" 
                        label="Nome" 
                        :rules="[val => !!val || 'O nome é obrigatório']" 
                    />
                </div>
                <div class="q-pb-md">
                    <q-input 
                        filled dense 
                        v-model="formUsuario.email" 
                        label="E-mail" 
                        :rules="[val => !!val || 'O email é obrigatório']" 
                    />
                </div>
                
                <div class="row justify-end q-gutter-sm">
                    <q-btn flat label="Cancelar" color="negative" v-close-popup />
                    <q-btn label="Salvar" type="submit" color="primary" />
                </div>
            </q-form>
        </q-card-section>
    </q-card>
</template>

<script setup>
import { ref, watch } from 'vue'
import { useQuasar } from 'quasar'

const $q = useQuasar()

const props = defineProps({
    usuarioEditando: Object
})

const emit = defineEmits(['close', 'atualizado'])

const formUsuario = ref({ ...props.usuarioEditando })

watch(() => props.usuarioEditando, (novosDados) => {
    formUsuario.value = { ...novosDados }
}, { deep: true })

const salvarEdicao = async () => {
    try {
        const response = await fetch(`http://localhost:3000/usuarios/${formUsuario.value.id}`, {
            method: 'PATCH',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                name: formUsuario.value.name,
                email: formUsuario.value.email
            })
        });

        if (!response.ok) {
            throw new Error('Erro ao atualizar');
        }

        $q.notify({ color: 'positive', message: 'Usuário atualizado com sucesso!', position: 'top' })
        
        emit('atualizado'); 
        emit('close'); 

    } catch (error) {
        console.error(error);
        $q.notify({ color: 'negative', message: 'Erro ao atualizar. Verifique os dados.', position: 'top' })
    }
}
</script>