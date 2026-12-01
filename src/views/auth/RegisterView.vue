<script setup>
import { ref } from 'vue'
import { register } from '../../api/auth'
import { useNotificationStore } from '@/stores/notificationStore'
import router from '@/router'
const notificationStore = useNotificationStore()
const username = ref('')
const email = ref('')
const password = ref('')

const message = ref('')
const error = ref('')
const loading = ref(false)

const handleSubmit = async () => {
    message.value = ''
    error.value = ''
    loading.value = true

    try {
        const data = await register({
            username: username.value,
            email: email.value,
            password: password.value,
        })

        message.value = data.message || 'Account created successfully!'
        notificationStore.triggerNotification(message.value)

        setTimeout(() => {
            notificationStore.triggerNotification('سيتم توجيهك لصفحة تسجيل الدخول الان ')
        }, 800)

        setTimeout(() => {
            router.push('/login')
        }, 3000)
    } catch (err) {
        error.value = err.response?.data?.message || 'Something went wrong'
    } finally {
        loading.value = false
    }
}
</script>

<template>
    <main class="min-h-screen bg-background flex items-center justify-center p-fluid-p">
        <div
            class="w-full max-w-md bg-card-bg border border-custom-border rounded-2xl p-fluid-section shadow-sm"
        >
            <!-- العنوان والوصف -->
            <div class="text-center mb-6">
                <h1 class="text-fluid-h2 font-bold text-title tracking-tight">Register</h1>
                <p class="text-fluid-p text-sub mt-1">Create a new account to manage your tasks</p>
            </div>

            <!-- نموذج التسجيل -->
            <form @submit.prevent="handleSubmit" class="flex flex-col gap-fluid-gap">
                <div>
                    <label for="username" class="form-label">Username</label>
                    <input
                        id="username"
                        v-model="username"
                        type="text"
                        placeholder="Enter your username"
                        class="form-input"
                        required
                    />
                </div>

                <div>
                    <label for="email" class="form-label">Email</label>
                    <input
                        id="email"
                        v-model="email"
                        type="email"
                        placeholder="name@example.com"
                        class="form-input"
                        required
                    />
                </div>

                <div>
                    <label for="password" class="form-label">Password</label>
                    <input
                        id="password"
                        v-model="password"
                        type="password"
                        placeholder="••••••••"
                        class="form-input"
                        required
                    />
                </div>

                <button
                    type="submit"
                    :disabled="loading"
                    class="btn-primary w-full py-2.5 mt-2 disabled:opacity-50 disabled:cursor-not-allowed"
                >
                    {{ loading ? 'Registering...' : 'Register' }}
                </button>
            </form>

            <!-- رسائل النجاح والخطأ -->
            <p
                v-if="message"
                class="mt-4 p-3 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-700 text-fluid-xs text-center font-medium"
            >
                {{ message }}
            </p>

            <p
                v-if="error"
                class="mt-4 p-3 rounded-xl bg-rose-50 border border-rose-200 text-rose-700 text-fluid-xs text-center font-medium"
            >
                {{ error }}
            </p>

            <!-- رابط الانتقال لصفحة تسجيل الدخول -->
            <p class="text-fluid-xs text-sub text-center mt-6">
                Already have an account?
                <RouterLink to="/login" class="text-title font-semibold hover:underline">
                    Login
                </RouterLink>
            </p>
        </div>
    </main>
</template>
