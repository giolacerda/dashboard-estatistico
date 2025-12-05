<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
    name: 'FaturamentoCard'
})
</script>

<template>
    <v-container>
        <v-row>
            <v-col>
                <v-card class="pa-5 rounded-xl elevation-2 bg-primary text-white">

                    <div class="d-flex flex-column gap-2">
                        <v-avatar size="48" class="bg-white bg-opacity-25">
                            <v-icon size="28">mdi-cash-multiple</v-icon>
                        </v-avatar>

                        <h2 class="text-h6 font-weigth-medium mt-2">Faturamento Mensal</h2>

                        <h1 class="text-h4 font-weigth-bold">R$ 32.940,00</h1>

                        <p class="text-caption opacity-80">+8% este mês</p>
                    </div>
                </v-card>
            </v-col>
        </v-row>
    </v-container>
</template>