<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
    name: 'TicketMedioCard'
})
</script>

<template>
    <v-container>
        <v-row>
            <v-col>
                <v-card elevation="2" class="pa-4 rounded-lg d-flex align-center">
                    <v-avatar>
                        <v-icon color="primary" class="mr-4">
                            mdi-cash-multiple
                        </v-icon>
                    </v-avatar>

                    <div class="d-flex flex-column">
                        <h3 class="text-subtitle-1 font-weigt-medium">Ticket Médio</h3>
                        <h1 class="text-h5 font-weigth-bold mt-1">R$ 120,00</h1>
                        <p class="text-caption text-grey-darken-1 mt-1">+2% este mês</p>
                    </div>


                </v-card>
            </v-col>
        </v-row>
    </v-container>
</template>