<template>
  <div class="space-y-6">
    <!-- Header com botão de nova manutenção -->
    <div class="flex items-center justify-end">
      <button
        @click="showModal = true"
        class="px-4 py-2 font-medium text-white transition-colors bg-blue-600 rounded-lg hover:bg-blue-700"
      >
        + Nova Manutenção
      </button>
    </div>

    <!-- Filtros -->
    <div class="p-6 bg-white border border-gray-200 rounded-lg shadow-md">
      <div class="grid grid-cols-1 gap-4 md:grid-cols-4">
        <div>
          <label class="block mb-2 text-sm font-medium text-gray-700">
            Máquina
          </label>
          <select 
            v-model="filters.machine"
            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
          >
            <option value="">Todas as máquinas</option>
            <option v-for="machine in store.machines" :key="machine.id || machine._id" :value="machine.name">
              {{ machine.name }}
            </option>
          </select>
        </div>
        
        <div>
          <label class="block mb-2 text-sm font-medium text-gray-700">
            Status
          </label>
          <select 
            v-model="filters.status"
            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
          >
            <option value="">Todos os status</option>
            <option value="Agendada">🔴 Agendada</option>
            <option value="Em Andamento">🟡 Em Andamento</option>
            <option value="Concluída">🟢 Concluída</option>
          </select>
        </div>
        
        <div>
          <label class="block mb-2 text-sm font-medium text-gray-700">
            Setor
          </label>
          <select 
            v-model="filters.sector"
            class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
          >
            <option value="">Todos os setores</option>
            <option value="Produção">Produção</option>
            <option value="Embalagem">Embalagem</option>
          </select>
        </div>
        
        <div class="flex items-end">
          <button
            @click="clearFilters"
            class="px-4 py-2 font-medium text-white transition-colors bg-gray-500 rounded-lg hover:bg-gray-600"
          >
            Limpar Filtros
          </button>
        </div>
      </div>
    </div>

    <!-- Tabela de Manutenções -->
    <div class="overflow-hidden bg-white border border-gray-200 rounded-lg shadow-md">
      <div class="overflow-x-auto">
        <table class="w-full">
          <thead class="border-b border-gray-200 bg-gray-50">
            <tr>
              <th class="px-6 py-3 text-xs font-medium tracking-wider text-left text-gray-500 uppercase">
                ID
              </th>
              <th class="px-6 py-3 text-xs font-medium tracking-wider text-left text-gray-500 uppercase">
                Máquina
              </th>
              <th class="px-6 py-3 text-xs font-medium tracking-wider text-left text-gray-500 uppercase">
                Data
              </th>
              <th class="px-6 py-3 text-xs font-medium tracking-wider text-left text-gray-500 uppercase">
                Status
              </th>
              <th class="px-6 py-3 text-xs font-medium tracking-wider text-left text-gray-500 uppercase">
                Técnico
              </th>
              <th class="px-6 py-3 text-xs font-medium tracking-wider text-left text-gray-500 uppercase">
                Setor
              </th>
              <th class="px-6 py-3 text-xs font-medium tracking-wider text-left text-gray-500 uppercase">
                Ações
              </th>
            </tr>
          </thead>
          <tbody class="bg-white divide-y divide-gray-200">
            <tr 
              v-for="maintenance in filteredMaintenances" 
              :key="maintenance.id || maintenance._id"
              class="hover:bg-gray-50"
            >
              <td class="px-6 py-4 text-sm font-medium text-gray-900 whitespace-nowrap">
                #{{ String(maintenance.id || maintenance._id).slice(-6).toUpperCase() }}
              </td>
              <td class="px-6 py-4 text-sm text-gray-900 whitespace-nowrap">
                {{ maintenance.machine }}
              </td>
              <td class="px-6 py-4 text-sm text-gray-900 whitespace-nowrap">
                {{ formatDate(maintenance.date) }}
              </td>
              <td class="px-6 py-4 whitespace-nowrap">
                <span 
                  class="inline-flex px-2 text-xs font-semibold leading-5 rounded-full"
                  :class="getStatusBadge(maintenance.status)"
                >
                  {{ maintenance.status }}
                </span>
              </td>
              <td class="px-6 py-4 text-sm text-gray-900 whitespace-nowrap">
                {{ maintenance.technician }}
              </td>
              <td class="px-6 py-4 text-sm text-gray-900 whitespace-nowrap">
                {{ maintenance.sector }}
              </td>
              <td class="px-6 py-4 text-sm font-medium whitespace-nowrap">
                <button
                  @click="viewMaintenance(maintenance)"
                  class="mr-3 text-blue-600 hover:text-blue-900"
                >
                  Ver
                </button>
                <button
                  @click="editMaintenance(maintenance)"
                  class="mr-3 text-green-600 hover:text-green-900"
                >
                  Editar
                </button>
                <button
                  @click="deleteMaintenance(maintenance.id || maintenance._id)"
                  class="text-red-600 hover:text-red-900"
                >
                  Excluir
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Modal de Nova/Editar Manutenção -->
    <MaintenanceModal
      v-if="showModal"
      :maintenance="selectedMaintenance"
      @close="closeModal"
      @save="saveMaintenance"
    />

    <!-- Modal de Visualização -->
    <ViewMaintenanceModal
      v-if="showViewModal"
      :maintenance="selectedMaintenance"
      @close="showViewModal = false"
    />
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { useMaintenanceStore } from '../store'
import MaintenanceModal from '../components/MaintenanceModal.vue'
import ViewMaintenanceModal from '../components/ViewMaintenanceModal.vue'

export default {
  name: 'Manutencoes',
  components: {
    MaintenanceModal,
    ViewMaintenanceModal
  },
  
  setup() {
    const store = useMaintenanceStore()
    const showModal = ref(false)
    const showViewModal = ref(false)
    const selectedMaintenance = ref(null)
    
    const filters = ref({
      machine: '',
      status: '',
      sector: ''
    })
    
    onMounted(async () => {
      await Promise.all([
        store.fetchMachines(),
        store.fetchMaintenances()
      ])
    })
    
    const filteredMaintenances = computed(() => {
      let maintenances = store.allMaintenances
      
      if (filters.value.machine) {
        maintenances = maintenances.filter(m => m.machine === filters.value.machine)
      }
      
      if (filters.value.status) {
        maintenances = maintenances.filter(m => m.status === filters.value.status)
      }
      
      if (filters.value.sector) {
        maintenances = maintenances.filter(m => m.sector === filters.value.sector)
      }
      
      return maintenances
    })
    
    const getStatusBadge = (status) => {
      const badges = {
        'Agendada': 'bg-red-100 text-red-800',        // 🔴 Vermelho
        'Em Andamento': 'bg-yellow-100 text-yellow-800', // 🟡 Amarelo
        'Concluída': 'bg-green-100 text-green-800'    // 🟢 Verde
      }
      return badges[status] || 'bg-gray-100 text-gray-800'
    }
    
    // ✅ CORRIGIDO: Formatação de data sem problema de timezone
    const formatDate = (dateString) => {
      if (!dateString) return 'N/A'
      
      // Extrai apenas YYYY-MM-DD
      const datePart = dateString.split('T')[0]
      const [year, month, day] = datePart.split('-')
      
      // Formata manualmente (sem conversão de timezone)
      return `${day}/${month}/${year}`
    }
    
    const clearFilters = () => {
      filters.value = {
        machine: '',
        status: '',
        sector: ''
      }
    }
    
    const viewMaintenance = (maintenance) => {
      selectedMaintenance.value = maintenance
      showViewModal.value = true
    }
    
    const editMaintenance = (maintenance) => {
      selectedMaintenance.value = { ...maintenance }
      showModal.value = true
    }
    
    const deleteMaintenance = async (id) => {
      if (confirm('Tem certeza que deseja excluir esta manutenção?')) {
        await store.deleteMaintenance(id)
      }
    }
    
    const closeModal = () => {
      showModal.value = false
      selectedMaintenance.value = null
    }
    
    const saveMaintenance = async (maintenanceData) => {
      try {
        if (selectedMaintenance.value && (selectedMaintenance.value.id || selectedMaintenance.value._id)) {
          await store.updateMaintenance(selectedMaintenance.value.id || selectedMaintenance.value._id, maintenanceData)
        } else {
          await store.addMaintenance(maintenanceData)
        }
        
        // ✅ Aguarda 500ms para garantir que backend processou
        await new Promise(resolve => setTimeout(resolve, 500))
        
        // ✅ Força reload dos dados
        await store.fetchMaintenances()
        
        closeModal()
      } catch (error) {
        console.error('❌ Erro ao salvar manutenção:', error)
        alert('Erro ao salvar manutenção. Tente novamente.')
      }
    }
    
    return {
      store,
      showModal,
      showViewModal,
      selectedMaintenance,
      filters,
      filteredMaintenances,
      getStatusBadge,
      formatDate,
      clearFilters,
      viewMaintenance,
      editMaintenance,
      deleteMaintenance,
      closeModal,
      saveMaintenance
    }
  }
}
</script>