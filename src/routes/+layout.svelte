<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>Gunner Heat PC - Panduan & Strategi</title>
</svelte:head>

<div class="app">
	<header>
		<nav>
			<div class="nav-brand">
				<h1>Gunner Heat PC</h1>
			</div>
			<ul class="nav-links">
				<li><a href="/">Home</a></li>
				<li><a href="/gameplay">Gameplay</a></li>
				<li><a href="/vehicles">Kendaraan</a></li>
				<li><a href="/strategies">Strategi</a></li>
			</ul>
		</nav>
	</header>

	<main>
		{@render children()}
	</main>

	<footer>
		<p>&copy; 2025 Gunner Heat PC Guide - Panduan Tidak Resmi</p>
	</footer>
</div>

<style>
	:global(body) {
		margin: 0;
		padding: 0;
		font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
		background: #0a0e27;
		color: #e0e0e0;
	}

	.app {
		min-height: 100vh;
		display: flex;
		flex-direction: column;
	}

	header {
		background: linear-gradient(135deg, #1a1f3a 0%, #2d3561 100%);
		border-bottom: 3px solid #ff6b35;
		box-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
	}

	nav {
		max-width: 1200px;
		margin: 0 auto;
		padding: 1rem 2rem;
		display: flex;
		justify-content: space-between;
		align-items: center;
		flex-wrap: wrap;
	}

	.nav-brand h1 {
		margin: 0;
		font-size: 1.8rem;
		color: #ff6b35;
		text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
	}

	.nav-links {
		display: flex;
		list-style: none;
		gap: 2rem;
		margin: 0;
		padding: 0;
	}

	.nav-links a {
		color: #e0e0e0;
		text-decoration: none;
		font-weight: 500;
		transition: color 0.3s ease;
		padding: 0.5rem 1rem;
		border-radius: 4px;
	}

	.nav-links a:hover {
		color: #ff6b35;
		background: rgba(255, 107, 53, 0.1);
	}

	main {
		flex: 1;
		max-width: 1200px;
		width: 100%;
		margin: 0 auto;
		padding: 2rem;
	}

	footer {
		background: #1a1f3a;
		text-align: center;
		padding: 1.5rem;
		border-top: 1px solid #2d3561;
		color: #888;
	}

	@media (max-width: 768px) {
		nav {
			flex-direction: column;
			gap: 1rem;
		}

		.nav-links {
			gap: 1rem;
			flex-wrap: wrap;
			justify-content: center;
		}

		main {
			padding: 1rem;
		}
	}
</style>
