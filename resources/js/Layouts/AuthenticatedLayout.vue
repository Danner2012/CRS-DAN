<script setup>
import { ref } from 'vue';
import { Link, usePage } from '@inertiajs/vue3';
import { 
    LayoutDashboard, 
    User, 
    Settings, 
    LogOut, 
    Menu, 
    X, 
    ChevronRight,
    Bell,
    Search
} from 'lucide-vue-next';
import Dropdown from '@/Components/Dropdown.vue';
import DropdownLink from '@/Components/DropdownLink.vue';

const isSidebarOpen = ref(true);
const isMobileMenuOpen = ref(false);

const toggleSidebar = () => {
    isSidebarOpen.value = !isSidebarOpen.value;
};

const toggleMobileMenu = () => {
    isMobileMenuOpen.value = !isMobileMenuOpen.value;
};

const navigation = [
    { name: 'Dashboard', href: route('dashboard'), icon: LayoutDashboard, active: route().current('dashboard') },
    { name: 'Profile', href: route('profile.edit'), icon: User, active: route().current('profile.edit') },
];
</script>

<template>
    <div class="min-h-screen bg-gray-50 flex">
        <!-- Sidebar Desktop -->
        <aside 
            :class="[
                isSidebarOpen ? 'w-64' : 'w-20',
                'bg-slate-900 text-white transition-all duration-300 ease-in-out hidden md:flex flex-col sticky top-0 h-screen z-40'
            ]"
        >
            <!-- Logo Area -->
            <div class="h-16 flex items-center px-6 border-b border-slate-800">
                <Link :href="route('dashboard')" class="flex items-center space-x-3">
                    <div class="bg-indigo-600 p-1.5 rounded-lg">
                        <LayoutDashboard class="w-6 h-6 text-white" />
                    </div>
                    <span v-if="isSidebarOpen" class="font-bold text-xl tracking-wider">CRS-DAN</span>
                </Link>
            </div>

            <!-- Navigation Links -->
            <nav class="flex-1 py-6 px-4 space-y-2 overflow-y-auto">
                <Link 
                    v-for="item in navigation" 
                    :key="item.name" 
                    :href="item.href"
                    :class="[
                        item.active 
                            ? 'bg-indigo-600 text-white' 
                            : 'text-slate-400 hover:bg-slate-800 hover:text-white',
                        'flex items-center p-3 rounded-xl transition-all duration-200 group relative'
                    ]"
                >
                    <component :is="item.icon" :class="[isSidebarOpen ? 'mr-3' : 'mx-auto', 'w-5 h-5 flex-shrink-0']" />
                    <span v-if="isSidebarOpen" class="font-medium truncate">{{ item.name }}</span>
                    
                    <!-- Tooltip when sidebar collapsed -->
                    <span v-if="!isSidebarOpen" class="absolute left-16 bg-slate-900 text-white px-2 py-1 rounded text-sm opacity-0 group-hover:opacity-100 transition-opacity whitespace-nowrap z-50 pointer-events-none">
                        {{ item.name }}
                    </span>
                </Link>
            </nav>

            <!-- Bottom Area -->
            <div class="p-4 border-t border-slate-800">
                <button 
                    @click="toggleSidebar"
                    class="w-full flex items-center p-3 text-slate-400 hover:bg-slate-800 hover:text-white rounded-xl transition-all"
                >
                    <ChevronRight :class="['w-5 h-5 transition-transform duration-300 mx-auto', isSidebarOpen ? 'rotate-180' : '']" />
                    <span v-if="isSidebarOpen" class="ml-3 font-medium">Colapsar</span>
                </button>
            </div>
        </aside>

        <!-- Sidebar Mobile Overlay -->
        <div 
            v-if="isMobileMenuOpen" 
            class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 md:hidden"
            @click="isMobileMenuOpen = false"
        ></div>

        <!-- Sidebar Mobile -->
        <aside 
            :class="[
                isMobileMenuOpen ? 'translate-x-0' : '-translate-x-full',
                'fixed inset-y-0 left-0 w-64 bg-slate-900 text-white z-50 md:hidden transition-transform duration-300 ease-in-out flex flex-col'
            ]"
        >
            <div class="h-16 flex items-center justify-between px-6 border-b border-slate-800">
                <span class="font-bold text-xl tracking-wider">CRS-DAN</span>
                <button @click="isMobileMenuOpen = false" class="text-slate-400 hover:text-white">
                    <X class="w-6 h-6" />
                </button>
            </div>
            <nav class="flex-1 py-6 px-4 space-y-2 overflow-y-auto">
                <Link 
                    v-for="item in navigation" 
                    :key="item.name" 
                    :href="item.href"
                    @click="isMobileMenuOpen = false"
                    :class="[
                        item.active 
                            ? 'bg-indigo-600 text-white' 
                            : 'text-slate-400 hover:bg-slate-800 hover:text-white',
                        'flex items-center p-3 rounded-xl'
                    ]"
                >
                    <component :is="item.icon" class="mr-3 w-5 h-5" />
                    <span class="font-medium">{{ item.name }}</span>
                </Link>
            </nav>
        </aside>

        <!-- Main Content Area -->
        <div class="flex-1 flex flex-col min-w-0 overflow-hidden">
            <!-- Navbar -->
            <header class="h-16 bg-white border-b border-gray-200 sticky top-0 z-30 flex items-center justify-between px-4 sm:px-8">
                <div class="flex items-center">
                    <button 
                        @click="isMobileMenuOpen = true" 
                        class="md:hidden p-2 text-gray-500 hover:bg-gray-100 rounded-lg mr-2"
                    >
                        <Menu class="w-6 h-6" />
                    </button>
                    
                    <!-- Search Bar (Placeholder) -->
                    <div class="hidden sm:flex items-center bg-gray-100 rounded-full px-4 py-1.5 w-64 focus-within:ring-2 focus-within:ring-indigo-500 transition-all">
                        <Search class="w-4 h-4 text-gray-400 mr-2" />
                        <input type="text" placeholder="Buscar..." class="bg-transparent border-none focus:ring-0 text-sm w-full p-0 h-auto" />
                    </div>
                </div>

                <div class="flex items-center space-x-3 sm:space-x-4">
                    <!-- Notifications -->
                    <button class="p-2 text-gray-400 hover:text-gray-600 hover:bg-gray-100 rounded-full transition-colors relative">
                        <Bell class="w-5 h-5" />
                        <span class="absolute top-1.5 right-1.5 w-2 h-2 bg-red-500 rounded-full border-2 border-white"></span>
                    </button>

                    <div class="h-8 w-px bg-gray-200 mx-1"></div>

                    <!-- User Profile Dropdown -->
                    <div class="relative">
                        <Dropdown align="right" width="48">
                            <template #trigger>
                                <button class="flex items-center space-x-3 p-1 rounded-full hover:bg-gray-100 transition-colors focus:outline-none">
                                    <div class="w-8 h-8 rounded-full bg-indigo-100 flex items-center justify-center text-indigo-700 font-bold border border-indigo-200">
                                        {{ $page.props.auth.user.name.charAt(0).toUpperCase() }}
                                    </div>
                                    <span class="hidden sm:inline text-sm font-semibold text-gray-700 mr-1">{{ $page.props.auth.user.name }}</span>
                                </button>
                            </template>

                            <template #content>
                                <div class="px-4 py-2 border-b border-gray-100">
                                    <p class="text-xs text-gray-500 uppercase font-bold tracking-wider">Mi Cuenta</p>
                                </div>
                                <DropdownLink :href="route('profile.edit')" class="flex items-center">
                                    <User class="w-4 h-4 mr-2" /> Perfil
                                </DropdownLink>
                                <div class="border-t border-gray-100"></div>
                                <DropdownLink :href="route('logout')" method="post" as="button" class="flex items-center text-red-600">
                                    <LogOut class="w-4 h-4 mr-2" /> Salir
                                </DropdownLink>
                            </template>
                        </Dropdown>
                    </div>
                </div>
            </header>

            <!-- Page Body -->
            <main class="flex-1 overflow-y-auto p-4 sm:p-8">
                <!-- Optional Breadcrumbs / Header -->
                <div v-if="$slots.header" class="mb-8">
                    <slot name="header" />
                </div>

                <!-- Content Slot -->
                <slot />
            </main>
        </div>
    </div>
</template>

<style>
/* Custom transitions and scrollbar */
::-webkit-scrollbar {
    width: 6px;
    height: 6px;
}
::-webkit-scrollbar-track {
    background: transparent;
}
::-webkit-scrollbar-thumb {
    background: #cbd5e1;
    border-radius: 10px;
}
::-webkit-scrollbar-thumb:hover {
    background: #94a3b8;
}
</style>
