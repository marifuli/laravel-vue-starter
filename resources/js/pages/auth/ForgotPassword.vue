<template>
    <div class="min-h-screen flex flex-col justify-center items-center pt-6 sm:pt-0 p-4">
        <logo></logo>

        <div class="w-full sm:max-w-md mt-6 px-6 py-4 bg-white shadow-md overflow-hidden rounded-lg">
            <!-- Info Message -->
            <div class="mb-4 p-3 bg-blue-100 border border-blue-400 text-blue-700 rounded text-sm">
                Enter your email address and we'll send you a link to reset your password.
            </div>

            <!-- Success Message -->
            <div v-if="successMessage" class="mb-4 p-3 bg-green-100 border border-green-400 text-green-700 rounded">
                {{ successMessage }}
            </div>

            <!-- General Error Message -->
            <div v-if="generalError" class="mb-4 p-3 bg-red-100 border border-red-400 text-red-700 rounded">
                {{ generalError }}
            </div>

            <form @submit.prevent="resetPassword">
                <div>
                    <label class="block font-medium text-sm text-gray-700" for="email">
                        Email Address
                    </label>
                    <input v-model="email" :class="[
                        'p-2 rounded-md shadow-sm border block mt-1 w-full transition-colors',
                        fieldErrors.email
                            ? 'border-red-300 bg-red-50 text-red-900 focus:border-red-500 focus:ring-red-500'
                            : 'border-gray-300 bg-white text-gray-900 focus:border-indigo-500 focus:ring-indigo-500'
                    ]" id="email" type="email" name="email" required autofocus :disabled="isLoading || emailSent"
                        autocomplete="email" placeholder="Enter your email address">
                    <div v-if="fieldErrors.email" class="mt-1">
                        <p v-for="(error, index) in fieldErrors.email" :key="'email-' + index"
                            class="text-sm text-red-600">
                            {{ error }}
                        </p>
                    </div>
                </div>

                <div class="flex items-center justify-between mt-6">
                    <router-link class="underline text-sm text-gray-600 hover:text-gray-900 transition-colors"
                        :to="{ name: 'Login' }">
                        Back to Login
                    </router-link>

                    <button v-if="!emailSent" type="submit" :disabled="isLoading || !isFormValid" :class="[
                        'inline-flex items-center px-4 py-2 border border-transparent rounded-md font-semibold text-xs text-white uppercase tracking-widest transition ease-in-out duration-150',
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
                        {{ isLoading ? 'Sending...' : 'Send Reset Link' }}
                    </button>

                    <button v-else type="button" @click="resetForm"
                        class="inline-flex items-center px-4 py-2 border border-gray-300 rounded-md font-semibold text-xs text-gray-700 uppercase tracking-widest hover:bg-gray-50 active:bg-gray-100 focus:outline-none focus:border-gray-300 focus:ring ring-gray-200 transition ease-in-out duration-150">
                        Send Another Email
                    </button>
                </div>
            </form>

            <!-- Resend Timer -->
            <div v-if="emailSent && resendTimer > 0" class="mt-4 text-center text-sm text-gray-600">
                You can request another email in {{ resendTimer }} seconds
            </div>
        </div>

        <div class="text-center text-sm mt-4">
            Don't have an account?
            <router-link class="underline text-gray-600 hover:text-gray-900 transition-colors"
                :to="{ name: 'Register' }">
                Sign up now
            </router-link>
        </div>
    </div>
</template>

<script>
import Logo from '@/components/Logo.vue'

export default {
    data () {
        return {
            email: '',
            isLoading: false,
            emailSent: false,
            generalError: null,
            successMessage: null,
            fieldErrors: {},
            resendTimer: 0,
            resendInterval: null,
        }
    },
    components: {
        Logo,
    },
    computed: {
        isFormValid () {
            return this.email &&
                this.email.includes('@') &&
                this.email.trim().length > 0
        }
    },
    methods: {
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
                        this.generalError = 'Too many password reset requests. Please try again later.'
                        break

                    case 404:
                        // User not found (but don't reveal this for security)
                        this.emailSent = true
                        this.successMessage = 'If an account with that email exists, we\'ve sent a password reset link.'
                        this.startResendTimer()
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

        startResendTimer () {
            this.resendTimer = 60 // 60 seconds
            this.resendInterval = setInterval(() => {
                this.resendTimer--
                if (this.resendTimer <= 0) {
                    clearInterval(this.resendInterval)
                    this.resendInterval = null
                }
            }, 1000)
        },

        resetForm () {
            this.emailSent = false
            this.clearErrors()
            if (this.resendInterval) {
                clearInterval(this.resendInterval)
                this.resendInterval = null
            }
            this.resendTimer = 0
        },

        async resetPassword () {
            if (!this.isFormValid || this.isLoading) return

            this.clearErrors()
            this.isLoading = true

            try {
                // Get CSRF token
                await axios.get('/sanctum/csrf-cookie')

                // Send password reset request
                const response = await axios.post('/forgot-password', { email: this.email })

                this.isLoading = false
                this.emailSent = true
                this.successMessage = 'Password reset link sent! Please check your email for instructions.'
                this.startResendTimer()

            } catch (error) {
                this.handleError(error)
            }
        }
    },

    // Clean up timer when component unmounts
    beforeUnmount () {
        if (this.resendInterval) {
            clearInterval(this.resendInterval)
        }
        this.clearErrors()
    }
}
</script>
