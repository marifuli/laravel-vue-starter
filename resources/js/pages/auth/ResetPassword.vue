<template>
	<div class="min-h-screen flex flex-col justify-center items-center pt-6 sm:pt-0 p-4">
		<logo></logo>

		<div class="w-full sm:max-w-md mt-6 px-6 py-4 bg-white shadow-md overflow-hidden rounded-lg">
			<!-- Info Message -->
			<div class="mb-4 p-3 bg-blue-100 border border-blue-400 text-blue-700 rounded text-sm">
				Enter your email address and create a new password to reset your account.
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
					<input v-model="data.email" :class="[
						'p-2 rounded-md shadow-sm border block mt-1 w-full transition-colors',
						fieldErrors.email
							? 'border-red-300 bg-red-50 text-red-900 focus:border-red-500 focus:ring-red-500'
							: 'border-gray-300 bg-white text-gray-900 focus:border-indigo-500 focus:ring-indigo-500'
					]" id="email" type="email" name="email" required autofocus :disabled="isLoading" autocomplete="email"
						placeholder="Enter your email address">
					<div v-if="fieldErrors.email" class="mt-1">
						<p v-for="(error, index) in fieldErrors.email" :key="'email-' + index"
							class="text-sm text-red-600">
							{{ error }}
						</p>
					</div>
				</div>

				<div class="mt-4">
					<label class="block font-medium text-sm text-gray-700" for="password">
						New Password
					</label>
					<input v-model="data.password" :class="[
						'p-2 rounded-md shadow-sm border block mt-1 w-full transition-colors',
						fieldErrors.password
							? 'border-red-300 bg-red-50 text-red-900 focus:border-red-500 focus:ring-red-500'
							: 'border-gray-300 bg-white text-gray-900 focus:border-indigo-500 focus:ring-indigo-500'
					]" id="password" type="password" name="password" required :disabled="isLoading" autocomplete="new-password"
						minlength="8" placeholder="Enter your new password">
					<div v-if="fieldErrors.password" class="mt-1">
						<p v-for="(error, index) in fieldErrors.password" :key="'password-' + index"
							class="text-sm text-red-600">
							{{ error }}
						</p>
					</div>
					<!-- Password strength indicator -->
					<div v-if="data.password && !fieldErrors.password" class="mt-1">
						<div class="text-xs text-gray-600">
							Password strength:
							<span :class="passwordStrengthClass">{{ passwordStrengthText }}</span>
						</div>
						<div class="w-full bg-gray-200 rounded-full h-1 mt-1">
							<div :class="passwordStrengthClass" class="h-1 rounded-full transition-all duration-300"
								:style="{ width: passwordStrengthPercentage + '%' }"></div>
						</div>
					</div>
				</div>

				<div class="mt-4">
					<label class="block font-medium text-sm text-gray-700" for="password_confirmation">
						Confirm New Password
					</label>
					<input v-model="data.password_confirmation" :class="[
						'p-2 rounded-md shadow-sm border block mt-1 w-full transition-colors',
						fieldErrors.password_confirmation || (data.password_confirmation && !passwordsMatch)
							? 'border-red-300 bg-red-50 text-red-900 focus:border-red-500 focus:ring-red-500'
							: data.password_confirmation && passwordsMatch
								? 'border-green-300 bg-green-50 text-green-900 focus:border-green-500 focus:ring-green-500'
								: 'border-gray-300 bg-white text-gray-900 focus:border-indigo-500 focus:ring-indigo-500'
					]" id="password_confirmation" type="password" name="password_confirmation" required :disabled="isLoading"
						autocomplete="new-password" placeholder="Confirm your new password">
					<div v-if="fieldErrors.password_confirmation" class="mt-1">
						<p v-for="(error, index) in fieldErrors.password_confirmation"
							:key="'password_confirmation-' + index" class="text-sm text-red-600">
							{{ error }}
						</p>
					</div>
					<div v-else-if="data.password_confirmation && !passwordsMatch" class="mt-1">
						<p class="text-sm text-red-600">Passwords do not match</p>
					</div>
					<div v-else-if="data.password_confirmation && passwordsMatch" class="mt-1">
						<p class="text-sm text-green-600">Passwords match</p>
					</div>
				</div>

				<!-- Token Error Display -->
				<div v-if="tokenError"
					class="mt-4 p-3 bg-yellow-100 border border-yellow-400 text-yellow-700 rounded text-sm">
					<p class="font-semibold">Invalid or Expired Reset Link</p>
					<p>This password reset link has expired or is invalid. Please request a new one.</p>
					<router-link :to="{ name: 'ForgotPassword' }" class="underline hover:text-yellow-800 font-medium">
						Request New Reset Link
					</router-link>
				</div>

				<div class="flex items-center justify-between mt-6">
					<router-link class="underline text-sm text-gray-600 hover:text-gray-900 transition-colors"
						:to="{ name: 'Login' }">
						Back to Login
					</router-link>

					<button type="submit" :disabled="isLoading || !isFormValid || tokenError" :class="[
						'inline-flex items-center px-4 py-2 border border-transparent rounded-md font-semibold text-xs text-white uppercase tracking-widest transition ease-in-out duration-150',
						isLoading || !isFormValid || tokenError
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
						{{ isLoading ? 'Resetting Password...' : 'Reset Password' }}
					</button>
				</div>
			</form>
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
import { useRouter } from 'vue-router'

export default {
	data () {
		return {
			isLoading: false,
			generalError: null,
			successMessage: null,
			fieldErrors: {},
			tokenError: false,
			data: {
				email: '',
				password: '',
				password_confirmation: '',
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
				this.data.password_confirmation &&
				this.data.email.includes('@') &&
				this.data.password.length >= 8 &&
				this.passwordsMatch
		},

		passwordsMatch () {
			return this.data.password === this.data.password_confirmation
		},

		passwordStrength () {
			const password = this.data.password
			if (!password) return 0

			let score = 0

			// Length
			if (password.length >= 8) score += 1
			if (password.length >= 12) score += 1

			// Character types
			if (/[a-z]/.test(password)) score += 1
			if (/[A-Z]/.test(password)) score += 1
			if (/[0-9]/.test(password)) score += 1
			if (/[^A-Za-z0-9]/.test(password)) score += 1

			return score
		},

		passwordStrengthText () {
			const strength = this.passwordStrength
			if (strength <= 2) return 'Weak'
			if (strength <= 4) return 'Medium'
			return 'Strong'
		},

		passwordStrengthClass () {
			const strength = this.passwordStrength
			if (strength <= 2) return 'bg-red-500 text-red-600'
			if (strength <= 4) return 'bg-yellow-500 text-yellow-600'
			return 'bg-green-500 text-green-600'
		},

		passwordStrengthPercentage () {
			return (this.passwordStrength / 6) * 100
		}
	},
	methods: {
		clearErrors () {
			this.generalError = null
			this.fieldErrors = {}
			this.successMessage = null
			this.tokenError = false
		},

		handleError (error) {
			this.isLoading = false

			if (error.response) {
				const { status, data } = error.response

				switch (status) {
					case 422:
						// Validation errors or invalid token
						if (data.errors) {
							this.fieldErrors = data.errors
							// Check if token is invalid
							if (data.errors.token || data.errors.email) {
								this.tokenError = true
							}
						} else if (data.message) {
							if (data.message.includes('token') || data.message.includes('expired')) {
								this.tokenError = true
								this.generalError = 'This password reset link has expired or is invalid.'
							} else {
								this.generalError = data.message
							}
						}
						break

					case 429:
						// Rate limiting
						this.generalError = 'Too many password reset attempts. Please try again later.'
						break

					case 404:
						// Invalid token or user not found
						this.tokenError = true
						this.generalError = 'Invalid or expired reset link. Please request a new one.'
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

		async resetPassword () {
			if (!this.isFormValid || this.isLoading || this.tokenError) return

			this.clearErrors()
			this.isLoading = true

			try {
				// Get CSRF token
				await axios.get('/sanctum/csrf-cookie')

				// Prepare reset data with token from route
				const resetData = {
					...this.data,
					token: this.$route.params.token
				}

				// Attempt password reset
				await axios.post('/reset-password', resetData)

				this.isLoading = false
				this.successMessage = 'Password reset successfully! Redirecting to login...'

				// Redirect to login after success
				setTimeout(() => {
					this.$router.push({ name: 'Login' })
				}, 2000)

			} catch (error) {
				this.handleError(error)
			}
		}
	},

	// Check for token on component mount
	mounted () {
		if (!this.$route.params.token) {
			this.tokenError = true
			this.generalError = 'Invalid reset link. No token provided.'
		}
	},

	// Clear errors when component unmounts
	beforeUnmount () {
		this.clearErrors()
	}
}
</script>
