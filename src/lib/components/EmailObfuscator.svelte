<script lang="ts">
	import { decryptEmail, type EncryptedEmailData } from '$lib/email-obfuscation';
	import { EMAIL_OBFUSCATION_KEY } from '$lib/public-config';
	import { onMount } from 'svelte';
	import type { Snippet } from 'svelte';

	type EmailObfuscatorState = {
		ariaLabel: string;
		email: string | undefined;
		failed: boolean;
		href: string | undefined;
		ready: boolean;
		text: string;
	};

	interface Props {
		children?: Snippet<[EmailObfuscatorState]>;
		encryptedData: EncryptedEmailData;
		fallbackHref?: string;
		label: string;
		loadingText: string;
	}

	let { children, encryptedData, fallbackHref, label, loadingText }: Props = $props();

	let decryptedEmail = $state<string>();
	let failed = $state(false);

	const href = $derived(decryptedEmail ? `mailto:${decryptedEmail}` : fallbackHref);
	const ready = $derived(decryptedEmail !== undefined);
	const text = $derived(decryptedEmail ?? loadingText);
	const ariaLabel = $derived(decryptedEmail ? `${label}: ${decryptedEmail}` : label);

	onMount(() => {
		let cancelled = false;

		const loadEmail = async () => {
			try {
				const email = await decryptEmail(encryptedData, EMAIL_OBFUSCATION_KEY);

				if (!cancelled) {
					decryptedEmail = email;
				}
			} catch (error) {
				console.error('Failed to decrypt the obfuscated email address.', error);

				if (!cancelled) {
					failed = true;
				}
			}
		};

		void loadEmail();

		return () => {
			cancelled = true;
		};
	});
</script>

{#if children}
	{@render children({ ariaLabel, email: decryptedEmail, failed, href, ready, text })}
{:else if !failed}
	{text}
{/if}
