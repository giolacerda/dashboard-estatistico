<script lang="ts">
import { defineComponent } from 'vue';
import DashboardEstatistico from './components/DashboardEstatistico.vue';


export default defineComponent({
  name: 'App',
  components: {
   DashboardEstatistico
  }
});
</script>


<template>
 <DashboardEstatistico/>
</template>



