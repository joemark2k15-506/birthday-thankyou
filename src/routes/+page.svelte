<script lang="ts">
	import { onMount, tick } from 'svelte';
	import gsap from 'gsap';
	import { ScrollTrigger } from 'gsap/dist/ScrollTrigger';
	import confetti from 'canvas-confetti';

	// Register GSAP Plugin
	if (typeof window !== 'undefined') {
		gsap.registerPlugin(ScrollTrigger);
	}

	// Application State (Runes)
	let step = $state(1);
	let name = $state('');
	let venue = $state('');
	let saapadu = $state('');
	let showError = $state(false);
	let prankRevealed = $state(false);
	let secretRevealed = $state(false);
	let venueOpen = $state(false);
	let menuOpen = $state(false);

	const venues = ['Jkans Foods', 'KFC', 'Keerthana Hotel'];
	let foodSuggestions = $derived.by(() => {
		const mapping: Record<string, string[]> = {
			'Jkans Foods': ['Chicken Rice', 'Shawarma', 'Full Grill', 'BBQ Chicken', 'Tandoori'],
			'KFC': ['Zinger Burger', 'Hot & Crispy Bucket', 'Popcorn Chicken', 'French Fries'],
			'Keerthana Hotel': ['Kari Dosa', 'Mutton Chukka', 'Kothu Parotta', 'Mutton Biryani']
		};
		return mapping[venue] || [];
	});

	let typingText = $state('');
	let typingIndex = 0;

	const userEmoji = '🦁'; // CSK Lion emoji
	let displayName = $derived(name ? `${name} ${userEmoji}` : '');

	// Elements
	let inputEl: HTMLElement | undefined = $state();
	let prankSection: HTMLElement | undefined = $state();

	const footerMessages = [
		'> System verified... Whistle Podu! 🦁',
		'> Developed with 💛 by M Joe Mark'
	];

	// Handle Screen 1 Submission
	async function handleLandingSubmit(e: Event) {
		e.preventDefault();
		if (!name.trim()) {
			showError = true;
			const target = inputEl;
			if (target) {
				gsap.to(target, {
					x: 10,
					repeat: 5,
					yoyo: true,
					duration: 0.05,
					ease: 'none',
					onComplete: () => gsap.set(target, { x: 0 })
				});
			}
			return;
		}

		showError = false;

		// Haptic Feedback
		if (typeof navigator !== 'undefined' && navigator.vibrate) {
			navigator.vibrate([100, 50, 100]);
		}

		// CSK Confetti (Yellow & Blue)
		confetti({
			particleCount: 150,
			spread: 100,
			origin: { y: 0.6 },
			colors: ['#F9CD05', '#004B8D']
		});

		// Transition to Screen 2
		const timeline = gsap.timeline();
		timeline.to('.landing-card', {
			opacity: 0,
			scale: 0.9,
			duration: 0.6,
			ease: 'power2.inOut',
			onComplete: async () => {
				step = 2;
				await tick();
				initScreen2Animations();
				ScrollTrigger.refresh();
				startTyping();
			}
		});
	}

	// Initialize Screen 2 Animations
	function initScreen2Animations() {
		// Parallax Background
		gsap.to('.csk-bg', {
			yPercent: 15,
			ease: 'none',
			scrollTrigger: {
				trigger: 'body',
				start: 'top top',
				end: 'bottom bottom',
				scrub: true
			}
		});

		// Line-by-line reveal
		const lines = document.querySelectorAll('.reveal-line');
		lines.forEach((line) => {
			gsap.from(line, {
				scrollTrigger: {
					trigger: line,
					start: 'top 90%',
					toggleActions: 'play none none reverse'
				},
				opacity: 0,
				y: 30,
				duration: 0.8,
				ease: 'power3.out'
			});
		});

		// Ensure layout recalculation
		ScrollTrigger.refresh();
	}

	// Handle Secret Reveal
	async function handleSecretReveal() {
		// Haptic Feedback
		if (typeof navigator !== 'undefined' && navigator.vibrate) {
			navigator.vibrate(50);
		}

		const tl = gsap.timeline();
		tl.to('.professional-message', {
			opacity: 0,
			y: -20,
			duration: 0.5,
			display: 'none',
			ease: 'power2.inOut'
		})
		.to('.easter-egg-btn', {
			opacity: 0,
			duration: 0.3,
			display: 'none'
		})
		.call(() => {
			secretRevealed = true;
		})
		.fromTo('.treat-trap-section', {
			opacity: 0,
			y: 50,
			scale: 0.95
		}, {
			opacity: 1,
			y: 0,
			scale: 1,
			duration: 0.8,
			display: 'block',
			ease: 'back.out(1.7)',
			onComplete: () => ScrollTrigger.refresh()
		});
	}

	function selectVenue(v: string) {
		venue = v;
		venueOpen = false;
		saapadu = '';
	}

	function selectMenu(m: string) {
		saapadu = m;
		menuOpen = false;
	}

	// Handle Close Secret
	function handleCloseSecret() {
		// Haptic Feedback
		if (typeof navigator !== 'undefined' && navigator.vibrate) {
			navigator.vibrate(50);
		}

		const tl = gsap.timeline();
		tl.to('.treat-trap-section', {
			opacity: 0,
			y: 20,
			duration: 0.4,
			display: 'none',
			ease: 'power2.in'
		})
		.call(() => {
			secretRevealed = false;
			venue = '';
			saapadu = '';
			prankRevealed = false;
		})
		.fromTo(['.professional-message', '.easter-egg-btn'], {
			opacity: 0,
			y: 30
		}, {
			opacity: (i) => i === 0 ? 1 : 0.6,
			y: 0,
			duration: 0.6,
			display: 'block',
			stagger: 0.2,
			ease: 'power3.out',
			onComplete: () => ScrollTrigger.refresh()
		});
	}

	// Prank Logic: Watch inputs
	$effect(() => {
		if (venue && saapadu && !prankRevealed) {
			prankRevealed = true;
			tick().then(() => {
				const section = prankSection;
				if (section) {
					gsap.from(section, {
						height: 0,
						opacity: 0,
						duration: 0.5,
						ease: 'back.out(1.7)'
					});
					gsap.to('body', {
						x: 5,
						repeat: 5,
						yoyo: true,
						duration: 0.05
					});
				}
			});
		}
	});

	// Terminal Typing Effect
	function startTyping() {
		let fullText = footerMessages.join('\n');
		let interval = setInterval(() => {
			if (typingIndex < fullText.length) {
				typingText += fullText[typingIndex];
				typingIndex++;
			} else {
				clearInterval(interval);
			}
		}, 40);
	}

	function nameEmojiAnim(node: HTMLElement) {
		gsap.from(node, {
			scale: 0,
			opacity: 0,
			duration: 0.5,
			ease: 'back.out(2)'
		});
	}

	onMount(() => {
		// Screen 1 Initial Animation
		gsap.from('.landing-card', {
			opacity: 0,
			y: 50,
			duration: 1,
			delay: 0.5,
			ease: 'power4.out'
		});
	});
</script>

<div class="relative min-h-dvh w-full overflow-x-hidden overflow-y-auto csk-navy-bg">
	<!-- Global Embers Background -->
	<div class="fixed inset-0 pointer-events-none overflow-hidden z-0">
		{#each Array(40) as _, i}
			<div 
				class="absolute rounded-full animate-float-up"
				style="
					left: {Math.random() * 100}%; 
					bottom: -20px; 
					width: {2 + Math.random() * 4}px;
					height: {2 + Math.random() * 4}px;
					background-color: {['#F9CD05', '#FF8C00', '#FFD700'][Math.floor(Math.random() * 3)]};
					animation-delay: {Math.random() * 8}s; 
					animation-duration: {6 + Math.random() * 8}s;
					opacity: {0.3 + Math.random() * 0.4};
					box-shadow: 0 0 10px #F9CD05;
				"
			></div>
		{/each}
	</div>

	<!-- Screen 1: Landing -->
	{#if step === 1}
		<div class="relative z-10 flex items-center justify-center min-h-dvh p-6">
			<div class="landing-card glassmorphic-yellow w-[90%] max-w-md p-8 rounded-[2.5rem] neon-shadow-yellow text-center font-poppins flex flex-col gap-6">
				<h1 class="text-3xl font-black neon-text-yellow leading-tight italic font-bebas tracking-wide">
					Hey there! Wait... <br/> Yaaru pa nee? Un peru enna?
				</h1>

				<form onsubmit={handleLandingSubmit} class="flex flex-col gap-8">
					<div class="relative" bind:this={inputEl}>
						<input
							type="text"
							bind:value={name}
							placeholder="Enter your name..."
							class="w-full bg-navy-900/40 border-2 {showError ? 'border-red-500' : 'border-yellow-500/30'} rounded-2xl pl-6 pr-14 py-5 text-white placeholder-yellow-500/40 focus:outline-none focus:border-[#F9CD05] focus:ring-4 focus:ring-[#F9CD05]/20 transition-all text-lg backdrop-blur-xl"
							minlength="1"
						/>
						{#if name.length > 0}
							<span 
								class="absolute right-5 top-1/2 -translate-y-1/2 text-2xl"
								use:nameEmojiAnim
							>
								{userEmoji}
							</span>
						{/if}
						{#if showError}
							<p class="absolute -bottom-7 left-0 text-red-500 text-sm font-bold animate-pulse px-2">
								Peru type pannunga boss! 😅
							</p>
						{/if}
					</div>

					<button
						type="submit"
						class="w-full bg-[#F9CD05] text-[#001A33] font-black py-5 rounded-2xl shadow-[0_10px_30px_rgba(249,205,5,0.4)] hover:scale-[1.02] active:scale-95 transition-all text-xl uppercase tracking-widest font-bebas"
					>
						Ulla Oru Surprise Irukku... Open Pannu 😉💛
					</button>
				</form>
			</div>
		</div>
	{/if}

	<!-- Screen 2: Cinematic Reveal -->
	{#if step === 2}
		<div class="relative z-10 w-full">
			<!-- Parallax BG -->
			<div 
				class="csk-bg fixed inset-0 bg-cover bg-center z-0 opacity-40 scale-110"
				style="background-image: url('/csk-bg.png');"
			></div>
			
			<div class="relative z-10 flex flex-col items-center pt-20 pb-40 px-6 max-w-2xl mx-auto">
				<!-- Pulsing Logo -->
				<div class="logo-pulse mb-20 bg-white/10 p-4 rounded-full backdrop-blur-md border border-yellow-500/30 shadow-2xl">
					<img src="/csk-logo.png" alt="CSK Logo" class="w-32 h-32 object-contain" />
				</div>

				<!-- Professional Message Container (Part A) -->
				<div class="professional-message glassmorphic w-[90%] max-w-md rounded-4xl p-8 md:p-10 mb-20 border-yellow-500/20 font-poppins flex flex-col gap-6">
					<h2 class="text-3xl font-black neon-text-yellow italic font-bebas tracking-wide reveal-line text-center">
						Hello {displayName} ✨🫂💖,
					</h2>

					<div class="space-y-6 text-[17px] leading-relaxed text-gray-100 font-medium reveal-line text-center wrap-break-word whitespace-normal">
						<p>Nethu ennoda birthday-ku time eduthu wish pannathukku romba thanks. Unga wishes and support eppovum enakku periya motivation-a irukku.</p>
						<p>Intha pudhu varusham innum nalla vishayangaloda start aagumnu namburen. Thanks for making my day special! ✨</p>
					</div>

					<div class="mt-4 pt-6 border-t border-yellow-500/10 text-center reveal-line">
						<p class="text-sm font-bold text-gray-400 uppercase tracking-widest mb-1">Best Regards,</p>
						<p class="text-3xl font-black text-yellow-500 font-bebas tracking-wider">
							Joe
						</p>
					</div>
				</div>

				<!-- Easter Egg Button (Part B) -->
				{#if !secretRevealed}
					<button 
						onclick={handleSecretReveal}
						class="easter-egg-btn mb-32 opacity-50 hover:opacity-100 transition-all duration-500 flex flex-col items-center gap-3 group"
					>
						<span class="text-yellow-500 text-3xl group-hover:scale-125 transition-transform animate-pulse">🏏</span>
						<span class="font-poppins text-xs tracking-[0.25em] text-yellow-500 uppercase font-medium">🤫 VIPs & Close Friends Click Here</span>
					</button>
				{/if}

				<!-- Part C: Treat Trap (Hidden by default) -->
				<div class="treat-trap-section glassmorphic-yellow w-[90%] max-w-md rounded-4xl p-8 border-yellow-500/30 font-poppins relative flex flex-col gap-6 {secretRevealed ? 'block' : 'hidden'}">
					<!-- Stylish Close Icon Button -->
					<button 
						onclick={handleCloseSecret}
						class="absolute top-4 right-4 p-2 rounded-full bg-yellow-500/10 text-yellow-500 hover:bg-yellow-500 hover:text-navy-900 transition-all duration-300 hover:scale-110 active:scale-95 group shadow-lg border border-yellow-500/20 z-20"
						aria-label="Close"
					>
						<svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="4" d="M6 18L18 6M6 6l12 12" />
						</svg>
					</button>

					<div class="mt-4 text-center">
						<h3 class="text-3xl font-black text-yellow-500 uppercase tracking-tighter font-bebas px-4 py-2 inline-block border-b-2 border-yellow-500/30">
							💛 Treat Masterplan 💛
						</h3>
					</div>

					<div class="flex flex-col gap-8">
						<!-- Combobox Venue Dropdown -->
						<div class="space-y-3">
							<label for="venue-select" class="text-sm font-bold text-yellow-500/60 uppercase tracking-widest ml-1 font-bebas">1. Select Venue</label>
							<div class="relative">
								<input 
									id="venue-select"
									type="text"
									bind:value={venue}
									onfocus={() => venueOpen = true}
									onblur={() => setTimeout(() => venueOpen = false, 200)}
									placeholder="Where's the treat?" 
									class="w-full bg-black/40 border {venueOpen ? 'border-yellow-500' : 'border-yellow-500/20'} rounded-2xl px-6 py-4 text-white placeholder-yellow-500/30 focus:outline-none focus:border-yellow-500 transition-all backdrop-blur-md shadow-inner text-lg font-bold"
								/>
								
								{#if venueOpen}
									<ul class="absolute z-50 w-full mt-2 bg-[#001A33]/98 border border-yellow-500/30 rounded-2xl overflow-y-auto max-h-40 shadow-2xl backdrop-blur-2xl custom-scrollbar">
										{#each venues as v}
											<button 
												class="w-full px-6 py-4 text-left hover:bg-yellow-500 hover:text-navy-900 transition-colors border-b border-yellow-500/10 last:border-0 font-medium"
												onclick={() => selectVenue(v)}
											>
												{v}
											</button>
										{/each}
									</ul>
								{/if}

								{#if venue && venues.includes(venue)}
									<span class="absolute -right-2 -top-2 bg-green-500 text-white w-7 h-7 rounded-full flex items-center justify-center text-[10px] shadow-lg animate-bounce z-10">✔️</span>
								{/if}
							</div>
						</div>

						<!-- Combobox Saapadu Dropdown -->
						<div class="space-y-3">
							<label for="saapadu-select" class="text-sm font-bold text-yellow-500/60 uppercase tracking-widest ml-1 font-bebas">2. What to eat? (Saapadu)</label>
							<div class="relative">
								<input 
									id="saapadu-select"
									type="text"
									bind:value={saapadu}
									disabled={!venue}
									onfocus={() => menuOpen = true}
									onblur={() => setTimeout(() => menuOpen = false, 200)}
									placeholder={venue ? "Choose your favorite..." : "Select venue first..."}
									class="w-full bg-black/40 border {menuOpen ? 'border-yellow-500' : 'border-yellow-500/20'} rounded-2xl px-6 py-4 text-white placeholder-yellow-500/30 focus:outline-none focus:border-yellow-500 transition-all backdrop-blur-md shadow-inner text-lg font-bold disabled:opacity-30 disabled:cursor-not-allowed"
								/>

								{#if menuOpen && foodSuggestions.length > 0}
									<ul class="absolute z-50 w-full mt-2 bg-[#001A33]/98 border border-yellow-500/30 rounded-2xl overflow-y-auto max-h-40 shadow-2xl backdrop-blur-2xl custom-scrollbar">
										{#each foodSuggestions as item}
											<button 
												class="w-full px-6 py-4 text-left hover:bg-yellow-500 hover:text-navy-900 transition-colors border-b border-yellow-500/10 last:border-0 font-medium"
												onclick={() => selectMenu(item)}
											>
												{item}
											</button>
										{/each}
									</ul>
								{/if}

								{#if saapadu && foodSuggestions.includes(saapadu)}
									<span class="absolute -right-2 -top-2 bg-yellow-500 text-navy-900 w-7 h-7 rounded-full flex items-center justify-center text-sm shadow-lg animate-pulse z-10">🍕</span>
								{/if}
							</div>
						</div>

						<!-- The Twist -->
						{#if prankRevealed}
							<div bind:this={prankSection} class="pt-8 space-y-6 border-t border-yellow-500/20">
								<div class="space-y-3">
									<label class="text-sm font-bold text-red-400 uppercase tracking-widest ml-1" for="sponsor-input">Sponsor (Bill Payee)</label>
									<input 
										id="sponsor-input"
										type="text" 
										value={displayName} 
										readonly
										class="w-full bg-red-500/10 border-2 border-red-500/50 rounded-xl px-5 py-4 text-red-400 font-black text-lg cursor-not-allowed"
									/>
								</div>
								<div class="bg-yellow-500/10 p-6 rounded-2xl border border-yellow-500/20">
									<p class="text-white font-bold text-center leading-relaxed">
										(Aha! <span class="text-[#F9CD05]">Treat list confirm aagiduchu!</span> Appadiye <span class="text-[#F9CD05]">GPay/PhonePe-la</span> amount-a ready-a vachukkonga... Bill-a katti vittudunga, Naan Escaaap! 🏃‍♂️💨💳🤪)
									</p>
								</div>
							</div>
						{/if}
					</div>
				</div>
			</div>

			<!-- Terminal Footer -->
			<div class="fixed bottom-0 left-0 right-0 p-4 bg-black/80 backdrop-blur-lg border-t border-yellow-500/20 z-50">
				<div class="max-w-2xl mx-auto font-mono text-[12px] text-yellow-500/70 whitespace-pre-line leading-relaxed">
					{typingText}
				</div>
			</div>
		</div>
	{/if}
</div>

<style>
	:global(body) {
		background-color: #000D1A;
		color: white;
		margin: 0;
		padding: 0;
		font-family: var(--font-poppins);
	}

	.csk-navy-bg {
		background: radial-gradient(circle at center, #001A33 0%, #000D1A 100%);
	}

	@keyframes float-up {
		0% { transform: translateY(0) scale(1); opacity: 0; }
		20% { opacity: 0.6; }
		80% { opacity: 0.4; }
		100% { transform: translateY(-100vh) scale(0.5); opacity: 0; }
	}

	.animate-float-up {
		animation: float-up linear infinite;
	}

	.logo-pulse {
		animation: pulse 3s ease-in-out infinite;
	}

	@keyframes pulse {
		0%, 100% { transform: scale(1); filter: brightness(1); }
		50% { transform: scale(1.05); filter: brightness(1.2); }
	}

	.glassmorphic {
		background: rgba(255, 255, 255, 0.03);
		backdrop-filter: blur(15px);
		-webkit-backdrop-filter: blur(15px);
		border: 1px solid rgba(249, 205, 5, 0.15);
		box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
	}

	.glassmorphic-yellow {
		background: rgba(249, 205, 5, 0.05);
		backdrop-filter: blur(20px);
		-webkit-backdrop-filter: blur(20px);
		border: 1px solid rgba(249, 205, 5, 0.2);
	}

	.neon-text-yellow {
		color: #F9CD05;
		text-shadow: 0 0 15px rgba(249, 205, 5, 0.4);
	}

	.neon-shadow-yellow {
		box-shadow: 0 0 30px rgba(249, 205, 5, 0.2);
	}

	.custom-scrollbar::-webkit-scrollbar {
		width: 6px;
	}

	.custom-scrollbar::-webkit-scrollbar-track {
		background: rgba(0, 26, 51, 0.5);
		border-radius: 10px;
	}

	.custom-scrollbar::-webkit-scrollbar-thumb {
		background: #F9CD05;
		border-radius: 10px;
	}

	.custom-scrollbar::-webkit-scrollbar-thumb:hover {
		background: #e0b904;
	}
</style>
