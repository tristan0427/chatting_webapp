<script setup lang="ts">
import RegisteredUserController from '@/actions/App/Http/Controllers/Auth/RegisteredUserController';
import InputError from '@/components/InputError.vue';
import TextLink from '@/components/TextLink.vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { login } from '@/routes';
import { Form, Head } from '@inertiajs/vue3';
import { LoaderCircle, ChevronRight, ArrowRight } from 'lucide-vue-next';
import { ref } from 'vue';

const showPassword = ref(false);
const showPasswordConfirmation = ref(false);

const togglePasswordVisibility = () => {
    showPassword.value = !showPassword.value;
};

const togglePasswordConfirmationVisibility = () => {
    showPasswordConfirmation.value = !showPasswordConfirmation.value;
};
</script>

<template>
    <div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 p-4 relative overflow-hidden">
        <!-- Subtle background elements -->
        <div class="fixed inset-0 overflow-hidden pointer-events-none">
            <div class="absolute top-1/4 right-1/4 w-96 h-96 bg-emerald-500/5 rounded-full blur-3xl"></div>
            <div class="absolute bottom-1/4 left-1/4 w-80 h-80 bg-teal-500/5 rounded-full blur-3xl"></div>
        </div>

        <Head title="Create Account" />

        <div class="w-full max-w-md relative z-10">
            <!-- Brand section -->
            <div class="text-center mb-8">
                <div class="w-12 h-12 bg-gradient-to-br from-emerald-400 to-teal-500 rounded-xl flex items-center justify-center mx-auto mb-6 shadow-lg">
                    <ChevronRight class="h-6 w-6 text-white" />
                </div>
                <h1 class="text-3xl font-bold text-white mb-2">Create Account</h1>
                <p class="text-slate-400 text-sm">Join us today and get started</p>
            </div>

            <!-- Form card -->
            <div class="bg-slate-800/80 backdrop-blur-sm rounded-2xl shadow-2xl p-8 border border-slate-700/50">
                <Form
                    v-bind="RegisteredUserController.store.form()"
                    :reset-on-success="['password', 'password_confirmation']"
                    v-slot="{ errors, processing }"
                    class="space-y-6"
                >
                    <!-- Name field -->
                    <div class="space-y-2">
                        <label for="name" class="text-slate-300 text-sm font-medium">Full Name</label>
                        <Input
                            id="name"
                            type="text"
                            name="name"
                            required
                            autofocus
                            :tabindex="1"
                            autocomplete="name"
                            placeholder="John Doe"
                            class="h-12 bg-slate-900/50 border border-slate-600/50 text-white placeholder-slate-400 focus:border-emerald-500 focus:ring-1 focus:ring-emerald-500 rounded-xl transition-all duration-200"
                        />
                        <InputError :message="errors.name" class="text-red-400 text-sm" />
                    </div>

                    <!-- Email field -->
                    <div class="space-y-2">
                        <label for="email" class="text-slate-300 text-sm font-medium">Email</label>
                        <Input
                            id="email"
                            type="email"
                            name="email"
                            required
                            :tabindex="2"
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
                                :tabindex="3"
                                autocomplete="new-password"
                                placeholder="Create a strong password"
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

                    <!-- Confirm Password field -->
                    <div class="space-y-2">
                        <label for="password_confirmation" class="text-slate-300 text-sm font-medium">Confirm Password</label>
                        <div class="relative">
                            <Input
                                id="password_confirmation"
                                :type="showPasswordConfirmation ? 'text' : 'password'"
                                name="password_confirmation"
                                required
                                :tabindex="4"
                                autocomplete="new-password"
                                placeholder="Confirm your password"
                                class="h-12 bg-slate-900/50 border border-slate-600/50 text-white placeholder-slate-400 focus:border-emerald-500 focus:ring-1 focus:ring-emerald-500 rounded-xl transition-all duration-200 pr-10"
                            />
                            <button
                                type="button"
                                @click="togglePasswordConfirmationVisibility"
                                class="absolute right-3 top-1/2 transform -translate-y-1/2 text-slate-400 hover:text-slate-300 transition-colors"
                                :tabindex="-1"
                            >
                                <span class="text-xs font-medium">{{ showPasswordConfirmation ? 'Hide' : 'Show' }}</span>
                            </button>
                        </div>
                        <InputError :message="errors.password_confirmation" class="text-red-400 text-sm" />
                    </div>

                    <!-- Submit button -->
                    <Button
                        type="submit"
                        class="w-full h-12 bg-gradient-to-r from-emerald-500 to-teal-500 hover:from-emerald-600 hover:to-teal-600 text-white font-semibold transition-all duration-200 rounded-xl shadow-lg hover:shadow-emerald-500/20 group mt-8"
                        :tabindex="5"
                        :disabled="processing"
                    >
                        <LoaderCircle v-if="processing" class="h-4 w-4 animate-spin mr-2" />
                        <template v-else>
                            <span>Create Account</span>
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

                <!-- Sign in link -->
                <p class="text-center text-slate-400 text-sm">
                    Already have an account?
                    <TextLink :href="login()" class="text-emerald-400 hover:text-emerald-300 font-medium transition-colors ml-1">
                        Sign in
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
