<script lang="ts">
	import type { Snippet } from 'svelte';
	import type { HTMLAttributes } from 'svelte/elements';
	import type { IconComponent } from '../../icon.js';
	import Spinner from '../spinner/Spinner.svelte';

	type Props = Omit<HTMLAttributes<HTMLElement>, 'children'> & {
		/** Renders an <a> instead of a <button>. External (http) links open in a new tab. */
		/** The button or anchor element. Bindable. */
		ref?: HTMLButtonElement | HTMLAnchorElement | null;
		href?: string;
		target?: string;
		rel?: string;
		type?: 'button' | 'submit' | 'reset';
		/** Id of the form a submit button belongs to, e.g. when it sits in a dialog footer. */
		form?: string;
		/** Download the linked file instead of navigating to it, optionally under this name. */
		download?: boolean | string;
		disabled?: boolean;
		/** Replaces the icon with a Spinner and blocks clicks. */
		loading?: boolean;
		/** `overlay` is a translucent, blurred, fully rounded button for use on top of images or media. */
		variant?: 'primary' | 'secondary' | 'ghost' | 'overlay';
		size?: 'sm' | 'md' | 'lg';
		/** Any icon component, e.g. from `@lucide/svelte`. */
		icon?: IconComponent;
		/** Accessible name. Required when the button has no label (icon-only). */
		label?: string;
		/** Replaces the icon, e.g. for a custom SVG or an Avatar. */
		leading?: Snippet;
		children?: Snippet;
	};

	let {
		ref = $bindable(null),
		href,
		target,
		rel,
		type = 'button',
		form,
		download,
		disabled = false,
		loading = false,
		variant = 'primary',
		size = 'md',
		icon: Icon,
		label,
		leading,
		class: className,
		children,
		...rest
	}: Props = $props();

	let iconOnly = $derived(!children);
	let resolvedTarget = $derived(target ?? (href?.startsWith('http') ? '_blank' : undefined));
	let resolvedRel = $derived(rel ?? (resolvedTarget === '_blank' ? 'noopener' : undefined));
	/* href comes from the consumer, who resolves it; this library has no routes */
	let linkProps = $derived({ href, target: resolvedTarget, rel: resolvedRel });
	let classes = $derived([
		'button',
		`button--${variant}`,
		`button--${size}`,
		{
			'button--icon-only': iconOnly,
			'button--no-icon': !Icon && !leading && !loading,
			'button--loading': loading
		},
		className
	]);
</script>

{#snippet content()}
	{#if loading}
		<Spinner class="button-spinner" aria-hidden="true" />
	{:else if leading}
		{@render leading()}
	{:else if Icon}<Icon class="button-icon" aria-hidden="true" />{/if}
	{#if children}<span class="button-label">{@render children()}</span>{/if}
{/snippet}

{#if href && !disabled && !loading}
	<!-- href comes from the consumer, who resolves it; this library has no routes -->
	<a
		{...rest}
		{...linkProps}
		download={download === true ? '' : download || undefined}
		bind:this={ref}
		aria-label={label}
		class={classes}
	>
		{@render content()}
	</a>
{:else}
	<button
		{...rest}
		bind:this={ref}
		{type}
		{form}
		disabled={disabled || loading}
		aria-busy={loading || undefined}
		aria-label={label}
		class={classes}
	>
		{@render content()}
	</button>
{/if}

<style>
	@layer svelte-ui {
		.button {
			display: inline-flex;
			align-items: center;
			justify-content: center;
			gap: 6px;
			min-width: 0;
			box-sizing: border-box;
			border: none;
			border-radius: var(--radius-lg);
			font-family: inherit;
			font-size: 13px;
			text-decoration: none;
			outline: none;
			cursor: pointer;
			user-select: none;
			transition:
				background-color 200ms ease,
				color 200ms ease,
				opacity 200ms ease;
		}

		.button:disabled {
			cursor: not-allowed;
			opacity: 0.7;
		}

		.button--loading:disabled {
			cursor: progress;
			opacity: 1;
		}

		.button-label {
			overflow: hidden;
			min-width: 0;
			white-space: nowrap;
			text-overflow: ellipsis;
		}

		.button:focus-visible {
			outline: 2px solid var(--color-accent);
			outline-offset: 2px;
		}

		.button :global(.button-icon) {
			width: 16px;
			height: 16px;
			flex-shrink: 0;
		}

		/* 2px smaller than the icon it replaces */
		.button :global(.button-spinner) {
			--spinner-size: 14px;
		}

		.button--sm :global(.button-spinner) {
			--spinner-size: 12px;
		}

		/* Sizes */

		.button--lg {
			height: 36px;
			padding: 0 20px 0 16px;
		}

		.button--md {
			height: 32px;
			padding: 0 15px 0 11px;
		}

		.button--sm {
			height: 28px;
			padding: 0 12px 0 9px;
			gap: 5px;
			border-radius: var(--radius-md);
			font-size: 12px;
		}

		.button--sm :global(.button-icon) {
			width: 14px;
			height: 14px;
		}

		.button--no-icon.button--sm {
			padding: 0 12px;
		}

		.button--no-icon.button--lg {
			padding: 0 20px;
		}

		.button--no-icon.button--md {
			padding: 0 16px;
		}

		/* Icon-only is square */
		.button--icon-only.button--lg {
			width: 36px;
			padding: 0;
		}

		.button--icon-only.button--md {
			width: 32px;
			padding: 0;
		}

		.button--icon-only.button--sm {
			width: 28px;
			padding: 0;
		}

		/* Variants */

		.button--primary {
			background-color: var(--color-accent);
			color: var(--color-accent-foreground);
		}

		.button--primary:hover:not(:disabled) {
			background-color: var(--color-accent-hover);
		}

		.button--secondary {
			background-color: var(--color-surface);
			color: var(--color-text);
		}

		.button--secondary:hover:not(:disabled) {
			background-color: var(--color-surface-hover);
		}

		.button--ghost {
			background-color: transparent;
			color: var(--color-text);
		}

		.button--ghost:hover:not(:disabled) {
			background-color: var(--color-surface);
		}

		/* Pill with a label, circle when icon-only */
		.button--overlay {
			border-radius: var(--radius-full);
			corner-shape: round;
			background-color: color-mix(in srgb, var(--color-surface) 60%, transparent);
			-webkit-backdrop-filter: blur(8px);
			backdrop-filter: blur(8px);
			color: var(--color-text);
		}

		.button--overlay:hover:not(:disabled) {
			background-color: color-mix(in srgb, var(--color-surface) 75%, transparent);
		}

		@media (forced-colors: active) {
			.button {
				border: 1px solid ButtonText;
			}

			.button:focus-visible {
				outline-color: Highlight;
			}

			.button--primary {
				border-width: 2px;
			}

			.button:disabled:not(.button--loading) {
				color: GrayText;
				border-color: GrayText;
				opacity: 1;
			}
		}

		@media (prefers-reduced-motion: reduce) {
			.button {
				transition: none;
			}
		}
	}
</style>
