<template>
    <div class="min-h-screen flex flex-col justify-center items-center pt-6 sm:pt-0 p-4">
        <logo></logo>

        <div class="w-full sm:max-w-md mt-6 px-6 py-4 bg-white shadow-md overflow-hidden rounded-lg">
            <!-- Success Message -->
            <div v-if="successMessage" class="mb-4 p-3 bg-green-100 border border-green-400 text-green-700 rounded">
                {{ successMessage }}
            </div>

            <!-- General Error Message -->
            <div v-if="generalError" class="mb-4 p-3 bg-red-100 border border-red-400 text-red-700 rounded">
                {{ generalError }}
            </div>

            <form @submit.prevent="login">
                <div>
                    <label class="block font-medium text-sm text-gray-700" for="email">
                        Email
                    </label>
                    <input v-model="data.email" :class="[
                        'p-2 rounded-md shadow-sm border block mt-1 w-full transition-colors',
                        fieldErrors.email
                            ? 'border-red-300 bg-red-50 text-red-900 focus:border-red-500 focus:ring-red-500'
                            : 'border-gray-300 bg-white text-gray-900 focus:border-indigo-500 focus:ring-indigo-500'
                    ]" id="email" type="email" name="email" required autofocus :disabled="isLoading" autocomplete="email">
                    <div v-if="fieldErrors.email" class="mt-1">
                        <p v-for="(error, index) in fieldErrors.email" :key="'email-' + index"
                            class="text-sm text-red-600">
                            {{ error }}
                        </p>
                    </div>
                </div>

                <div class="mt-4">
                    <label class="block font-medium text-sm text-gray-700" for="password">
                        Password
                    </label>
                    <input v-model="data.password" :class="[
                        'p-2 rounded-md shadow-sm border block mt-1 w-full transition-colors',
                        fieldErrors.password
                            ? 'border-red-300 bg-red-50 text-red-900 focus:border-red-500 focus:ring-red-500'
                            : 'border-gray-300 bg-white text-gray-900 focus:border-indigo-500 focus:ring-indigo-500'
                    ]" id="password" type="password" name="password" required :disabled="isLoading"
                        autocomplete="current-password">
                    <div v-if="fieldErrors.password" class="mt-1">
                        <p v-for="(error, index) in fieldErrors.password" :key="'password-' + index"
                            class="text-sm text-red-600">
                            {{ error }}
                        </p>
                    </div>
                </div>

                <div class="block mt-4">
                    <label for="remember" class="inline-flex items-center">
                        <input v-model="data.remember" id="remember" type="checkbox"
                            class="rounded border-gray-300 text-indigo-600 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50"
                            name="remember" :disabled="isLoading">
                        <span class="ml-2 text-sm text-gray-600">Remember me</span>
                    </label>
                </div>

                <div class="flex items-center justify-end mt-4">
                    <router-link class="underline text-sm text-gray-600 hover:text-gray-900 transition-colors"
                        :to="{ name: 'ForgotPassword' }">
                        Forgot your password?
                    </router-link>

                    <button type="submit" :disabled="isLoading || !isFormValid" :class="[
                        'inline-flex items-center px-4 py-2 border border-transparent rounded-md font-semibold text-xs text-white uppercase tracking-widest transition ease-in-out duration-150 ml-3',
                        isLoading || !isFormValid
                            ? 'bg-gray-400 cursor-not-allowed'
                            : 'bg-gray-900 hover:bg-gray-700 active:bg-gray-900 focus:outline-none focus:border-gray-900 focus:ring ring-gray-300'
                    ]">
                        <svg v-if="isLoading" class="animate-spin -ml-1 mr-2 h-4 w-4 text-white"
                            xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                            <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4">
                            </circle>
                            <path class="opacity-75" fill="currentColor"
                                d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z">
                            </path>
                        </svg>
                        {{ isLoading ? 'Signing in...' : 'Log in' }}
                    </button>
                </div>
            </form>
        </div>

        <div class="text-center text-sm mt-4">
            Don't have an account yet?
            <router-link class="underline text-gray-600 hover:text-gray-900 transition-colors"
                :to="{ name: 'Register' }">
                Sign up now
            </router-link>
        </div>
    </div>
</template>

<script>
import Logo from '@/components/Logo.vue'
import { useAuthStore } from '@/stores/auth.js'
import { mapActions } from 'pinia'

export default {
    data () {
        return {
            isLoading: false,
            generalError: null,
            successMessage: null,
            fieldErrors: {},
            data: {
                email: '',
                password: '',
                remember: false,
            },
        }
    },
    components: {
        Logo,
    },
    computed: {
        isFormValid () {
            return this.data.email &&
                this.data.password &&
                this.data.email.includes('@') &&
                this.data.password.length >= 1
        }
    },
    methods: {
        ...mapActions(useAuthStore, ['attempt_user']),

        clearErrors () {
            this.generalError = null
            this.fieldErrors = {}
            this.successMessage = null
        },

        handleError (error) {
            this.isLoading = false

            if (error.response) {
                const { status, data } = error.response

                switch (status) {
                    case 422:
                        // Validation errors
                        if (data.errors) {
                            this.fieldErrors = data.errors
                        } else if (data.message) {
                            this.generalError = data.message
                        }
                        break

                    case 429:
                        // Rate limiting
                        this.generalError = 'Too many login attempts. Please try again later.'
                        break

                    case 401:
                        // Authentication failed
                        this.generalError = 'Invalid email or password. Please try again.'
                        break

                    case 403:
                        // Account issues
                        if (data.message) {
                            this.generalError = data.message
                        } else {
                            this.generalError = 'Your account has been disabled. Please contact support.'
                        }
                        break

                    case 500:
                        this.generalError = 'Server error occurred. Please try again later.'
                        break

                    default:
                        this.generalError = data.message || 'An unexpected error occurred. Please try again.'
                }
            } else if (error.request) {
                // Network error
                this.generalError = 'Network error. Please check your internet connection and try again.'
            } else {
                // Other error
                this.generalError = 'An unexpected error occurred. Please try again.'
            }
        },

        async login () {
            if (!this.isFormValid || this.isLoading) return

            this.clearErrors()
            this.isLoading = true

            try {
                // Get CSRF token
                await axios.get('/sanctum/csrf-cookie')

                // Attempt login
                const loginResponse = await axios.post('/login', this.data)

                // Check for 2FA
                if (loginResponse?.status === 200 && loginResponse.data?.two_factor) {
                    this.isLoading = false
                    this.$router.replace({ name: 'TwoFactorChallenge' })
                    return
                }

                // Get user data
                const userResponse = await this.attempt_user()

                if (userResponse?.status === 200) {
                    this.successMessage = 'Login successful! Redirecting...'

                    // Small delay to show success message
                    setTimeout(() => {
                        this.$router.replace({ name: 'Home' })
                    }, 1000)
                }

            } catch (error) {
                this.handleError(error)
            }
        },
    },

    // Clear errors when component unmounts
    beforeUnmount () {
        this.clearErrors()
    }
}
</script>
