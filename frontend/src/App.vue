<template>
  <div id="app" class="min-h-screen bg-gradient-to-br from-blue-50 via-indigo-50 to-purple-50">
    <!-- Header Fixo -->
    <header class="bg-white shadow-sm">
      <div class="px-4 mx-auto max-w-7xl sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-16">
          <div class="flex items-center space-x-3">
            <div class="flex items-center justify-center w-10 h-10 rounded-lg bg-gradient-to-br from-blue-600 to-purple-600">
              <span class="text-lg font-bold text-white">M</span>
            </div>
            <div>
              <h1 class="text-lg font-bold text-gray-800">Manutenção+</h1>
              <p class="text-xs text-gray-500">Gestão Inteligente</p>
            </div>
          </div>

          <!-- Abas de Navegação -->
          <nav class="hidden space-x-1 md:flex">
            <button
              @click="currentView = 'analise'"
              class="px-6 py-2 text-sm font-medium transition-colors rounded-lg"
              :class="currentView === 'analise' ? 'bg-blue-600 text-white' : 'text-gray-600 hover:bg-gray-100'"
            >
              📊 Análise & Calendário
            </button>
            <button
              @click="currentView = 'gestao'"
              class="px-6 py-2 text-sm font-medium transition-colors rounded-lg"
              :class="currentView === 'gestao' ? 'bg-blue-600 text-white' : 'text-gray-600 hover:bg-gray-100'"
            >
              🔧 Gestão & Equipamentos
            </button>
          </nav>

          <div class="flex items-center justify-center rounded-full w-9 h-9 bg-gradient-to-br from-blue-500 to-purple-500">
            <span class="text-sm font-bold text-white">A</span>
          </div>
        </div>
      </div>
    </header>

    <!-- Conteúdo - Telas Separadas (sem scroll entre elas) -->
    <main class="px-4 py-8 mx-auto max-w-7xl sm:px-6 lg:px-8">
      <!-- TELA 1: Dashboard + Calendário -->
      <div v-if="currentView === 'analise'" class="space-y-8">
        <!-- Dashboard (Gráficos) -->
        <div class="mb-8">
          <h2 class="mb-6 text-2xl font-bold text-gray-800">Dashboard</h2>
          <DashboardView />
        </div>

        <!-- Calendário -->
        <div class="mt-8">
          <h2 class="mb-6 text-2xl font-bold text-gray-800">Calendário</h2>
          <CalendarioView />
        </div>
      </div>

      <!-- TELA 2: Lista de Manutenções + Equipamentos -->
      <div v-if="currentView === 'gestao'" class="space-y-8">
        <!-- Lista de Manutenções -->
        <div class="mb-8">
          <h2 class="mb-6 text-2xl font-bold text-gray-800">Lista de Manutenções</h2>
          <ManutencoesView />
        </div>

        <!-- Equipamentos -->
        <div class="mt-8">
          <h2 class="mb-6 text-2xl font-bold text-gray-800">Equipamentos</h2>
          <MaquinasView />
        </div>
      </div>
    </main>

    <!-- Mobile Navigation (Botões Fixos) -->
    <nav class="fixed bottom-0 left-0 right-0 bg-white border-t border-gray-200 shadow-lg md:hidden">
      <div class="flex justify-around py-3">
        <button
          @click="currentView = 'analise'"
          class="flex flex-col items-center px-4 py-2 transition-colors rounded-lg"
          :class="currentView === 'analise' ? 'text-blue-600 bg-blue-50' : 'text-gray-500'"
        >
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" />
          </svg>
          <span class="mt-1 text-xs font-medium">Análise</span>
        </button>
        <button
          @click="currentView = 'gestao'"
          class="flex flex-col items-center px-4 py-2 transition-colors rounded-lg"
          :class="currentView === 'gestao' ? 'text-blue-600 bg-blue-50' : 'text-gray-500'"
        >
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
          </svg>
          <span class="mt-1 text-xs font-medium">Gestão</span>
        </button>
      </div>
    </nav>
  </div>
</template>

<script>
import { ref, watch } from 'vue'
import { useMaintenanceStore } from './store'
import DashboardView from './views/dashboard.vue'
import CalendarioView from './views/calendario.vue'
import ManutencoesView from './views/Manutencoes.vue'
import MaquinasView from './views/maquinas.vue'

export default {
  name: 'App',
  components: {
    DashboardView,
    CalendarioView,
    ManutencoesView,
    MaquinasView
  },
  
  setup() {
    const store = useMaintenanceStore()
    const currentView = ref('analise') // Inicia na primeira tela
    
    // ✅ Recarrega dados ao trocar para tela de gestão
    watch(currentView, async (newView) => {
      console.log('🔄 Mudando para tela:', newView)
      
      if (newView === 'gestao') {
        console.log('🔄 Recarregando dados para tela de gestão...')
        await store.fetchMaintenances()
        console.log('✅ Dados recarregados!')
      }
    })
    
    return {
      currentView
    }
  }
}
</script>

<style>
body {
  font-family: 'Inter', sans-serif;
  margin: 0;
  padding: 0;
}

#app {
  padding-bottom: 80px;
}

@media (min-width: 768px) {
  #app {
    padding-bottom: 0;
  }
}

/* Transição suave entre telas */
main > div {
  animation: fadeIn 0.3s ease-in;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>