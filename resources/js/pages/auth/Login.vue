<script setup lang="ts">
import AuthenticatedSessionController from '@/actions/App/Http/Controllers/Auth/AuthenticatedSessionController';
import InputError from '@/components/InputError.vue';
import TextLink from '@/components/TextLink.vue';
import { Button } from '@/components/ui/button';
import { Checkbox } from '@/components/ui/checkbox';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { register } from '@/routes';
import { request } from '@/routes/password';
import { Form, Head } from '@inertiajs/vue3';
import { LoaderCircle, ChevronRight, ArrowRight } from 'lucide-vue-next';
import { ref } from 'vue';

defineProps<{
    status?: string;
    canResetPassword: boolean;
}>();

const showPassword = ref(false);
const togglePasswordVisibility = () => {
    showPassword.value = !showPassword.value;
};
</script>

<template>
    <div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 p-4 relative overflow-hidden">
        <!-- Subtle background elements -->
        <div class="fixed inset-0 overflow-hidden pointer-events-none">
            <div class="absolute top-1/4 left-1/4 w-96 h-96 bg-emerald-500/5 rounded-full blur-3xl"></div>
            <div class="absolute bottom-1/4 right-1/4 w-80 h-80 bg-teal-500/5 rounded-full blur-3xl"></div>
        </div>

        <Head title="Sign In" />

        <div class="w-full max-w-md relative z-10">
            <!-- Brand section -->
            <div class="text-center mb-8">
                <h1 class="text-3xl font-bold text-white mb-2">Welcome back!</h1>
                <p class="text-slate-400 text-sm">Connect with your friends and communities.</p>
            </div>

            <!-- Form card -->
            <div class="bg-slate-800/80 backdrop-blur-sm rounded-2xl shadow-2xl p-8 border border-slate-700/50">
                <div v-if="status" class="mb-6 text-center text-sm font-medium text-emerald-400 bg-emerald-500/10 p-3 rounded-xl border border-emerald-500/20">
                    {{ status }}
                </div>

                <Form
                    v-bind="AuthenticatedSessionController.store.form()"
                    :reset-on-success="['password']"
                    v-slot="{ errors, processing }"
                    class="space-y-6"
                >
                    <!-- Email field -->
                    <div class="space-y-2">
                        <label for="email" class="text-slate-300 text-sm font-medium">Email</label>
                        <Input
                            id="email"
                            type="email"
                            name="email"
                            required
                            autofocus
                            :tabindex="1"
                            autocomplete="email"
                            placeholder="you@example.com"
                            class="h-12 bg-slate-900/50 border border-slate-600/50 text-white placeholder-slate-400 focus:border-emerald-500 focus:ring-1 focus:ring-emerald-500 rounded-xl transition-all duration-200"
                        />
                        <InputError :message="errors.email" class="text-red-400 text-sm" />
                    </div>

                    <!-- Password field -->
                    <div class="space-y-2">
                        <label for="password" class="text-slate-300 text-sm font-medium">Password</label>
                        <div class="relative">
                            <Input
                                id="password"
                                :type="showPassword ? 'text' : 'password'"
                                name="password"
                                required
                                :tabindex="2"
                                autocomplete="current-password"
                                placeholder="Enter your password"
                                class="h-12 bg-slate-900/50 border border-slate-600/50 text-white placeholder-slate-400 focus:border-emerald-500 focus:ring-1 focus:ring-emerald-500 rounded-xl transition-all duration-200 pr-10"
                            />
                            <button
                                type="button"
                                @click="togglePasswordVisibility"
                                class="absolute right-3 top-1/2 transform -translate-y-1/2 text-slate-400 hover:text-slate-300 transition-colors"
                                :tabindex="-1"
                            >
                                <span class="text-xs font-medium">{{ showPassword ? 'Hide' : 'Show' }}</span>
                            </button>
                        </div>
                        <InputError :message="errors.password" class="text-red-400 text-sm" />
                    </div>

                    <!-- Remember me and Forgot password -->
                    <div class="flex items-center justify-between py-2">
                        <Label for="remember" class="flex items-center space-x-3 cursor-pointer group">
                            <Checkbox
                                id="remember"
                                name="remember"
                                :tabindex="3"
                                class="border-slate-600 data-[state=checked]:bg-emerald-500 data-[state=checked]:border-emerald-500 rounded"
                            />
                            <span class="text-sm text-slate-400 group-hover:text-slate-300 transition-colors">Remember me</span>
                        </Label>
                        <TextLink
                            v-if="canResetPassword"
                            :href="request()"
                            class="text-sm text-emerald-400 hover:text-emerald-300 transition-colors font-medium"
                            :tabindex="5"
                        >
                            Forgot password?
                        </TextLink>
                    </div>

                    <!-- Submit button -->
                    <Button
                        type="submit"
                        class="w-full h-12 bg-gradient-to-r from-emerald-500 to-teal-500 hover:from-emerald-600 hover:to-teal-600 text-white font-semibold transition-all duration-200 rounded-xl shadow-lg hover:shadow-emerald-500/20 group"
                        :tabindex="4"
                        :disabled="processing"
                    >
                        <LoaderCircle v-if="processing" class="h-4 w-4 animate-spin mr-2" />
                        <template v-else>
                            <span>Sign in</span>
                            <ArrowRight class="h-4 w-4 ml-2 group-hover:translate-x-1 transition-transform" />
                        </template>
                    </Button>
                </Form>

                <!-- Divider -->
                <div class="my-8">
                    <div class="flex items-center">
                        <div class="flex-1 border-t border-slate-700"></div>
                    </div>
                </div>

                <!-- Sign up link -->
                <p class="text-center text-slate-400 text-sm">
                    Don't have an account?
                    <TextLink :href="register()" class="text-emerald-400 hover:text-emerald-300 font-medium transition-colors ml-1">
                        Sign up
                    </TextLink>
                </p>
            </div>
        </div>
    </div>
</template>

<style scoped>
input::placeholder {
    color: #94a3b8;
}

input:focus {
    outline: none;
    box-shadow: 0 0 0 1px #10b981;
}
</style>
