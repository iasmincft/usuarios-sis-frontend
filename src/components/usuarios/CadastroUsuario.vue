<template>
    <q-card class="q-pa-lg">
        <q-form @submit="onSubmit">
            <q-input
                filled
                dense
                label="Nome"
                v-model="nome"
                lazy-rules
                :rules="[val => !!val || 'O nome é obrigatório']" />

            <q-input
                filled
                dense
                label="E-mail"
                v-model="email"
                lazy-rules
                :rules="[val => !!val || 'O email é obrigatório', val => isValidEmail(val) || 'Email inválido']"/>
        
            <q-input
                filled
                dense
                label="Senha"
                type="password"
                v-model="senha"
                lazy-rules
                :rules="[val => !!val || 'A senha é obrigatória']"/>
            
            <q-btn
                label="Cadastrar"
                type="submit"/>

            </q-form>
    </q-card>
</template>

<script setup>
import { ref } from 'vue'
import { useQuasar } from 'quasar'

const nome = ref('')
const email = ref('')
const senha = ref('')

const $q =useQuasar()

const emit = defineEmits(['close'])

const isValidEmail = (val) => {
    const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailPattern.test(val);
}

const onSubmit = async () => {
    try {
        const response = await fetch('http://localhost:3000/usuarios',{
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                name: nome.value,
                email: email.value,
                password: senha.value
            })
        })
        if(!response.ok){
            throw new Error('Erro ao cadastrar usuário')
        }
        $q.notify({
            color: 'positive',
            message: 'Cadastro realizado com sucesso!',
            position: 'top'
        })
        emit('close')
    } catch (error) {
        console.error(error)
        $q.notify({
            color: 'negative',
            message: 'Erro ao realizar o cadastro.',
            position: 'top'
        })
    }
}

</script>