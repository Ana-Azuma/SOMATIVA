<template>
  <div class="space-y-6">
    
    <!-- Loading State -->
    <div v-if="store.loading" class="py-12 text-center">
      <div class="w-12 h-12 mx-auto border-b-2 border-blue-600 rounded-full animate-spin"></div>
      <p class="mt-4 text-gray-600">Carregando dados...</p>
    </div>

    <!-- Error State -->
    <div v-else-if="store.error" class="p-4 border border-red-200 rounded-lg bg-red-50">
      <p class="text-red-800">{{ store.error }}</p>
      <button @click="loadData" class="mt-2 font-medium text-red-600 hover:text-red-800">
        Tentar novamente
      </button>
    </div>

    <!-- Gráfico Único: Manutenções por Tipo -->
    <template v-else>
      <div class="max-w-3xl mx-auto">
        <div class="p-8 bg-white shadow-lg rounded-xl">
          <h3 class="mb-8 text-2xl font-bold text-center text-gray-800">Manutenções por Tipo</h3>
          <div class="space-y-6">
            <!-- Preventiva -->
            <div>
              <div class="flex justify-between mb-2">
                <span class="text-base font-medium text-gray-700">Preventiva</span>
                <span class="text-base font-bold text-gray-900">
                  {{ maintenancesByType.preventiva.percentage }}% ({{ maintenancesByType.preventiva.count }})
                </span>
              </div>
              <div class="w-full h-4 bg-gray-200 rounded-full">
                <div class="h-4 transition-all duration-500 bg-blue-600 rounded-full" 
                     :style="`width: ${maintenancesByType.preventiva.percentage}%`"></div>
              </div>
            </div>
            
            <!-- Corretiva -->
            <div>
              <div class="flex justify-between mb-2">
                <span class="text-base font-medium text-gray-700">Corretiva</span>
                <span class="text-base font-bold text-gray-900">
                  {{ maintenancesByType.corretiva.percentage }}% ({{ maintenancesByType.corretiva.count }})
                </span>
              </div>
              <div class="w-full h-4 bg-gray-200 rounded-full">
                <div class="h-4 transition-all duration-500 bg-orange-500 rounded-full" 
                     :style="`width: ${maintenancesByType.corretiva.percentage}%`"></div>
              </div>
            </div>
            
            <!-- Preditiva -->
            <div>
              <div class="flex justify-between mb-2">
                <span class="text-base font-medium text-gray-700">Preditiva</span>
                <span class="text-base font-bold text-gray-900">
                  {{ maintenancesByType.preditiva.percentage }}% ({{ maintenancesByType.preditiva.count }})
                </span>
              </div>
              <div class="w-full h-4 bg-gray-200 rounded-full">
                <div class="h-4 transition-all duration-500 bg-purple-600 rounded-full" 
                     :style="`width: ${maintenancesByType.preditiva.percentage}%`"></div>
              </div>
            </div>
            
            <!-- Emergencial -->
            <div>
              <div class="flex justify-between mb-2">
                <span class="text-base font-medium text-gray-700">Emergencial</span>
                <span class="text-base font-bold text-gray-900">
                  {{ maintenancesByType.emergencial.percentage }}% ({{ maintenancesByType.emergencial.count }})
                </span>
              </div>
              <div class="w-full h-4 bg-gray-200 rounded-full">
                <div class="h-4 transition-all duration-500 bg-red-600 rounded-full" 
                     :style="`width: ${maintenancesByType.emergencial.percentage}%`"></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </template>
  </div>
</template>

<script>
import { onMounted, computed } from 'vue'
import { useMaintenanceStore } from '../store'

export default {
  name: 'Dashboard',
  
  setup() {
    const store = useMaintenanceStore()
    
    onMounted(async () => {
      await Promise.all([
        store.fetchMachines(),
        store.fetchMaintenances()
      ])
    })
    
    // ✅ Calcula porcentagens REAIS por tipo
    const maintenancesByType = computed(() => {
      const allMaintenances = store.allMaintenances
      const total = allMaintenances.length
      
      if (total === 0) {
        return {
          preventiva: { count: 0, percentage: 0 },
          corretiva: { count: 0, percentage: 0 },
          preditiva: { count: 0, percentage: 0 },
          emergencial: { count: 0, percentage: 0 }
        }
      }
      
      const preventiva = allMaintenances.filter(m => m.type === 'Preventiva').length
      const corretiva = allMaintenances.filter(m => m.type === 'Corretiva').length
      const preditiva = allMaintenances.filter(m => m.type === 'Preditiva').length
      const emergencial = allMaintenances.filter(m => m.type === 'Emergencial').length
      
      return {
        preventiva: {
          count: preventiva,
          percentage: Math.round((preventiva / total) * 100)
        },
        corretiva: {
          count: corretiva,
          percentage: Math.round((corretiva / total) * 100)
        },
        preditiva: {
          count: preditiva,
          percentage: Math.round((preditiva / total) * 100)
        },
        emergencial: {
          count: emergencial,
          percentage: Math.round((emergencial / total) * 100)
        }
      }
    })
    
    const loadData = async () => {
      await Promise.all([
        store.fetchMachines(),
        store.fetchMaintenances()
      ])
    }
    
    return {
      store,
      maintenancesByType,
      loadData
    }
  }
}
</script>