<script lang="ts">
	import { ArrowRight } from 'lucide-svelte';

	const pills = [
		{ text: 'Unreal', bg: 'bg-purple-400/90' },
		{ text: 'Super!', bg: 'bg-white/90' },
		{ text: 'ദ്ദി◝ ⩊ ◜.ᐟ', bg: 'bg-amber-400/90' },
		{ text: 'Fantastic', bg: 'bg-pink-100/90' },
		{ text: '⸜(｡˃ ᵕ ˂ )⸝♡', bg: 'bg-blue-300/90' },
		{ text: 'Perfect!', bg: 'bg-yellow-100/90' },
		{ text: 'Yummy!', bg: 'bg-green-300/90' },
		{ text: 'So Good!', bg: 'bg-white/90' },
		{ text: '(๑˃ᴗ˂)ﻭ', bg: 'bg-orange-300/90' },
		{ text: 'Lovely', bg: 'bg-cyan-200/90' },
		{ text: '♡(ᐢ.ˬ.ᐢ)', bg: 'bg-rose-200/90' },
		{ text: 'Dreamy', bg: 'bg-lime-200/90' }
	];
</script>

<section class="relative min-h-screen overflow-hidden">
	<!-- Background Image -->
	<div class="absolute inset-0">
		<img
			src="/images/hero.png"
			alt="Kawaii Cat Coffee"
			class="w-full h-full object-cover object-top scale-110 origin-top"
		/>
	</div>

	<!-- Content -->
	<div class="relative z-10 flex flex-col items-center justify-start min-h-screen px-4 sm:px-6 lg:px-8 pt-30">
		<!-- Tagline -->
		<p class="text-md sm:text-2xl font-medium text-white uppercase mb-6">
			It's time for
		</p>

		<!-- Main Headline -->
		<h1 class="text-2xl sm:text-6xl lg:text-8xl font-black text-white text-center leading-[1.2]">
			<span class="text-white bg-pink-400 rounded-full px-6 sm:px-10">
				Kawaii
			</span> Coffee <br/>Experience
		</h1>

		<!-- Mobile Marquee Pills -->
		<div class="sm:hidden absolute inset-x-0 top-[70%] overflow-hidden">
			<!-- Row 1 - Left to Right -->
			<div class="marquee-container mb-3">
				<div class="marquee-track">
					{#each [...pills, ...pills] as pill}
						<span class="inline-block px-3 py-1.5 {pill.bg} backdrop-blur-sm rounded-full text-sm font-bold text-gray-700 mx-1.5 whitespace-nowrap">
							{pill.text}
						</span>
					{/each}
				</div>
			</div>
			<!-- Row 2 - Right to Left -->
			<div class="marquee-container">
				<div class="marquee-track-reverse">
					{#each [...pills, ...pills].reverse() as pill}
						<span class="inline-block px-3 py-1.5 {pill.bg} backdrop-blur-sm rounded-full text-sm font-bold text-gray-700 mx-1.5 whitespace-nowrap">
							{pill.text}
						</span>
					{/each}
				</div>
			</div>
		</div>

		<!-- Desktop Floating Pills -->
		<div class="hidden sm:block absolute inset-0 pointer-events-none overflow-hidden">
			<!-- Left side pills -->
			<div class="absolute top-[30%] left-[5%] sm:left-[25%] animate-float">
				<span class="inline-block px-8 py-4 bg-purple-400/90 backdrop-blur-sm rounded-full text-3xl font-bold text-gray-700 rotate-[-40deg]">
					Unreal
				</span>
			</div>
			<div class="absolute top-[50%] left-[8%] sm:left-[18%] animate-float-delayed">
				<span class="inline-block px-8 py-4 bg-white/90 backdrop-blur-sm rounded-full text-3xl font-bold text-gray-700 rotate-[-30deg]">
					Super!
				</span>
			</div>
			<div class="absolute top-[55%] left-[3%] sm:left-[30%] animate-float">
				<span class="inline-block px-6 py-4 bg-amber-400/90 backdrop-blur-sm rounded-full text-3xl font-bold text-gray-600 rotate-[-60deg]">
					ദ്ദി◝ ⩊ ◜.ᐟ
				</span>
			</div>
			<div class="absolute top-[70%] left-[6%] sm:left-[25%] animate-float-delayed">
				<span class="inline-block px-6 py-4 bg-pink-100/90 backdrop-blur-sm rounded-full text-3xl font-bold text-gray-700 rotate-50">
					Fantastic
				</span>
			</div>
			<div class="absolute top-[80%] left-[10%] sm:left-[15%] animate-float">
				<span class="inline-block px-6 py-4 bg-blue-300/90 backdrop-blur-sm rounded-full text-3xl font-bold text-gray-600 rotate-20">
					⸜(｡˃ ᵕ ˂ )⸝♡
				</span>
			</div>
			<div class="absolute top-[85%] left-[5%] sm:left-[30%] animate-float-delayed">
				<span class="inline-block px-6 py-4 bg-yellow-100/90 backdrop-blur-sm rounded-full text-3xl font-bold text-gray-700 rotate-[-8deg]">
					Perfect!
				</span>
			</div>

			<!-- Right side pills -->
			<div class="absolute top-[35%] right-[8%] sm:right-[22%] animate-float-delayed">
				<span class="inline-block px-8 py-4 bg-green-300/90 backdrop-blur-sm rounded-full text-3xl font-bold text-gray-700 rotate-25">
					Yummy!
				</span>
			</div>
			<div class="absolute top-[48%] right-[4%] sm:right-[28%] animate-float">
				<span class="inline-block px-8 py-4 bg-white/90 backdrop-blur-sm rounded-full text-3xl font-bold text-gray-700 rotate-15">
					So Good!
				</span>
			</div>
			<div class="absolute top-[60%] right-[10%] sm:right-[20%] animate-float-delayed">
				<span class="inline-block px-6 py-4 bg-orange-300/90 backdrop-blur-sm rounded-full text-3xl font-bold text-gray-600 rotate-[-35deg]">
					(๑˃ᴗ˂)ﻭ
				</span>
			</div>
			<div class="absolute top-[72%] right-[3%] sm:right-[32%] animate-float">
				<span class="inline-block px-6 py-4 bg-cyan-200/90 backdrop-blur-sm rounded-full text-3xl font-bold text-gray-700 rotate-45">
					Lovely
				</span>
			</div>
			<div class="absolute top-[82%] right-[7%] sm:right-[18%] animate-float-delayed">
				<span class="inline-block px-6 py-4 bg-rose-200/90 backdrop-blur-sm rounded-full text-3xl font-bold text-gray-600 -rotate-12">
					♡(ᐢ.ˬ.ᐢ)
				</span>
			</div>
			<div class="absolute top-[90%] right-[12%] sm:right-[26%] animate-float">
				<span class="inline-block px-6 py-4 bg-lime-200/90 backdrop-blur-sm rounded-full text-3xl font-bold text-gray-700 rotate-18">
					Dreamy
				</span>
			</div>
		</div>
	</div>
</section>

<style>
	/* Float animations for desktop */
	@keyframes float {
		0%, 100% {
			transform: translateY(0px) rotate(var(--rotation, 0deg));
		}
		50% {
			transform: translateY(-10px) rotate(var(--rotation, 0deg));
		}
	}

	@keyframes float-delayed {
		0%, 100% {
			transform: translateY(0px) rotate(var(--rotation, 0deg));
		}
		50% {
			transform: translateY(-15px) rotate(var(--rotation, 0deg));
		}
	}

	:global(.animate-float) {
		animation: float 3s ease-in-out infinite;
	}

	:global(.animate-float-delayed) {
		animation: float-delayed 4s ease-in-out infinite;
		animation-delay: 0.5s;
	}

	/* Marquee animations for mobile */
	.marquee-container {
		width: 100%;
		overflow: hidden;
	}

	.marquee-track {
		display: flex;
		width: max-content;
		animation: marquee 50s linear infinite;
	}

	.marquee-track-reverse {
		display: flex;
		width: max-content;
		animation: marquee-reverse 48s linear infinite;
	}

	.marquee-track-slow {
		display: flex;
		width: max-content;
		animation: marquee 25s linear infinite;
	}

	@keyframes marquee {
		0% {
			transform: translateX(0);
		}
		100% {
			transform: translateX(-50%);
		}
	}

	@keyframes marquee-reverse {
		0% {
			transform: translateX(-50%);
		}
		100% {
			transform: translateX(0);
		}
	}
</style>
