<script lang="ts">
	import { ShoppingCart, Coffee } from 'lucide-svelte';

	// Placeholder products - will be replaced with real data from Supabase
	const products = [
		{ id: 1, name: 'Cappuccino', price: 35000, image: null },
		{ id: 2, name: 'Espresso', price: 25000, image: null },
		{ id: 3, name: 'Caramel Latte', price: 42000, image: null },
		{ id: 4, name: 'Matcha Latte', price: 40000, image: null },
		{ id: 5, name: 'Americano', price: 28000, image: null },
		{ id: 6, name: 'Mocha', price: 45000, image: null },
		{ id: 7, name: 'Cold Brew', price: 38000, image: null },
		{ id: 8, name: 'Vanilla Latte', price: 42000, image: null }
	];

	function formatPrice(price: number): string {
		return new Intl.NumberFormat('id-ID', {
			style: 'currency',
			currency: 'IDR',
			minimumFractionDigits: 0
		}).format(price);
	}

	function addToCart(productId: number) {
		// TODO: Connect to cart store
		console.log('Add to cart:', productId);
	}
</script>

<section class="py-20 lg:py-28 bg-linear-to-b from-amber-50/50 to-white">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<!-- Section Header -->
		<div class="text-center mb-16">
			<h2 class="text-3xl sm:text-4xl font-bold text-gray-900 mb-4">
				Our
				<span
					class="bg-linear-to-r from-amber-500 to-orange-500 bg-clip-text text-transparent"
				>
					Menu
				</span>
			</h2>
			<p class="text-lg text-gray-600 max-w-2xl mx-auto">
				Explore our selection of handcrafted beverages, made with love and the finest
				ingredients.
			</p>
		</div>

		<!-- Products Grid -->
		<div class="grid grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-6 lg:gap-8">
			{#each products as product}
				<div
					class="group bg-white rounded-2xl sm:rounded-3xl overflow-hidden shadow-sm hover:shadow-xl border border-gray-100 transition-all duration-300 hover:-translate-y-1"
				>
					<!-- Product Image Placeholder -->
					<div
						class="relative aspect-square bg-linear-to-br from-amber-100 to-orange-100 flex items-center justify-center overflow-hidden"
					>
						<div
							class="w-16 h-16 sm:w-20 sm:h-20 bg-linear-to-br from-amber-300 to-orange-400 rounded-2xl flex items-center justify-center group-hover:scale-110 transition-transform duration-300"
						>
							<Coffee class="w-8 h-8 sm:w-10 sm:h-10 text-white" />
						</div>

						<!-- Hover overlay -->
						<div
							class="absolute inset-0 bg-linear-to-t from-black/20 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300"
						></div>
					</div>

					<!-- Product Info -->
					<div class="p-4 sm:p-5">
						<h3
							class="font-semibold text-gray-900 mb-1 text-sm sm:text-base truncate"
						>
							{product.name}
						</h3>
						<p
							class="text-amber-600 font-bold text-sm sm:text-lg mb-3 sm:mb-4"
						>
							{formatPrice(product.price)}
						</p>

						<button
							onclick={() => addToCart(product.id)}
							class="w-full flex items-center justify-center gap-2 px-4 py-2 sm:py-2.5 bg-linear-to-r from-amber-500 to-orange-500 hover:from-amber-600 hover:to-orange-600 text-white text-sm font-semibold rounded-xl shadow-md hover:shadow-lg transition-all duration-300"
						>
							<ShoppingCart class="w-4 h-4" />
							<span class="hidden sm:inline">Add to Cart</span>
							<span class="sm:hidden">Add</span>
						</button>
					</div>
				</div>
			{/each}
		</div>

		<!-- View All Button -->
		<div class="text-center mt-12">
			<a
				href="/products"
				class="inline-flex items-center gap-2 px-8 py-4 bg-white hover:bg-gray-50 text-gray-700 font-semibold rounded-2xl shadow-md hover:shadow-lg border border-gray-200 transition-all duration-300"
			>
				View Full Menu
			</a>
		</div>
	</div>
</section>
