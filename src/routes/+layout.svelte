<script lang="ts">
	import './layout.css';
	import icon from '$lib/assets/logos/rk-icon.png';
	import og from '$lib/assets/logos/og.png';

	let { children } = $props();

	import { injectSpeedInsights } from '@vercel/speed-insights/sveltekit';
	import { injectAnalytics } from '@vercel/analytics/sveltekit';

	injectSpeedInsights();
	injectAnalytics();
</script>

<svelte:head>
	<link rel="icon" href={icon} />

	<title>BOB MAXNER - Senior Software Engineer Portfolio</title>
	<meta name="title" content="BOB MAXNER - Senior Software Engineer Portfolio" />
	<meta
		name="description"
		content="Senior Software Engineer passionate about building modern web applications with TypeScript, Svelte, React, Node.js, Python and AI. Check out my projects and get in touch!"
	/>
	<meta
		name="keywords"
		content="BOB MAXNER, Senior Software Engineer, Web Developer, TypeScript, Svelte, React, Node.js, Python, AI, Portfolio, Romania"
	/>
	<meta name="author" content="BOB MAXNER" />
	<meta name="robots" content="index, follow" />
	<meta name="language" content="English" />

	<meta property="og:type" content="website" />
	<meta property="og:url" content="https://bobmaxner.vercel.app/" />
	<meta property="og:title" content="BOB MAXNER - Senior Software Engineer Portfolio" />
	<meta
		property="og:description"
		content="Senior Software Engineer passionate about building modern web applications with TypeScript, Svelte, React, Node.js, Python and AI. Check out my projects!"
	/>
	<meta property="og:image" content={og} />
	<meta property="og:image:alt" content="BOB MAXNER - Senior Software Engineer" />
	<meta property="og:site_name" content="BOB MAXNER Portfolio" />
	<meta property="og:locale" content="en_US" />

	<meta property="twitter:card" content="summary_large_image" />
	<meta property="twitter:url" content="https://bobmaxner.vercel.app/" />
	<meta property="twitter:title" content="BOB MAXNER - Senior Software Engineer Portfolio" />
	<meta
		property="twitter:description"
		content="Senior Software Engineer passionate about building modern web applications with TypeScript, Svelte, React, Node.js, Python and AI."
	/>
	<meta property="twitter:image" content={og} />

	<meta name="theme-color" content="#007BFF" />
	<link rel="canonical" href="https://bobmaxner.vercel.app/" />
</svelte:head>

{@render children()}
