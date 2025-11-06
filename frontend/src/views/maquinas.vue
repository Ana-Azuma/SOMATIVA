<template>
  <div class="space-y-6">
   

    <!-- Grid de Máquinas Simplificado -->
    <div class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">
      <div 
        v-for="machine in store.machines" 
        :key="machine.id || machine._id"
        class="overflow-hidden transition-shadow bg-white border border-gray-200 rounded-lg shadow-md hover:shadow-xl"
      >
        <!-- Header do Card -->
        <div class="px-6 py-4 bg-gradient-to-r from-gray-50 to-gray-100">
          <div class="flex items-center justify-between">
            <h3 class="text-xl font-bold text-gray-800">
              {{ machine.name }}
            </h3>
            <div 
              class="w-5 h-5 rounded-full ring-2 ring-white"
              :class="getStatusColor(machine.status)"
            ></div>
          </div>
          <p class="mt-1 text-sm text-gray-600">{{ machine.sector }}</p>
        </div>
        
        <!-- Conteúdo do Card - Apenas 3 Informações -->
        <div class="p-6">
          <div class="space-y-4">
            <!-- 1. Status Atual -->
            <div class="flex items-start justify-between p-4 rounded-lg bg-gray-50">
              <div class="flex-1">
                <p class="text-xs font-medium text-gray-500 uppercase">Status Atual</p>
                <span 
                  class="inline-flex px-3 py-1 mt-2 text-sm font-semibold rounded-full"
                  :class="getStatusBadge(machine.status)"
                >
                  {{ getStatusText(machine.status) }}
                </span>
              </div>
            </div>
            
            <!-- 2. Data da Última Manutenção -->
            <div class="flex items-start justify-between p-4 rounded-lg bg-blue-50">
              <div class="flex-1">
                <p class="text-xs font-medium text-blue-700 uppercase">Última Manutenção</p>
                <p class="mt-2 text-lg font-bold text-gray-900">
                  {{ formatDate(machine.lastMaintenance) }}
                </p>
              </div>
              <svg class="w-6 h-6 mt-2 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            
            <!-- 3. Data da Próxima Manutenção -->
            <div class="flex items-start justify-between p-4 rounded-lg bg-green-50">
              <div class="flex-1">
                <p class="text-xs font-medium text-green-700 uppercase">Próxima Manutenção</p>
                <p class="mt-2 text-lg font-bold text-gray-900">
                  {{ getNextMaintenanceDate(machine._id || machine.id) }}
                </p>
              </div>
              <svg class="w-6 h-6 mt-2 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
              </svg>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { onMounted } from 'vue'
import { useMaintenanceStore } from '../store'

export default {
  name: 'Maquinas',
  
  setup() {
    const store = useMaintenanceStore()
    
    onMounted(async () => {
      await Promise.all([
        store.fetchMachines(),
        store.fetchMaintenances()
      ])
    })
    
    const getStatusColor = (status) => {
      const colors = {
        'verde': 'bg-green-500',
        'amarelo': 'bg-yellow-500',
        'vermelho': 'bg-red-500'
      }
      return colors[status] || 'bg-gray-500'
    }
    
    const getStatusBadge = (status) => {
      const badges = {
        'verde': 'bg-green-100 text-green-800',
        'amarelo': 'bg-yellow-100 text-yellow-800',
        'vermelho': 'bg-red-100 text-red-800'
      }
      return badges[status] || 'bg-gray-100 text-gray-800'
    }
    
    const getStatusText = (status) => {
      const texts = {
        'verde': 'Operacional',
        'amarelo': 'Atenção',
        'vermelho': 'Crítico'
      }
      return texts[status] || 'Desconhecido'
    }
    
    // ✅ CORRIGIDO: Formata data considerando apenas a parte da data
    const formatDate = (dateString) => {
      if (!dateString) return 'Não realizada'
      
      // Extrai apenas YYYY-MM-DD
      const datePart = dateString.split('T')[0]
      const [year, month, day] = datePart.split('-')
      
      // Cria nova data sem problemas de timezone
      return `${day}/${month}/${year}`
    }
    
    // ✅ CORRIGIDO: Busca próxima manutenção com formato de data correto
    const getNextMaintenanceDate = (machineId) => {
      const scheduled = Array.from(store.scheduledMaintenances || [])
      
      if (scheduled.length === 0) {
        return 'Não agendada'
      }
      
      const machineIdStr = String(machineId)
      
      const forThisMachine = scheduled.filter(m => {
        let mId = null
        
        if (m.machineId) {
          mId = String(m.machineId)
        } else if (m.machine) {
          if (typeof m.machine === 'object' && m.machine._id) {
            mId = String(m.machine._id)
          } else {
            mId = String(m.machine)
          }
        }
        
        return mId === machineIdStr
      })
      
      if (forThisMachine.length === 0) {
        return 'Não agendada'
      }
      
      // ✅ Ordena por data (mais próxima primeiro)
      const sorted = forThisMachine.sort((a, b) => {
        // Compara apenas a parte da data (YYYY-MM-DD)
        const dateA = a.date.split('T')[0]
        const dateB = b.date.split('T')[0]
        return dateA.localeCompare(dateB)
      })
      
      return formatDate(sorted[0].date)
    }
    
    return {
      store,
      getStatusColor,
      getStatusBadge,
      getStatusText,
      formatDate,
      getNextMaintenanceDate
    }
  }
}
</script>