<script lang="ts">
	import { ShoppingCart, Menu, X } from 'lucide-svelte';

	let isMenuOpen = $state(false);
	let isScrolled = $state(false);
	let cartCount = $state(0); // Will be connected to cart store later

	function toggleMenu() {
		isMenuOpen = !isMenuOpen;
	}

	// Handle scroll to toggle navbar background
	function handleScroll() {
		isScrolled = window.scrollY > 50;
	}
</script>

<svelte:window onscroll={handleScroll} />

<nav
	class="fixed top-0 left-0 right-0 z-50 transition-all duration-300 py-2 {isScrolled
		? 'bg-white/80 backdrop-blur-sm'
		: 'bg-transparent'}"
>
	<div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
		<div class="flex h-16 items-center justify-between">
			<!-- Brand Logo -->
			<a href="/" class="group flex items-center gap-1">
				<span
					class="text-2xl font-bold transition-colors duration-300 {isScrolled
						? 'text-pink-400'
						: 'text-white'}"
				>
					Catpucino
				</span>
			</a>

			<!-- Desktop Menu -->
			<div class="hidden items-center gap-10 md:flex">
				<a
					href="/"
					class="font-medium text-lg transition-colors duration-200 {isScrolled
						? 'text-pink-400 hover:text-pink-600'
						: 'text-white hover:text-pink-500'}"
				>
					home
				</a>
				<a
					href="/products"
					class="font-medium text-lg transition-colors duration-200 {isScrolled
						? 'text-pink-400 hover:text-pink-600'
						: 'text-white hover:text-pink-500'}"
				>
					products
				</a>
				<a
					href="/about"
					class="font-medium text-lg transition-colors duration-200 {isScrolled
						? 'text-pink-400 hover:text-pink-600'
						: 'text-white hover:text-pink-500'}"
				>
					about
				</a>
				<a
					href="/contact"
					class="font-medium text-lg transition-colors duration-200 {isScrolled
						? 'text-pink-400 hover:text-pink-600'
						: 'text-white hover:text-pink-500'}"
				>
					contact
				</a>
			</div>

			<!-- Search & Cart -->
			<div class="flex items-center gap-4">
			<!-- Search Bar -->
				<div
					class="hidden md:flex items-center gap-2 px-4 py-2 rounded-full transition-all duration-300 {isScrolled
						? 'bg-pink-100 text-pink-500'
						: 'bg-white/90 text-pink-400'}"
				>
					<svg
						xmlns="http://www.w3.org/2000/svg"
						class="h-4 w-4"
						fill="none"
						viewBox="0 0 24 24"
						stroke="currentColor"
					>
						<path
							stroke-linecap="round"
							stroke-linejoin="round"
							stroke-width="2"
							d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"
						/>
					</svg>
					<span class="text-sm">Search</span>
				</div>

				<!-- Cart Button -->
				<a
					href="/cart"
					class="relative rounded-full p-2 transition-all duration-200 {isScrolled
						? 'text-gray-600 hover:bg-amber-50 hover:text-amber-600'
						: 'text-white hover:text-amber-300'}"
				>
					<ShoppingCart class="h-6 w-6" />
					{#if cartCount > 0}
						<span
							class="absolute -top-1 -right-1 flex h-5 w-5 items-center justify-center rounded-full bg-amber-500 text-xs font-bold text-white shadow-md"
						>
							{cartCount}
						</span>
					{/if}
				</a>

				<!-- Mobile Menu Toggle -->
				<button
					onclick={toggleMenu}
					class="rounded-xl p-2 transition-all duration-200 md:hidden {isScrolled
						? 'text-gray-600 hover:bg-amber-50 hover:text-amber-600'
						: 'text-white hover:text-amber-300'}"
				>
					{#if isMenuOpen}
						<X class="h-6 w-6" />
					{:else}
						<Menu class="h-6 w-6" />
					{/if}
				</button>
			</div>
		</div>

		<!-- Mobile Menu -->
		{#if isMenuOpen}
			<div
				class="py-4 md:hidden {isScrolled ? 'border-t border-amber-100' : 'bg-white/95 rounded-xl mt-2 shadow-lg'}"
			>
				<div class="flex flex-col gap-2">
					<a
						href="/"
						class="rounded-xl px-4 py-3 font-medium text-pink-400 transition-all duration-200 hover:bg-amber-50 hover:text-pink-600"
					>
						home
					</a>
					<a
						href="/products"
						class="rounded-xl px-4 py-3 font-medium text-pink-400 transition-all duration-200 hover:bg-amber-50 hover:text-pink-600"
					>
						products
					</a>
					<a
						href="/about"
						class="rounded-xl px-4 py-3 font-medium text-pink-400 transition-all duration-200 hover:bg-amber-50 hover:text-pink-600"
					>
						about
					</a>
					<a
						href="/contact"
						class="rounded-xl px-4 py-3 font-medium text-pink-400 transition-all duration-200 hover:bg-amber-50 hover:text-pink-600"
					>
						contact
					</a>
				</div>
			</div>
		{/if}
	</div>
</nav>
