<script lang="ts">
	import ArrowLeft from '~icons/lucide/arrow-left';

	import { EditorialList, ThemeToggle, WritingLink } from '$lib';
	import {
		createAbsoluteUrl,
		createSocialImageUrl,
		SITE_AUTHOR,
		SITE_LANGUAGE,
		SITE_NAME,
		SITE_SOCIAL_HANDLE,
		SOCIAL_IMAGE_HEIGHT,
		SOCIAL_IMAGE_WIDTH
	} from '$lib/site';
	import type { PageProps } from './$types';

	const pageUrl = createAbsoluteUrl('/blog/');
	const pageTitle = 'Blog | Malte Hedderich';
	const pageDescription =
		'Essays by Malte Hedderich on LLM applications, AI agents, evaluation, prompt optimization, and machine learning engineering.';
	const pageImage = createSocialImageUrl('blog.png');
	const pageImageAlt = 'Blog by Malte Hedderich on hedderich.pro';

	let { data }: PageProps = $props();

	let structuredData = $derived(
		JSON.stringify({
			'@context': 'https://schema.org',
			'@id': `${pageUrl}#blog`,
			'@type': 'Blog',
			description: pageDescription,
			inLanguage: SITE_LANGUAGE,
			name: `${SITE_NAME} Blog`,
			publisher: {
				'@type': 'Person',
				name: SITE_AUTHOR,
				url: createAbsoluteUrl('/')
			},
			url: pageUrl,
			blogPost: data.posts.map((post) => ({
				'@type': 'BlogPosting',
				datePublished: post.publishedAt,
				description: post.summary,
				headline: post.title,
				url: createAbsoluteUrl(post.href)
			}))
		})
	);
</script>

<svelte:head>
	<title>{pageTitle}</title>
	<meta name="description" content={pageDescription} />
	<meta name="author" content={SITE_AUTHOR} />
	<meta name="robots" content="index,follow,max-image-preview:large" />
	<link rel="canonical" href={pageUrl} />
	<meta property="og:locale" content="en_US" />
	<meta property="og:type" content="website" />
	<meta property="og:site_name" content={SITE_NAME} />
	<meta property="og:title" content={pageTitle} />
	<meta property="og:description" content={pageDescription} />
	<meta property="og:url" content={pageUrl} />
	<meta property="og:image" content={pageImage} />
	<meta property="og:image:secure_url" content={pageImage} />
	<meta property="og:image:type" content="image/png" />
	<meta property="og:image:width" content={String(SOCIAL_IMAGE_WIDTH)} />
	<meta property="og:image:height" content={String(SOCIAL_IMAGE_HEIGHT)} />
	<meta property="og:image:alt" content={pageImageAlt} />
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:site" content={SITE_SOCIAL_HANDLE} />
	<meta name="twitter:creator" content={SITE_SOCIAL_HANDLE} />
	<meta name="twitter:url" content={pageUrl} />
	<meta name="twitter:title" content={pageTitle} />
	<meta name="twitter:description" content={pageDescription} />
	<meta name="twitter:image" content={pageImage} />
	<meta name="twitter:image:alt" content={pageImageAlt} />
	<svelte:element this={'script'} type="application/ld+json">{structuredData}</svelte:element>
</svelte:head>

<div class="ds-page">
	<div class="ds-page-frame blog-index-frame">
		<header class="blog-index-bar ds-surface" data-mode="signal">
			<!-- eslint-disable-next-line svelte/no-navigation-without-resolve -->
			<a class="ds-inline-link" href="/">
				<span aria-hidden="true" class="blog-index-bar__back-icon">
					<ArrowLeft class="size-4" />
				</span>
				Back home
			</a>
			<ThemeToggle class="blog-index-bar__theme" />
		</header>

		<main class="blog-index-main ds-page-stack" id="main-content" tabindex="-1">
			<header class="blog-index-hero ds-surface" data-mode="signal">
				<div class="blog-index-hero__body">
					<p class="ds-eyebrow">Writing Archive</p>
					<h1 class="blog-index-title">Blog</h1>
					<p class="blog-index-intro">
						Notes on production AI systems, agent design, prompt optimization, and the machine
						learning plumbing that decides whether ideas survive contact with real users.
					</p>
				</div>
			</header>

			<section aria-labelledby="archive-title" class="ds-section">
				<div class="ds-section__rail space-y-4">
					<h2 class="ds-section__heading" id="archive-title">Archive</h2>
					<p class="ds-section__copy">{data.posts.length} pieces, newest first.</p>
				</div>

				<EditorialList items={data.posts}>
					{#snippet row(post)}<WritingLink {post} />{/snippet}
				</EditorialList>
			</section>
		</main>
	</div>
</div>

<style>
	/* The back link and theme toggle form the banner; the title and intro open <main>, so the
	   skip link lands on them. Both halves share one signal panel: below 1024px the banner is
	   its first row; from 1024px it overlays the panel's top row on the same columns. */
	.blog-index-bar,
	.blog-index-hero {
		margin-inline: calc(-1 * var(--page-gutter));
		padding-inline: var(--page-gutter);
	}
	.blog-index-bar {
		align-items: start;
		column-gap: var(--space-md);
		display: grid;
		grid-template-columns: minmax(0, 1fr) auto;
		padding-block: var(--space-lg);
	}
	.blog-index-bar .ds-inline-link {
		justify-self: start;
	}
	.blog-index-bar__back-icon {
		display: inline-flex;
	}
	.blog-index-hero {
		padding-bottom: var(--space-xl);
	}
	.blog-index-hero__body {
		display: grid;
		gap: var(--space-md);
	}
	.blog-index-title {
		font-size: var(--text-display);
		line-height: var(--leading-display);
	}
	.blog-index-intro {
		font-size: var(--text-lead);
		line-height: 1.75;
		max-width: var(--measure-prose);
	}
	@media (min-width: 1024px) {
		.blog-index-frame {
			column-gap: var(--layout-gap);
			display: grid;
			grid-template-columns: var(--layout-rail) minmax(0, 1fr) auto;
		}
		.blog-index-bar,
		.blog-index-main {
			grid-row: 1;
		}
		.blog-index-bar,
		.blog-index-main,
		.blog-index-hero {
			column-gap: var(--layout-gap);
			grid-column: 1 / -1;
			grid-template-columns: subgrid;
		}
		.blog-index-main > * {
			grid-column: 1 / -1;
		}
		/* Painted above the panel but transparent, to the pointer too, except for its own
		   controls. */
		.blog-index-bar {
			align-self: start;
			background: none;
			padding-block: var(--space-xl) 0;
			pointer-events: none;
			position: relative;
			z-index: 1;
		}
		.blog-index-bar > :global(*) {
			pointer-events: auto;
		}
		.blog-index-bar .ds-inline-link {
			grid-column: 1;
		}
		.blog-index-bar :global(.blog-index-bar__theme) {
			grid-column: 3;
		}
		.blog-index-hero {
			display: grid;
			padding-block: var(--space-xl);
		}
		/* Centre the eyebrow on the 44px back link and theme control. */
		.blog-index-hero__body {
			grid-column: 2;
			padding-top: var(--space-xs);
		}
	}
</style>
