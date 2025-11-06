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

    <!-- Gráficos -->
    <template v-else>
      <div class="grid grid-cols-1 gap-6 lg:grid-cols-2">
        <!-- Gráfico 1: Evolução Mensal -->
        <div class="p-6 bg-white shadow-lg rounded-xl">
          <h3 class="mb-6 text-xl font-bold text-gray-800">Evolução Mensal de Manutenções</h3>
          <div class="flex items-end justify-between h-64 gap-2 pb-4 border-b border-gray-200">
            <div class="flex flex-col items-center flex-1">
              <div class="w-full rounded-t-lg bg-gradient-to-t from-blue-600 to-blue-400" style="height: 120px;"></div>
              <span class="mt-2 text-xs font-medium text-gray-600">Jan</span>
            </div>
            <div class="flex flex-col items-center flex-1">
              <div class="w-full rounded-t-lg bg-gradient-to-t from-blue-600 to-blue-400" style="height: 150px;"></div>
              <span class="mt-2 text-xs font-medium text-gray-600">Fev</span>
            </div>
            <div class="flex flex-col items-center flex-1">
              <div class="w-full rounded-t-lg bg-gradient-to-t from-blue-600 to-blue-400" style="height: 90px;"></div>
              <span class="mt-2 text-xs font-medium text-gray-600">Mar</span>
            </div>
            <div class="flex flex-col items-center flex-1">
              <div class="w-full rounded-t-lg bg-gradient-to-t from-blue-600 to-blue-400" style="height: 170px;"></div>
              <span class="mt-2 text-xs font-medium text-gray-600">Abr</span>
            </div>
            <div class="flex flex-col items-center flex-1">
              <div class="w-full rounded-t-lg bg-gradient-to-t from-blue-600 to-blue-400" style="height: 130px;"></div>
              <span class="mt-2 text-xs font-medium text-gray-600">Mai</span>
            </div>
            <div class="flex flex-col items-center flex-1">
              <div class="w-full rounded-t-lg bg-gradient-to-t from-blue-600 to-blue-400" style="height: 180px;"></div>
              <span class="mt-2 text-xs font-medium text-gray-600">Jun</span>
            </div>
            <div class="flex flex-col items-center flex-1">
              <div class="w-full rounded-t-lg bg-gradient-to-t from-blue-600 to-blue-400" style="height: 140px;"></div>
              <span class="mt-2 text-xs font-medium text-gray-600">Jul</span>
            </div>
            <div class="flex flex-col items-center flex-1">
              <div class="w-full rounded-t-lg bg-gradient-to-t from-blue-600 to-blue-400" style="height: 160px;"></div>
              <span class="mt-2 text-xs font-medium text-gray-600">Ago</span>
            </div>
          </div>
        </div>

        <!-- Gráfico 2: Status dos Equipamentos (Donut) -->
        <div class="p-6 bg-white shadow-lg rounded-xl">
          <h3 class="mb-4 text-xl font-bold text-gray-800">Status dos Equipamentos</h3>
          <div class="flex items-center justify-center h-64">
            <div class="text-center">
              <div class="relative w-40 h-40 mx-auto mb-4">
                <svg class="w-full h-full -rotate-90">
                  <circle cx="80" cy="80" r="60" fill="none" 
                          stroke="#10B981" stroke-width="20"
                          :stroke-dasharray="`${store.machinesByStatus.green * 37.7} 377`" />
                  <circle cx="80" cy="80" r="60" fill="none" 
                          stroke="#F59E0B" stroke-width="20"
                          :stroke-dasharray="`${store.machinesByStatus.yellow * 37.7} 377`"
                          :stroke-dashoffset="`-${store.machinesByStatus.green * 37.7}`" />
                  <circle cx="80" cy="80" r="60" fill="none" 
                          stroke="#EF4444" stroke-width="20"
                          :stroke-dasharray="`${store.machinesByStatus.red * 37.7} 377`"
                          :stroke-dashoffset="`-${(store.machinesByStatus.green + store.machinesByStatus.yellow) * 37.7}`" />
                </svg>
                <div class="absolute inset-0 flex items-center justify-center">
                  <div>
                    <p class="text-3xl font-bold text-gray-800">{{ store.totalMachines }}</p>
                    <p class="text-sm text-gray-600">Total</p>
                  </div>
                </div>
              </div>
              <div class="flex justify-center space-x-4 text-sm">
                <div class="flex items-center">
                  <div class="w-3 h-3 mr-2 bg-green-500 rounded-full"></div>
                  <span>OK: {{ store.machinesByStatus.green }}</span>
                </div>
                <div class="flex items-center">
                  <div class="w-3 h-3 mr-2 bg-yellow-500 rounded-full"></div>
                  <span>Atenção: {{ store.machinesByStatus.yellow }}</span>
                </div>
                <div class="flex items-center">
                  <div class="w-3 h-3 mr-2 bg-red-500 rounded-full"></div>
                  <span>Crítico: {{ store.machinesByStatus.red }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Gráfico 3: Manutenções por Tipo -->
        <div class="p-6 bg-white shadow-lg rounded-xl">
          <h3 class="mb-6 text-xl font-bold text-gray-800">Manutenções por Tipo</h3>
          <div class="space-y-4">
            <div>
              <div class="flex justify-between mb-2">
                <span class="text-sm font-medium text-gray-700">Preventiva</span>
                <span class="text-sm font-bold text-gray-900">45%</span>
              </div>
              <div class="w-full h-3 bg-gray-200 rounded-full">
                <div class="h-3 bg-blue-600 rounded-full" style="width: 45%"></div>
              </div>
            </div>
            <div>
              <div class="flex justify-between mb-2">
                <span class="text-sm font-medium text-gray-700">Corretiva</span>
                <span class="text-sm font-bold text-gray-900">30%</span>
              </div>
              <div class="w-full h-3 bg-gray-200 rounded-full">
                <div class="h-3 bg-orange-500 rounded-full" style="width: 30%"></div>
              </div>
            </div>
            <div>
              <div class="flex justify-between mb-2">
                <span class="text-sm font-medium text-gray-700">Preditiva</span>
                <span class="text-sm font-bold text-gray-900">15%</span>
              </div>
              <div class="w-full h-3 bg-gray-200 rounded-full">
                <div class="h-3 bg-purple-600 rounded-full" style="width: 15%"></div>
              </div>
            </div>
            <div>
              <div class="flex justify-between mb-2">
                <span class="text-sm font-medium text-gray-700">Emergencial</span>
                <span class="text-sm font-bold text-gray-900">10%</span>
              </div>
              <div class="w-full h-3 bg-gray-200 rounded-full">
                <div class="h-3 bg-red-600 rounded-full" style="width: 10%"></div>
              </div>
            </div>
          </div>
        </div>

        <!-- Gráfico 4: Tempo Médio de Execução -->
        <div class="p-6 bg-white shadow-lg rounded-xl">
          <h3 class="mb-6 text-xl font-bold text-gray-800">Tempo Médio de Execução (horas)</h3>
          <div class="flex items-end justify-between h-64 gap-3">
            <div class="flex flex-col items-center flex-1">
              <div class="w-full rounded-t-lg bg-gradient-to-t from-green-500 to-green-300" style="height: 100px;"></div>
              <span class="mt-2 text-xs font-medium text-gray-600">Preventiva</span>
              <span class="text-xs text-gray-500">2h</span>
            </div>
            <div class="flex flex-col items-center flex-1">
              <div class="w-full rounded-t-lg bg-gradient-to-t from-orange-500 to-orange-300" style="height: 180px;"></div>
              <span class="mt-2 text-xs font-medium text-gray-600">Corretiva</span>
              <span class="text-xs text-gray-500">4.5h</span>
            </div>
            <div class="flex flex-col items-center flex-1">
              <div class="w-full rounded-t-lg bg-gradient-to-t from-purple-500 to-purple-300" style="height: 140px;"></div>
              <span class="mt-2 text-xs font-medium text-gray-600">Preditiva</span>
              <span class="text-xs text-gray-500">3h</span>
            </div>
            <div class="flex flex-col items-center flex-1">
              <div class="w-full rounded-t-lg bg-gradient-to-t from-red-500 to-red-300" style="height: 220px;"></div>
              <span class="mt-2 text-xs font-medium text-gray-600">Emergencial</span>
              <span class="text-xs text-gray-500">6h</span>
            </div>
          </div>
        </div>
      </div>
    </template>
  </div>
</template>

<script>
import { onMounted } from 'vue'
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
    
    const loadData = async () => {
      await Promise.all([
        store.fetchMachines(),
        store.fetchMaintenances()
      ])
    }
    
    return {
      store,
      loadData
    }
  }
}
</script>