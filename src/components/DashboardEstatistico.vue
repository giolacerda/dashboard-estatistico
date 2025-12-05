<script lang="ts">
import { defineComponent } from "vue";
import foto from "@/assets/foto-giovanna.jpg";
import ClientesCard from "./ClientesCard.vue";
import FaturamentoCard from "./FaturamentoCard.vue";
import PedidosCard from "./PedidosCard.vue";
import TicketMedioCard from "./TicketMedioCard.vue";



export default defineComponent({
  name: 'DashboardEstatistico',
  data() {
    return { foto };
  },
  components:{ClientesCard, FaturamentoCard, PedidosCard, TicketMedioCard}
})
</script>

<template>
  <v-app>
    <v-app-bar>
      <v-app-bar-nav-icon />
      <h1>Dashboard</h1>
    </v-app-bar>


    <v-navigation-drawer>
      <div class="menu-user">
        <v-avatar size="55">
          <v-img :src="foto" cover />
        </v-avatar>
        <span class="menu-user-name">Giovanna Lacerda</span>
      </div>


      <v-divider class="my-4" />

      <v-list-item>
        <v-list-item-icon>
          <v-icon>mdi-view-dashboard</v-icon>
        </v-list-item-icon>
        <v-list-item-title>Dashboard</v-list-item-title>
      </v-list-item>

      <v-list-item>
        <v-list-item-icon>
          <v-icon>mdi-account-group</v-icon>
        </v-list-item-icon>
        <v-list-item-title>Usuários</v-list-item-title>
      </v-list-item>


      <v-list-item>
        <v-list-item-icon>
          <v-icon>mdi-chart-bar</v-icon>
        </v-list-item-icon>
        <v-list-item-title>Relatórios</v-list-item-title>
      </v-list-item>


      <v-list-item>
        <v-list-item-icon>
          <v-icon>mdi-package-variant</v-icon>
        </v-list-item-icon>
        <v-list-item-title>Produtos/Serviços</v-list-item-title>
      </v-list-item>


      <v-list-item>
        <v-list-item-icon>
          <v-icon>mdi-cash</v-icon>
        </v-list-item-icon>
        <v-list-item-title>Financeiro</v-list-item-title>
      </v-list-item>

      <v-divider class="my-4" />

      <v-list-item>
        <v-list-item-icon>
          <v-icon>mdi-cog</v-icon>
        </v-list-item-icon>
        <v-list-item-title>Configurações</v-list-item-title>
      </v-list-item>



      <v-divider class="my-4" />

      <v-footer class="menu-footer">
        <v-list-item>
          <v-list-item-icon>
            <v-icon>mdi-logout</v-icon>
          </v-list-item-icon>
          <v-list-item-title>Sair</v-list-item-title>
        </v-list-item>
      </v-footer>

    </v-navigation-drawer>

    <v-main>
     
   <ClientesCard/>
   <FaturamentoCard/>
   <PedidosCard/>
   <TicketMedioCard/>
    </v-main>

  </v-app>
</template>

<style scoped>
/* ======== APP BAR — versão clara ======== */
.v-app-bar {
  background-color: #ffffff !important;
  color: #194487 !important;
  /* seu azul */
  height: 70px;
  display: flex;
  align-items: center;
  padding-left: 16px;
  padding-right: 16px;
  border-bottom: 1px solid #e6e6e6;
}

.v-app-bar h1 {
  font-size: 20px;
  font-weight: 600;
  margin-left: 10px;
  color: #194487;
}

.v-app-bar .v-app-bar-nav-icon {
  color: #194487 !important;
}

/* ======== MENU (drawer) — versão clara ======== */
.v-navigation-drawer {
  background-color: #f8f9fc !important;
  /* tom claro sofisticado */
  color: #194487 !important;
  padding-top: 20px;
  border-right: 1px solid #e6e6e6;
}

.menu-user {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin: 20px 0;
}

/* Área do usuário */
.menu-user-name {
  font-size: 16px;
  font-weight: 600;
  color: #194487;
  margin-top: 12px;
}



/* Divisores */
.v-divider {
  border-color: #e6e6e6 !important;
}

/* ======== ITENS DO MENU ======== */
.v-list-item {
  margin: 4px 12px;
  border-radius: 8px;
  transition: 0.2s;
}

.v-list-item:hover {
  background-color: #e8eef8 !important;
  /* tom claro do azul */
}

/* Ícones */
.v-list-item-icon .v-icon {
  color: #194487 !important;
}
</style>