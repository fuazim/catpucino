<script lang="ts">
	import { Cat, Instagram, Twitter, Facebook, Mail } from 'lucide-svelte';

	const currentYear = new Date().getFullYear();

	const socialLinks = [
		{ icon: Instagram, href: '#', label: 'Instagram' },
		{ icon: Twitter, href: '#', label: 'Twitter' },
		{ icon: Facebook, href: '#', label: 'Facebook' },
		{ icon: Mail, href: '#', label: 'Email' }
	];

	const footerLinks = [
		{
			title: 'Menu',
			links: [
				{ label: 'All Products', href: '/products' },
				{ label: 'Hot Drinks', href: '/products?category=hot' },
				{ label: 'Cold Drinks', href: '/products?category=cold' }
			]
		},
		{
			title: 'Company',
			links: [
				{ label: 'About Us', href: '#' },
				{ label: 'Locations', href: '/locations' },
				{ label: 'Careers', href: '#' }
			]
		},
		{
			title: 'Support',
			links: [
				{ label: 'Contact', href: '#' },
				{ label: 'FAQ', href: '#' },
				{ label: 'Terms', href: '#' }
			]
		}
	];
</script>

<footer class="bg-gray-900 text-white">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<!-- Main Footer Content -->
		<div class="py-12 lg:py-16 grid grid-cols-2 md:grid-cols-4 gap-8 lg:gap-12">
			<!-- Brand Column -->
			<div class="col-span-2 md:col-span-1">
				<a href="/" class="flex items-center gap-2 mb-4">
					<div
						class="w-10 h-10 bg-linear-to-br from-amber-400 to-orange-500 rounded-xl flex items-center justify-center"
					>
						<Cat class="w-6 h-6 text-white" />
					</div>
					<span class="text-xl font-bold">CATPUCCINO</span>
				</a>
				<p class="text-gray-400 text-sm leading-relaxed mb-6">
					Your cozy corner for the purrfect coffee experience. Fresh brews, easy pickup,
					and a whole lot of love.
				</p>

				<!-- Social Links -->
				<div class="flex gap-3">
					{#each socialLinks as social}
						<a
							href={social.href}
							aria-label={social.label}
							class="w-10 h-10 bg-gray-800 hover:bg-linear-to-br hover:from-amber-500 hover:to-orange-500 rounded-xl flex items-center justify-center transition-all duration-300"
						>
							<social.icon class="w-5 h-5" />
						</a>
					{/each}
				</div>
			</div>

			<!-- Link Columns -->
			{#each footerLinks as section}
				<div>
					<h4 class="font-semibold text-white mb-4">{section.title}</h4>
					<ul class="space-y-3">
						{#each section.links as link}
							<li>
								<a
									href={link.href}
									class="text-gray-400 hover:text-amber-400 text-sm transition-colors duration-200"
								>
									{link.label}
								</a>
							</li>
						{/each}
					</ul>
				</div>
			{/each}
		</div>

		<!-- Bottom Bar -->
		<div class="py-6 border-t border-gray-800 flex flex-col sm:flex-row justify-between items-center gap-4">
			<p class="text-gray-500 text-sm">
				© {currentYear} Catpuccino. All rights reserved.
			</p>
			<p class="text-gray-500 text-sm">
				Made with ☕ and 🐱
			</p>
		</div>
	</div>
</footer>
