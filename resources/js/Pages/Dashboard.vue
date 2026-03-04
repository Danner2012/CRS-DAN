<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head } from '@inertiajs/vue3';
import { 
    Users, 
    TrendingUp, 
    DollarSign, 
    Activity,
    ArrowUpRight,
    ArrowDownRight
} from 'lucide-vue-next';

const stats = [
    { name: 'Usuarios Totales', value: '1,234', icon: Users, change: '+12%', changeType: 'increase' },
    { name: 'Ingresos Mensuales', value: '$12,875', icon: DollarSign, change: '+8.2%', changeType: 'increase' },
    { name: 'Tasa de Conversión', value: '3.15%', icon: TrendingUp, change: '-2.4%', changeType: 'decrease' },
    { name: 'Sesiones Activas', value: '42', icon: Activity, change: '+18%', changeType: 'increase' },
];
</script>

<template>
    <Head title="Dashboard" />

    <AuthenticatedLayout>
        <template #header>
            <div>
                <h1 class="text-2xl font-bold text-gray-900">Bienvenido de nuevo, {{ $page.props.auth.user.name }} 👋</h1>
                <p class="text-gray-500 mt-1">Aquí tienes un resumen de lo que está pasando hoy.</p>
            </div>
        </template>

        <div class="space-y-8">
            <!-- Stats Grid -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                <div v-for="stat in stats" :key="stat.name" class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
                    <div class="flex items-center justify-between mb-4">
                        <div class="p-2.5 bg-indigo-50 rounded-xl text-indigo-600">
                            <component :is="stat.icon" class="w-6 h-6" />
                        </div>
                        <div :class="[
                            stat.changeType === 'increase' ? 'text-green-600 bg-green-50' : 'text-red-600 bg-red-50',
                            'flex items-center px-2 py-1 rounded-lg text-xs font-bold'
                        ]">
                            <ArrowUpRight v-if="stat.changeType === 'increase'" class="w-3 h-3 mr-1" />
                            <ArrowDownRight v-else class="w-3 h-3 mr-1" />
                            {{ stat.change }}
                        </div>
                    </div>
                    <h3 class="text-gray-500 text-sm font-medium">{{ stat.name }}</h3>
                    <p class="text-2xl font-bold text-gray-900 mt-1">{{ stat.value }}</p>
                </div>
            </div>

            <!-- Main Sections -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <!-- Recent Activity (Left/Large) -->
                <div class="lg:col-span-2 bg-white rounded-2xl shadow-sm border border-gray-100 overflow-hidden">
                    <div class="p-6 border-b border-gray-100 flex justify-between items-center">
                        <h3 class="font-bold text-gray-900">Actividad Reciente</h3>
                        <button class="text-indigo-600 text-sm font-semibold hover:text-indigo-700">Ver todo</button>
                    </div>
                    <div class="p-0">
                        <table class="w-full text-left">
                            <thead class="bg-gray-50 text-gray-500 text-xs uppercase tracking-wider font-bold">
                                <tr>
                                    <th class="px-6 py-4">Cliente</th>
                                    <th class="px-6 py-4">Estado</th>
                                    <th class="px-6 py-4 text-right">Monto</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-gray-100">
                                <tr v-for="i in 5" :key="i" class="hover:bg-gray-50 transition-colors">
                                    <td class="px-6 py-4 flex items-center">
                                        <div class="w-8 h-8 rounded-full bg-slate-200 mr-3"></div>
                                        <div>
                                            <p class="text-sm font-bold text-gray-900">Usuario de Ejemplo {{ i }}</p>
                                            <p class="text-xs text-gray-500">hace {{ i * 15 }} minutos</p>
                                        </div>
                                    </td>
                                    <td class="px-6 py-4">
                                        <span class="px-2.5 py-1 rounded-full text-[10px] font-bold uppercase tracking-wider bg-green-100 text-green-700">Completado</span>
                                    </td>
                                    <td class="px-6 py-4 text-right font-medium text-gray-900">
                                        ${{ (Math.random() * 1000).toFixed(2) }}
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- Side Panel (Right/Small) -->
                <div class="space-y-8">
                    <div class="bg-indigo-600 rounded-2xl p-6 text-white shadow-lg shadow-indigo-200">
                        <h3 class="font-bold text-lg mb-2">Upgrade a Pro</h3>
                        <p class="text-indigo-100 text-sm mb-4">Obtén acceso a reportes avanzados y herramientas exclusivas.</p>
                        <button class="w-full bg-white text-indigo-600 font-bold py-2.5 rounded-xl hover:bg-indigo-50 transition-colors">
                            Mejorar Plan
                        </button>
                    </div>

                    <div class="bg-white rounded-2xl shadow-sm border border-gray-100 p-6">
                        <h3 class="font-bold text-gray-900 mb-4">Tareas Pendientes</h3>
                        <div class="space-y-4">
                            <div v-for="i in 3" :key="i" class="flex items-start">
                                <input type="checkbox" class="mt-1 rounded border-gray-300 text-indigo-600 focus:ring-indigo-500" />
                                <div class="ml-3">
                                    <p class="text-sm font-medium text-gray-900">Revisar reporte de ventas {{ i }}</p>
                                    <p class="text-xs text-gray-500">Vence hoy a las 5:00 PM</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
