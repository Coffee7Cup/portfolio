<script>
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	import { onMount, setContext } from 'svelte';
	import { portfolioData } from '$lib/portfolioData.js';
	import { base, resolve } from '$app/paths';
	import { gsap } from 'gsap';

	import Loading from '$lib/pages/Loading.svelte';

	let { children } = $props();
	let activeSection = $state('home');

	// Shared store for preloaded Image objects, keyed by source path
	const preloadedImages = {};
	setContext('portfolio', portfolioData);
	setContext('preloadedImages', preloadedImages);

	const navItems = [
		{ id: 'home', label: 'Home' },
		{ id: 'about', label: 'About' },
		{ id: 'skills', label: 'Skills' },
		{ id: 'projects', label: 'Projects' },
		{ id: 'experience', label: 'Experience' },
		{ id: 'contact', label: 'Contact' }
	];

	let isLoaded = $state(false);
	let showLoader = $state(true);
	let loadProgress = $state(0);
	let loadStatus = $state('Initializing...');

	async function preloadGLB(url) {
		const response = await fetch(url);
		if (!response.ok) throw new Error(`Failed to fetch ${url}`);

		const reader = response.body.getReader();
		const contentLength = +response.headers.get('Content-Length') || 4039008; // Fallback size ~4MB

		let receivedLength = 0;
		let chunks = [];

		while (true) {
			const { done, value } = await reader.read();
			if (done) break;
			chunks.push(value);
			receivedLength += value.length;

			const glbProgress = Math.min(Math.round((receivedLength / contentLength) * 90), 90);
			loadProgress = glbProgress;
			loadStatus = `Downloading 3D assets... ${Math.round((receivedLength / contentLength) * 100)}%`;
		}
	}

	let isDark = $state(false);

	async function startLoading() {
		try {
			// 1. Load GLB
			await preloadGLB(`${base}/prop.glb`);

			// 2. Kick off image preload in the background (non-blocking)
			preloadProCert();

			// 3. Wait for fonts
			loadStatus = 'Loading fonts & styles...';
			loadProgress = 95;
			if (typeof document !== 'undefined' && document.fonts) {
				await document.fonts.ready;
			}

			// 4. Complete
			loadProgress = 100;
			loadStatus = 'Ready!';

			// Small delay for smooth transition
			setTimeout(() => {
				isLoaded = true;

				setTimeout(() => {
					gsap.to('.loader-overlay', {
						opacity: 0,
						duration: 0.8,
						ease: 'power2.out',
						onComplete: () => {
							showLoader = false;
						}
					});
				}, 100);
			}, 400);
		} catch (err) {
			console.error(err);
			// Fallback to load website anyway
			isLoaded = true;
			showLoader = false;
		}
	}

	function loadImage(src) {
		return new Promise((resolvePromise, reject) => {
			const img = new Image();
			img.onload = () => resolvePromise(img);
			img.onerror = reject;
			img.src = resolve(src);
		});
	}
	async function preloadProCert() {
		// Extract all image sources into a single array
		const projImgs = portfolioData.projects.map((item) => item.img);
		// experience entries are plain strings, not objects
		const certImgs = portfolioData.experience;
		const allImages = [...projImgs, ...certImgs];

		// Preload all images simultaneously in parallel and store in shared map
		try {
			const results = await Promise.allSettled(allImages.map((src) => loadImage(src)));
			results.forEach((result, i) => {
				if (result.status === 'fulfilled') {
					preloadedImages[allImages[i]] = result.value;
				}
			});
		} catch (err) {
			console.error('Failed to preload images:', err);
		}
	}

	onMount(() => {
		// Toggle dark class on load if preferred
		if (window.matchMedia('(prefers-color-scheme: dark)').matches) {
			document.documentElement.classList.add('dark');
			isDark = true;
		}

		startLoading();

		// Dampen scroll sensitivity — more physical scroll = less page movement
		const SCROLL_MULTIPLIER = 0.3;
		const handleWheel = (e) => {
			// Don't interfere with horizontal scroll or pinch-zoom
			if (e.ctrlKey || Math.abs(e.deltaX) > Math.abs(e.deltaY)) return;
			e.preventDefault();
			window.scrollBy({
				top: e.deltaY * SCROLL_MULTIPLIER,
				left: 0,
				behavior: 'instant'
			});
		};
		window.addEventListener('wheel', handleWheel, { passive: false });

		return () => {
			window.removeEventListener('wheel', handleWheel);
		};
	});
	let expanded = $state(false);
	function handleExpand() {
		// Only trigger if window exists and screen width is desktop-sized (>= 768px)
		if (typeof window !== 'undefined' && window.innerWidth >= 768) {
			expanded = true;
		}
	}

	function currentIndex() {
		return navItems.findIndex((i) => i.id === activeSection);
	}

	function scrollToId(id) {
		document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' });
		activeSection = id;
		expanded = false;
	}

	function goPrev() {
		const idx = currentIndex();
		scrollToId(navItems[(idx - 1 + navItems.length) % navItems.length].id);
	}

	function goNext() {
		const idx = currentIndex();
		scrollToId(navItems[(idx + 1) % navItems.length].id);
	}

	function toggleTheme() {
		document.documentElement.classList.toggle('dark');
		isDark = document.documentElement.classList.contains('dark');
	}
	$effect(() => {
		if (!isLoaded) return;

		const observerOptions = {
			root: null,
			rootMargin: '-50% 0px -50% 0px',
			threshold: 0
		};

		const observer = new IntersectionObserver((entries) => {
			entries.forEach((entry) => {
				if (entry.isIntersecting) {
					activeSection = entry.target.id;
				}
			});
		}, observerOptions);

		navItems.forEach((item) => {
			const el = document.getElementById(item.id);
			if (el) observer.observe(el);
		});

		// Images are now preloaded during initial loading screen

		return () => {
			observer.disconnect();
		};
	});
</script>

<svelte:head>
	<!-- Primary Meta Tags -->
	<title>Yashwanth | Portfolio</title>
	<meta name="title" content="Yashwanth | Systems & Fullstack Engineer — Portfolio" />
	<meta
		name="description"
		content="Portfolio of Yashwanth — a systems and fullstack engineer building high-performance infrastructure with Rust, Go, Svelte, and Kotlin. Explore projects, skills, and experience."
	/>
	<meta
		name="keywords"
		content="Yashwanth, portfolio, systems engineer, fullstack developer, Rust developer, Go developer, Svelte, Kotlin, Android, Linux, Wayland, web developer, software engineer"
	/>
	<meta name="author" content="Yashwanth" />
	<meta name="robots" content="index, follow" />
	<link rel="canonical" href="https://coffee7cup.github.io/portfolio/" />
	<link rel="icon" href={favicon} />
	<link rel="icon" type="image/svg+xml" href="https://coffee7cup.github.io/portfolio/favicon.svg" />

	<!-- Open Graph / Facebook -->
	<meta property="og:type" content="website" />
	<meta property="og:url" content="https://coffee7cup.github.io/portfolio/" />
	<meta property="og:title" content="Yashwanth | Systems & Fullstack Engineer — Portfolio" />
	<meta
		property="og:description"
		content="Portfolio of Yashwanth — a systems and fullstack engineer building high-performance infrastructure with Rust, Go, Svelte, and Kotlin. Explore projects, skills, and experience."
	/>
	<meta property="og:image" content="https://coffee7cup.github.io/portfolio/og.png" />
	<meta property="og:image:alt" content="Yashwanth's Portfolio Logo" />
	<meta property="og:site_name" content="Yashwanth's Portfolio" />
	<meta property="og:locale" content="en_US" />

	<!-- Twitter Card -->
	<meta name="twitter:card" content="summary" />
	<meta name="twitter:url" content="https://coffee7cup.github.io/portfolio/" />
	<meta name="twitter:title" content="Yashwanth | Systems & Fullstack Engineer — Portfolio" />
	<meta
		name="twitter:description"
		content="Portfolio of Yashwanth — a systems and fullstack engineer building high-performance infrastructure with Rust, Go, Svelte, and Kotlin."
	/>
	<meta name="twitter:image" content="https://coffee7cup.github.io/portfolio/og.png" />
	<meta name="twitter:image:alt" content="Yashwanth's Portfolio Logo" />

	<!-- JSON-LD Structured Data -->
	{@html `<script type="application/ld+json"> ${JSON.stringify({
		'@context': 'https://schema.org',
		'@type': 'Person',
		name: 'Yashwanth',
		url: 'https://coffee7cup.github.io/portfolio/',
		image: 'https://coffee7cup.github.io/portfolio/og.png',
		jobTitle: 'Systems & Fullstack Engineer',
		description: portfolioData.personal.bio,
		email: `mailto:${portfolioData.personal.email}`,
		sameAs: [portfolioData.personal.github, portfolioData.personal.linkedin],
		knowsAbout: [
			'Rust',
			'Go',
			'Svelte',
			'SvelteKit',
			'Kotlin',
			'Jetpack Compose',
			'Linux',
			'Wayland',
			'Systems Programming',
			'Fullstack Development',
			'PostgreSQL',
			'Three.js',
			'WebSockets'
		]
	})}</script>`}

	<!-- WebSite schema for sitelinks search box -->
	{@html `<script type="application/ld+json">${JSON.stringify({
		'@context': 'https://schema.org',
		'@type': 'WebSite',
		name: "Yashwanth's Portfolio",
		url: 'https://coffee7cup.github.io/portfolio/'
	})}</script>`}
</svelte:head>

<!-- Premium Loader Screen Overlay -->
{#if showLoader}
	<Loading progress={loadProgress} status={loadStatus} />
{/if}

{#if isLoaded}
	<!-- Floating Nav Bar -->
	<header
		class="fixed bottom-4 left-1/2 z-1000 h-10 -translate-x-1/2 transition-all duration-300 md:top-5"
	>
		<div
			class="flex items-center justify-center gap-2 rounded-full border border-text-main/10 bg-bg-main/70 px-4 py-2 backdrop-blur-sm transition-all duration-300 md:min-w-[30vw] md:px-6 md:py-3"
		>
			<!-- Prev -->
			<button
				onclick={goPrev}
				aria-label="Previous section"
				class="flex h-6 w-6 shrink-0 cursor-pointer items-center justify-center rounded-full text-text-sub transition-colors duration-200 hover:text-accent"
			>
				<svg
					class="h-4.5 w-4.5"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					viewBox="0 0 24 24"
				>
					<path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
				</svg>
			</button>

			<!-- Center: current label / expanded list -->
			<div class="relative flex items-center justify-center">
				{#if !expanded}
					<button
						onclick={handleExpand}
						class="text-md min-w-[64px] cursor-pointer text-center font-stroke-display tracking-wider text-accent uppercase transition-colors duration-300 sm:text-sm"
					>
						{navItems.find((i) => i.id === activeSection)?.label ?? ''}
					</button>
				{:else}
					<nav class="flex items-center gap-3 sm:gap-4 md:gap-5">
						{#each navItems as item (item.id)}
							<a
								href="#{item.id}"
								onclick={(e) => {
									e.preventDefault();
									scrollToId(item.id);
								}}
								class="font-stroke-display text-[9px] tracking-wider uppercase transition-colors duration-300 sm:text-xs {activeSection ===
								item.id
									? 'text-accent'
									: 'text-text-sub hover:text-text-main'}"
							>
								{item.label}
							</a>
						{/each}
					</nav>
				{/if}
			</div>

			<!-- Next -->
			<button
				onclick={goNext}
				aria-label="Next section"
				class="flex h-6 w-6 shrink-0 cursor-pointer items-center justify-center rounded-full text-text-sub transition-colors duration-200 hover:text-accent"
			>
				<svg
					class="h-4.5 w-4.5"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					viewBox="0 0 24 24"
				>
					<path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
				</svg>
			</button>

			<div class="h-4 w-px bg-text-main/10"></div>

			<!-- Theme toggle -->
			<button
				onclick={toggleTheme}
				aria-label="Toggle Theme"
				class="group flex h-6 w-6 shrink-0 cursor-pointer items-center justify-center rounded-full text-text-sub transition-all duration-300 hover:text-accent"
			>
				{#if isDark}
					<svg
						class="h-4.5 w-4.5 transition-transform duration-300 group-hover:scale-110"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						viewBox="0 0 24 24"
					>
						<path
							stroke-linecap="round"
							stroke-linejoin="round"
							d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364-6.364l-.707.707M6.343 17.657l-.707.707m0-12.728l.707.707m12.728 12.728l.707.707M12 8a4 4 0 100 8 4 4 0 000-8z"
						/>
					</svg>
				{:else}
					<svg
						class="h-4.5 w-4.5 transition-transform duration-300 group-hover:scale-110"
						fill="none"
						stroke="currentColor"
						stroke-width="2"
						viewBox="0 0 24 24"
					>
						<path
							stroke-linecap="round"
							stroke-linejoin="round"
							d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"
						/>
					</svg>
				{/if}
			</button>
		</div>
	</header>
	<a
		href={resolve('/resume.pdf')}
		download="Resume_{portfolioData.personal.name}.pdf"
		aria-label="Download Resume"
		class="group fixed right-4 bottom-4 z-50 flex h-10 w-10 items-center justify-center rounded-full border border-text-main/10 bg-bg-main/70 text-text-sub backdrop-blur-sm transition-all duration-300 hover:border-accent hover:text-accent md:right-6 md:bottom-6 md:h-12 md:w-12"
	>
		<!-- Tooltip -->
		<span
			class="pointer-events-none absolute right-full mr-3 rounded-md border border-accent/30 bg-bg-main/90 px-4 py-3 text-lg whitespace-nowrap text-accent opacity-0 backdrop-blur-sm transition-all duration-300 group-hover:opacity-100"
		>
			Download Resume
		</span>

		<svg
			class="h-5 w-5 md:h-6 md:w-6"
			fill="none"
			stroke="currentColor"
			stroke-width="2"
			viewBox="0 0 24 24"
		>
			<path
				stroke-linecap="round"
				stroke-linejoin="round"
				d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"
			/>
		</svg>
	</a>
	{@render children()}
{/if}
