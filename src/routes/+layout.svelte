<script lang="ts">
	import { onMount } from 'svelte';
	import { page } from '$app/state';
	import { locales, localizeHref } from '$lib/paraglide/runtime';
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	import { clusterApiUrl } from '@solana/web3.js';
	import {
		WalletProvider,
		WalletMultiButton,
		ConnectionProvider
	} from '@svelte-on-solana/wallet-adapter-ui';

	let { children } = $props();

	const localStorageKey = 'walletAdapter';
	const network = clusterApiUrl('devnet'); // localhost or mainnet

	let wallets = $state<any[]>([]);

	onMount(async () => {
		const {
			PhantomWalletAdapter,
			SolflareWalletAdapter
		} = await import('@solana/wallet-adapter-wallets');

		wallets = [
			new PhantomWalletAdapter(),
			new SolflareWalletAdapter()
		];
	});
</script>

<svelte:head><link rel="icon" href={favicon} /></svelte:head>

<WalletProvider {localStorageKey} {wallets} autoConnect />
<ConnectionProvider {network} />

<div>
	{@render children()}
</div>

<WalletMultiButton />

<div style="display:none">
	{#each locales as locale}
		<a href={localizeHref(page.url.pathname, { locale })}>
			{locale}
		</a>
	{/each}
</div>
