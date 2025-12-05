<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
    name: 'ClientesCard'
})
</script>

<template>
    <v-container>
        <v-row>
            <v-col>
                <v-card class="pa-6 rounded-lg" elevation="2" style="background: #FFFFFF;">

                    <div class="d-flex flex-column align-center text-center">
                        <v-avatar size="48" class="mb-3" style="background: #E8EFF9; color: #194487;">
                            <v-icon size="28">mdi-account-group</v-icon>
                        </v-avatar>

                        <h4 class="text-subtitle-1 mb-1" style="color: #194487; font-weight: 600;">Clientes Ativos </h4>

                        <h1 class="text-h4 font-weigth-bold mb-1" style="color: #0F1724;">1.250</h1>

                        <p class="text-body-2" style="color: #7A8393;">+12 este mês </p>

                    </div>
                </v-card>
            </v-col>
        </v-row>
    </v-container>
</template>