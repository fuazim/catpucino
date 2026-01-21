<script lang="ts">
	import { Coffee, MapPin, Heart } from 'lucide-svelte';

	const features = [
		{
			icon: Coffee,
			title: 'Fresh Brewed',
			description:
				'Every cup is freshly brewed with premium beans, roasted to perfection for that purrfect taste.',
			gradient: 'from-amber-400 to-amber-600'
		},
		{
			icon: MapPin,
			title: 'Easy Pickup',
			description:
				'Order ahead and skip the line. Your drink will be ready and waiting when you arrive.',
			gradient: 'from-orange-400 to-orange-600'
		},
		{
			icon: Heart,
			title: 'Cute Experience',
			description:
				'Enjoy our cozy atmosphere with our adorable cat mascot. Every visit is a delightful experience.',
			gradient: 'from-rose-400 to-rose-600'
		}
	];
</script>

<section class="py-20 lg:py-28 bg-white">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<!-- Section Header -->
		<div class="text-center mb-16">
			<h2 class="text-3xl sm:text-4xl font-bold text-gray-900 mb-4">
				Why Choose
				<span
					class="bg-linear-to-r from-amber-500 to-orange-500 bg-clip-text text-transparent"
				>
					Catpuccino?
				</span>
			</h2>
			<p class="text-lg text-gray-600 max-w-2xl mx-auto">
				We're not just another coffee shop. We're your cozy corner for the best coffee
				experience.
			</p>
		</div>

		<!-- Features Grid -->
		<div class="grid md:grid-cols-3 gap-8">
			{#each features as feature}
				<div
					class="group relative bg-linear-to-br from-gray-50 to-white p-8 rounded-3xl border border-gray-100 shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-300"
				>
					<!-- Icon -->
					<div
						class="w-14 h-14 bg-linear-to-br {feature.gradient} rounded-2xl flex items-center justify-center mb-6 shadow-lg group-hover:scale-110 transition-transform duration-300"
					>
						<feature.icon class="w-7 h-7 text-white" />
					</div>

					<!-- Content -->
					<h3 class="text-xl font-bold text-gray-900 mb-3">{feature.title}</h3>
					<p class="text-gray-600 leading-relaxed">{feature.description}</p>

					<!-- Decorative corner -->
					<div
						class="absolute top-0 right-0 w-20 h-20 bg-linear-to-br {feature.gradient} opacity-5 rounded-tr-3xl rounded-bl-[3rem]"
					></div>
				</div>
			{/each}
		</div>
	</div>
</section>
