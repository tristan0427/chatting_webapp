<script setup lang="ts">
import { onMounted, onBeforeUnmount, reactive, computed, nextTick } from 'vue';
import { Head, usePage } from '@inertiajs/vue3';

// Types
interface User {
    id: number;
    name: string;
    email: string;
    avatar?: string;
}

interface Message {
    id: number;
    body: string;
    sender_id: number;
    created_at: string;
    sender?: { id: number; name: string };
}

const page = usePage();

// Reactive state
const state = reactive({
    users: [] as User[],
    activeType: 'community' as 'community' | 'direct' | 'profile',
    activeUserId: null as number | null,
    messages: [] as Message[],
    newMessage: '',
    lastId: 0,
    profileForm: {
        name: page.props.auth.user.name as string,
        email: page.props.auth.user.email as string,
        avatar: null as File | null,
        password: '',
        password_confirmation: '',
    },
});

let poller: ReturnType<typeof setInterval> | null = null;

const csrf = (): string =>
    (document.querySelector('meta[name="csrf-token"]') as HTMLMetaElement)?.content ?? '';

// Fetch users list
async function fetchUsers() {
    const res = await fetch('/chat/users', { credentials: 'same-origin' });
    state.users = await res.json();
}

// Deduplicate messages
function deduplicateMessages(newMessages: Message[]): Message[] {
    const existingIds = new Set(state.messages.map(m => m.id));
    return newMessages.filter(m => !existingIds.has(m.id));
}

// Fetch messages
async function fetchMessages({
                                 community = false,
                                 userId = null,
                                 after = null,
                             }: {
    community?: boolean;
    userId?: number | null;
    after?: number | null;
} = {}) {
    if (state.activeType === 'profile') return;

    const params = new URLSearchParams();
    if (community) params.set('global', '1');
    if (userId) params.set('user_id', String(userId));
    if (after) params.set('after', String(after));

    const res = await fetch('/chat/messages?' + params.toString(), { credentials: 'same-origin' });
    const data: Message[] = await res.json();

    if (after) {
        const newMessages = deduplicateMessages(data);
        state.messages.push(...newMessages);
    } else {
        state.messages = data;
    }

    if (state.messages.length) {
        state.lastId = Math.max(...state.messages.map(m => m.id));
        await nextTick();
        scrollToBottom();
    }
}

// Sidebar actions
function pickCommunity() {
    state.activeType = 'community';
    state.activeUserId = null;
    state.messages = [];
    state.lastId = 0;
    fetchMessages({ community: true });
    restartPolling();
}
function pickDirect(userId: number) {
    state.activeType = 'direct';
    state.activeUserId = userId;
    state.messages = [];
    state.lastId = 0;
    fetchMessages({ userId });
    restartPolling();
}
function pickProfile() {
    state.activeType = 'profile';
    stopPolling();
}

// Send message
async function sendMessage() {
    const body = state.newMessage.trim();
    if (!body) return;

    const payload = {
        body,
        receiver_id: state.activeType === 'direct' ? state.activeUserId : null,
    };

    const res = await fetch('/chat/messages', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            'X-CSRF-TOKEN': csrf(),
        },
        credentials: 'same-origin',
        body: JSON.stringify(payload),
    });

    if (res.ok) {
        const newMsg: Message = await res.json();
        state.newMessage = '';
        if (!state.messages.some(m => m.id === newMsg.id)) {
            state.messages.push(newMsg);
            state.lastId = newMsg.id;
            await nextTick();
            scrollToBottom();
        }
    }
}

// Profile update
async function updateProfile() {
    const formData = new FormData();
    formData.append('name', state.profileForm.name);
    formData.append('email', state.profileForm.email);

    if (state.profileForm.password) {
        formData.append('password', state.profileForm.password);
        formData.append('password_confirmation', state.profileForm.password_confirmation);
    }
    if (state.profileForm.avatar) {
        formData.append('avatar', state.profileForm.avatar);
    }

    formData.append('_method', 'PATCH');
    const res = await fetch('/settings/profile', {
        method: 'POST',
        headers: { 'X-CSRF-TOKEN': csrf() },
        body: formData,
    });

    if (res.ok) {
        try {
            const data = await res.json();
            if (data.success) {
                window.location.reload();
            } else {
                console.error('Profile update failed:', data);
            }
        } catch {
            window.location.reload();
        }
    } else {
        console.error('Profile update failed:', await res.text());
    }
}

// Polling
function startPolling() {
    stopPolling();
    poller = setInterval(() => {
        if (state.lastId > 0 && state.activeType !== 'profile') {
            fetchMessages({
                community: state.activeType === 'community',
                userId: state.activeUserId,
                after: state.lastId,
            });
        }
    }, 2000);
}
function stopPolling() {
    if (poller) {
        clearInterval(poller);
        poller = null;
    }
}
function restartPolling() {
    stopPolling();
    startPolling();
}

// Scroll
function scrollToBottom() {
    const box = document.getElementById('messagesBox');
    if (box) setTimeout(() => (box.scrollTop = box.scrollHeight), 10);
}

onMounted(async () => {
    await fetchUsers();
    pickCommunity();
    startPolling();
});
onBeforeUnmount(stopPolling);

const activeTitle = computed(() => {
    if (state.activeType === 'community') return 'Community Chat';
    if (state.activeType === 'profile') return 'Profile Settings';
    const u = state.users.find(u => u.id === state.activeUserId);
    return u ? u.name : 'Direct Chat';
});

const avatarPreviewUrl = computed(() => {
    if (state.profileForm.avatar) {
        return URL.createObjectURL(state.profileForm.avatar);
    }
    return '';
});

// Logout
async function logout() {
    await fetch('/logout', {
        method: 'POST',
        headers: { 'X-CSRF-TOKEN': csrf() },
    });
    window.location.href = '/';
}
</script>

<template>
    <div class="h-screen bg-slate-900 flex overflow-hidden">
        <Head title="Chat" />

        <!-- Sidebar -->
        <aside class="w-1/3 bg-slate-800 border-r border-slate-700 flex flex-col">
            <!-- Profile Header -->
            <div class="p-6 border-b border-slate-700 flex items-center space-x-4">
                <img
                    v-if="$page.props.auth.user.avatar"
                    :src="`/storage/${$page.props.auth.user.avatar}`"
                    class="w-12 h-12 rounded-full object-cover"
                    alt="User avatar"
                />
                <div v-else class="w-12 h-12 rounded-full bg-emerald-500 flex items-center justify-center text-white font-bold">
                    {{ $page.props.auth.user.name.substring(0,1).toUpperCase() }}
                </div>
                <div class="flex-1">
                    <h2 class="text-lg font-semibold text-white">{{ $page.props.auth.user.name }}</h2>
                    <p class="text-sm text-slate-400">{{ $page.props.auth.user.email }}</p>
                </div>
                <button
                    @click="pickProfile"
                    class="p-2 rounded-lg bg-slate-700 hover:bg-slate-600 text-slate-300 hover:text-white transition-colors"
                    title="Settings"
                >
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
                    </svg>
                </button>
                <button
                    @click="logout"
                    class="p-2 rounded-lg bg-red-500/20 hover:bg-red-500/30 text-red-400 hover:text-red-300 transition-colors"
                    title="Logout"
                >
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"/>
                    </svg>
                </button>
            </div>

            <div class="p-4">
                <button
                    @click="pickCommunity"
                    :class="[
            'w-full text-left px-4 py-2 rounded',
            state.activeType === 'community'
              ? 'bg-emerald-500 text-white'
              : 'text-slate-300 hover:bg-slate-700',
          ]"
                >
                    Community Chat
                </button>
            </div>

            <!-- Direct Messages -->
            <div class="flex-1 overflow-y-auto px-4 space-y-1">
                <h3 class="text-sm text-slate-500 uppercase mb-2">Direct Messages</h3>
                <button
                    v-for="u in state.users"
                    :key="u.id"
                    @click="pickDirect(u.id)"
                    :class="[
            'w-full flex items-center space-x-3 px-3 py-2 rounded',
            state.activeType === 'direct' && state.activeUserId === u.id
              ? 'bg-emerald-500 text-white'
              : 'text-slate-300 hover:bg-slate-700',
          ]"
                >
          <span class="w-8 h-8 rounded-full bg-slate-600 flex items-center justify-center text-white">
            {{ u.name.substring(0,1).toUpperCase() }}
          </span>
                    <span>{{ u.name }}</span>
                </button>
            </div>
        </aside>

        <!-- Main Chat Area -->
        <main class="flex-1 flex flex-col bg-slate-900 min-w-0">
            <!-- Header -->
            <header class="bg-slate-800 border-b border-slate-700 px-6 py-4 flex-shrink-0">
                <h1 class="text-xl font-semibold text-white">{{ activeTitle }}</h1>
            </header>

            <!-- Chat Content -->
            <div class="flex-1 flex flex-col min-h-0">
                <!-- Chat Messages View -->
                <div v-if="state.activeType !== 'profile'" class="flex-1 flex flex-col min-h-0">
                    <!-- Messages Container -->
                    <div id="messagesBox" class="flex-1 overflow-y-auto px-6 py-4 space-y-3">
                        <div
                            v-for="m in state.messages"
                            :key="m.id"
                            :class="['flex', m.sender_id === $page.props.auth.user.id ? 'justify-end' : 'justify-start']"
                        >
                            <div
                                :class="[
                'max-w-md px-4 py-2 rounded-lg',
                m.sender_id === $page.props.auth.user.id
                  ? 'bg-emerald-500 text-white'
                  : 'bg-slate-700 text-slate-100',
              ]"
                            >
                                <div v-if="m.sender_id !== $page.props.auth.user.id" class="text-xs font-medium mb-1">
                                    {{ m.sender?.name }}
                                </div>
                                <div class="text-sm">{{ m.body }}</div>
                                <div class="text-xs opacity-60 mt-1">
                                    {{ new Date(m.created_at).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) }}
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Message Input - Fixed at bottom -->
                    <div class="bg-slate-800 border-t border-slate-700 px-6 py-4 flex-shrink-0">
                        <form @submit.prevent="sendMessage" class="flex space-x-4">
                            <input
                                v-model="state.newMessage"
                                type="text"
                                placeholder="Type a message..."
                                class="flex-1 px-4 py-2 bg-slate-700 text-white rounded focus:ring-1 focus:ring-emerald-500 focus:outline-none"
                            />
                            <button
                                type="submit"
                                class="px-6 py-2 bg-emerald-500 text-white rounded hover:bg-emerald-600 focus:outline-none focus:ring-1 focus:ring-emerald-500"
                            >
                                Send
                            </button>
                        </form>
                    </div>
                </div>

                <!-- Profile Settings View -->
                <div v-else class="flex-1 overflow-y-auto px-6 py-6">
                    <form @submit.prevent="updateProfile" class="max-w-md mx-auto space-y-6">
                        <div class="flex flex-col items-center space-y-4">
                            <img
                                v-if="state.profileForm.avatar"
                                :src="avatarPreviewUrl"
                                class="w-24 h-24 rounded-full object-cover"
                                alt="Avatar preview"
                            />
                            <img
                                v-else-if="$page.props.auth.user.avatar"
                                :src="`/storage/${$page.props.auth.user.avatar}`"
                                class="w-24 h-24 rounded-full object-cover"
                                alt="User avatar"
                            />
                            <div
                                v-else
                                class="w-24 h-24 rounded-full bg-emerald-500 flex items-center justify-center text-white font-bold text-2xl"
                            >
                                {{ $page.props.auth.user.name.substring(0,1).toUpperCase() }}
                            </div>
                            <input
                                type="file"
                                accept="image/*"
                                @change="e => state.profileForm.avatar = (e.target as HTMLInputElement).files?.[0] ?? null"
                                class="text-sm text-slate-400"
                            />
                        </div>

                        <div>
                            <label class="block text-slate-300 text-sm mb-1">Name</label>
                            <input v-model="state.profileForm.name" type="text" class="w-full px-3 py-2 bg-slate-700 text-white rounded" />
                        </div>
                        <div>
                            <label class="block text-slate-300 text-sm mb-1">Email</label>
                            <input v-model="state.profileForm.email" type="email" class="w-full px-3 py-2 bg-slate-700 text-white rounded" />
                        </div>
                        <div>
                            <label class="block text-slate-300 text-sm mb-1">New Password</label>
                            <input v-model="state.profileForm.password" type="password" class="w-full px-3 py-2 bg-slate-700 text-white rounded" />
                        </div>
                        <div>
                            <label class="block text-slate-300 text-sm mb-1">Confirm Password</label>
                            <input v-model="state.profileForm.password_confirmation" type="password" class="w-full px-3 py-2 bg-slate-700 text-white rounded" />
                        </div>
                        <button type="submit" class="w-full py-2 bg-emerald-500 text-white rounded hover:bg-emerald-600">
                            Save Changes
                        </button>
                    </form>
                </div>
            </div>
        </main>
    </div>
</template>

<style scoped>
#messagesBox {
    scroll-behavior: smooth;
}
</style>
