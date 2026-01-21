<script lang="ts">
	import Hero from '$lib/components/Hero.svelte';
	import Features from '$lib/components/Features.svelte';
	import ProductList from '$lib/components/ProductList.svelte';
</script>

<svelte:head>
	<title>Catpuccino - Coffee that makes you purr</title>
	<meta
		name="description"
		content="Experience the purrfect blend of premium coffee and cozy vibes. Order ahead and pick up your favorite drinks at our nearest branch."
	/>
</svelte:head>

<main>
	<Hero />
	<Features />
	<ProductList />
</main>
