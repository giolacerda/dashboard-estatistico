<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent ({
    name: 'PedidosCard'
})
</script>

<template>
    <v-container>
        <v-row>
            <v-col>
                <v-card elevation="2" class="pa-4 rounded-lg d-flex align-center">
                    
                    <div class="d-flex flex-column">
                        <v-avatar color="primary" variant="flat" class="mb-3">
                            <v-icon>mdi-cart</v-icon>
                        </v-avatar>
                       
                        <h1 class="text-h6 font-weight-bold">Pedidos do Mês</h1>
                      
                        <h3 class="text-h5 mt-1">320 pedidos</h3>
                       
                        <p class="text-caption text-grey-darken-1 mt-1">+5% este mês</p>
                    </div>
                    
                </v-card>
            </v-col>
        </v-row>
    </v-container>
</template>