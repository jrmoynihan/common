<!-- @component
Inspired by Adam Argyle @ https://web.dev/articles/building/a-dialog-component
-->
<script module lang="ts">
	export interface DialogProps extends Omit<HTMLDialogAttributes, 'open'> {
		/** A binding to the <dialog> element */
		dialog?: HTMLDialogElement;
		form_attributes?: HTMLFormAttributes;
		form?: Snippet<[HTMLFormAttributes & { method: 'dialog' }]>;
		/** The type of modal to use.  (Default: 'full')
		
		Full mode will provide a blurred backdrop and on small screens will be positioned at the bottom, and provide an additional slide-down animation when closing.

		Mini mode will not blur the backdrop and will be positioned at the center on the screen.
		*/
		mode?: 'full' | 'mini';
		/** Number of pixels to blur the ::backdrop pseudo-element background? (default: null) */
		blur?: number | null;
		/** In which direction should the dialog scale? */
		scale?: 'in' | 'out' | 'both' | 'none';
		/** In which direction should the dialog slide? */
		slide?: 'in' | 'out' | 'both' | 'none';
		/** In which direction should the dialog slide in from? */
		slide_in_from?: 'left' | 'right' | 'top' | 'bottom';
		/** In which direction should the dialog slide out to? */
		slide_out_to?: 'left' | 'right' | 'top' | 'bottom';
		/** A callback to run *after* the dialog opens. */
		onopened?: () => void | Promise<void>;
		/** A callback to run *before* the dialog opens. */
		onopening?: () => void | Promise<void>;
		/** A callback to run *after* the dialog closes. */
		onclosed?: () => void | Promise<void>;
		/** A callback to run *before* the dialog closes. */
		onclosing?: () => void | Promise<void>;
	}
</script>

<script lang="ts">
	import { dialog as dialog_action } from '../actions/dialog/dialog.js';
	import type { Snippet } from 'svelte';
	import type { HTMLDialogAttributes, HTMLFormAttributes } from 'svelte/elements';

	export const close = async () => {
		onclosing?.();
		dialog?.close();
		onclosed?.();
	};
	export const open = async () => {
		onopening?.();
		dialog?.showModal();
		onopened?.();
	};

	let {
		form,
		children,
		onopening,
		onclosing,
		onopened,
		onclosed,
		dialog = $bindable(),
		form_attributes,
		mode = 'full',
		blur = null,
		scale = 'out',
		slide = 'in',
		slide_in_from = 'bottom',
		slide_out_to = 'top',
		...attributes
	}: DialogProps = $props();
</script>

<!-- Could use this to use custom events, instead of the `dialog.ts` action?
https://svelte.dev/docs/typescript#enhancing-built-in-dom-types
-->
<dialog
	bind:this={dialog}
	use:dialog_action
	{...attributes}
	class={[
		'common-dialog',
		{
			'scale-in': scale === 'in' || scale === 'both',
			'scale-out': scale === 'out' || scale === 'both',
			'slide-in-from-left': slide_in_from === 'left' && (slide === 'in' || slide === 'both'),
			'slide-in-from-right': slide_in_from === 'right' && (slide === 'in' || slide === 'both'),
			'slide-in-from-top': slide_in_from === 'top' && (slide === 'in' || slide === 'both'),
			'slide-in-from-bottom': slide_in_from === 'bottom' && (slide === 'in' || slide === 'both'),
			'slide-out-to-left': slide_out_to === 'left' && (slide === 'out' || slide === 'both'),
			'slide-out-to-right': slide_out_to === 'right' && (slide === 'out' || slide === 'both'),
			'slide-out-to-top': slide_out_to === 'top' && (slide === 'out' || slide === 'both'),
			'slide-out-to-bottom': slide_out_to === 'bottom' && (slide === 'out' || slide === 'both')
		},
		attributes?.class
	]}
	data-blur={blur}
	data-mode={mode}
	style:--blur={typeof blur === 'number' ? `${blur}px` : `0`}
>
	{#if form}
		{@render form({ ...form_attributes, method: 'dialog' })}
	{:else}
		<form
			{...form_attributes}
			method="dialog"
			class={['modal-foreground', form_attributes?.class]}
			onclick={(e) => {
				e.stopPropagation();
				form_attributes?.onclick?.(e);
			}}
		>
			{@render children?.()}
		</form>
	{/if}
</dialog>

<style>
	@layer common.dialog {
		:global(html:has(dialog[open][data-mode='full'])) {
			overflow: hidden; /* prevent body from scrolling */
		}
		.common-dialog {
			/* May need to modify the `overflow` property to allow tooltips to escape the edges. */
			display: grid;
			scrollbar-width: thin;
			border-radius: var(--radius-3);
			box-shadow: var(--shadow-3);
			background: var(--dialog-background, var(--background, inherit));
			color: var(--dialog-color, var(--color, inherit));
			font-size: initial;
			height: fit-content;
			width: var(--dialog-width, max-content);
			border: var(--dialog-border, initial);
			place-self: var(--dialog-place-self, center);
			align-content: start;
			max-block-size: min(80vh, 100%);
			max-block-size: var(--dialog-max-block-size, min(80dvb, 100%));
			max-inline-size: var(--dialog-max-inline-size, min(90vw, 70ch));
			overflow: var(--dialog-overflow, hidden);
			animation-timing-function: var(--ease-squish-3, cubic-bezier(0.5, -0.5, 0.1, 1.5));
			animation-duration: var(--duration, 0.5s);
			/* Local stand-ins for Open Props tokens. Inherited tokens still win. */
			--_dialog-duration: var(--duration, 0.5s);
			--_dialog-ease: var(--ease-3, cubic-bezier(0.25, 0, 0.3, 1));
			margin: auto; /* centers the dialog for bad browser user-agent stylesheets that default to top-left */
			padding: 0;
			position: fixed;
			inset: 0;
			translate: none; /* explicitly set to none to prevent utility classes in lower layers from overriding/competing with it.
			Users can still override this with utility classes if they want to. */

			@media (prefers-reduced-motion: no-preference) {
				transition-duration: var(--duration, 0.5s);
				transition-timing-function: var(--ease-3, cubic-bezier(0.25, 0, 0.3, 1));
				transition-property: opacity, display, overlay, left, right, top, bottom, width, height;
				transition-behavior: allow-discrete;
			}

			/** Future CSS */
			&,
			&::backdrop {
				transition:
					opacity 0.5s,
					display 0.5s allow-discrete,
					overlay 0.5s allow-discrete,
					backdrop-filter var(--duration, 0.5s);
			}

			&::backdrop {
				backdrop-filter: none;
				opacity: 0;
			}
			&.scale-out {
				animation: var(
						--animation-scale-down,
						dialog-scale-down var(--_dialog-duration) var(--_dialog-ease)
					)
					forwards;
			}

			/* `slide-out-to-*` names the edge the dialog leaves toward. */
			&.slide-out-to-left {
				animation: var(
						--animation-slide-out-left,
						dialog-slide-out-left var(--_dialog-duration) var(--_dialog-ease)
					)
					forwards;
			}
			&.slide-out-to-right {
				animation: var(
						--animation-slide-out-right,
						dialog-slide-out-right var(--_dialog-duration) var(--_dialog-ease)
					)
					forwards;
			}
			&.slide-out-to-top {
				animation: var(
						--animation-slide-out-up,
						dialog-slide-out-up var(--_dialog-duration) var(--_dialog-ease)
					)
					forwards;
			}
			&.slide-out-to-bottom {
				animation: var(
						--animation-slide-out-down,
						dialog-slide-out-down var(--_dialog-duration) var(--_dialog-ease)
					)
					forwards;
			}

			/** Full-screen mode */
			&[data-mode='full'] {
				&[data-blur][open]::backdrop {
					backdrop-filter: blur(var(--blur));
					opacity: 1;
				}
				@media (width < 768px) {
					margin-block-end: 0;
					border-end-end-radius: 0;
					border-end-start-radius: 0;
					/* Small screens always close downward, regardless of slide_out_to. */
					animation: var(
							--animation-slide-out-down,
							dialog-slide-out-down var(--_dialog-duration) var(--_dialog-ease)
						)
						forwards;
				}
			}

			&:not([open]) {
				pointer-events: none;
				opacity: 0;
				/* Hide elements within the dialog from interaction when it is not open */
				& * {
					transition: visibility var(--duration, 0.5s) ease;
					visibility: hidden;
				}
			}
			&[open] {
				display: grid;
				pointer-events: initial;
				/* `slide-in-from-*` names the edge the dialog enters from.
				   Open Props names the travel direction, so "from the left" is slide-in-right. */
				&.slide-in-from-left {
					animation: var(
							--animation-slide-in-right,
							dialog-slide-in-right var(--_dialog-duration) var(--_dialog-ease)
						)
						forwards;
				}
				&.slide-in-from-right {
					animation: var(
							--animation-slide-in-left,
							dialog-slide-in-left var(--_dialog-duration) var(--_dialog-ease)
						)
						forwards;
				}
				&.slide-in-from-top {
					animation: var(
							--animation-slide-in-down,
							dialog-slide-in-down var(--_dialog-duration) var(--_dialog-ease)
						)
						forwards;
				}
				&.slide-in-from-bottom {
					animation: var(
							--animation-slide-in-up,
							dialog-slide-in-up var(--_dialog-duration) var(--_dialog-ease)
						)
						forwards;
				}
			}
			/* &.scale{
				// scale: 0;
				// transition-property: scale, display, overlay;
				// transition-duration: var(--transition-duration, 500ms);
				// transition-timing-function: cubic-bezier(0.34, 0.61, 1, 0.8);
				// animation-duration: var(--transition-duration, 500ms);
				
				// &[open]{
					// animation-fill-mode: forwards;
					// animation-play-state: running;
					// scale: 1;
					// opacity: 1;
				// }
			// } */

			&::backdrop {
				background-color: hsla(0, 0%, 0%, 0.4);
				padding: 10rem;
			}
			& *:focus-visible {
				outline: red 1px solid !important;
			}
			& > form {
				display: grid;
				grid-template-rows: auto 1fr auto;
				align-items: start;
				max-block-size: 80vh;
				max-block-size: 80dvb;
				padding: var(--dialog-form-padding, 0.5rem);
			}

			/* Use the anchor positioning API to position the dialog relative to the button that opened it? */
			/* @supports (position-anchor: --dialog-button) {
				position-anchor: --dialog-button;
				interpolate-size: allow-keywords;

				@starting-style {
					&[open] {
						left: anchor(left);
						top: anchor(top);
						right: anchor(right);
						bottom: anchor(bottom);
						width: anchor-size(width);
						height: anchor-size(height);
					}
				}
				&:not([open]) {
					left: anchor(left);
					top: anchor(top);
					right: anchor(right);
					bottom: anchor(bottom);
					width: anchor-size(width);
					height: anchor-size(height);
				}
			} */
		}

		@media (prefers-color-scheme: dark) {
			.common-dialog {
				background: var(
					--dark-dialog-background,
					var(--dialog-background, var(--dark-background, var(--background, inherit)))
				);
				color: var(
					--dark-dialog-color,
					var(--dialog-color, var(--dark-color, var(--color, inherit)))
				);
			}
		}

		@keyframes dialog-scale-down {
			to {
				transform: scale(0.75);
			}
		}
		@keyframes dialog-slide-out-up {
			to {
				transform: translateY(-100%);
			}
		}
		@keyframes dialog-slide-out-down {
			to {
				transform: translateY(100%);
			}
		}
		@keyframes dialog-slide-out-right {
			to {
				transform: translateX(100%);
			}
		}
		@keyframes dialog-slide-out-left {
			to {
				transform: translateX(-100%);
			}
		}
		@keyframes dialog-slide-in-up {
			from {
				transform: translateY(100%);
			}
		}
		@keyframes dialog-slide-in-down {
			from {
				transform: translateY(-100%);
			}
		}
		@keyframes dialog-slide-in-right {
			from {
				transform: translateX(-100%);
			}
		}
		@keyframes dialog-slide-in-left {
			from {
				transform: translateX(100%);
			}
		}

		/** Scale in the modal when it opens with an elastic bounce. */
		@keyframes modal {
			0% {
				scale: 0;
				opacity: 0;
			}
			50% {
				scale: 0.75;
				opacity: 0.75;
			}
			75% {
				scale: 1.5;
				opacity: 0.9;
			}
			100% {
				scale: 1;
				opacity: 1;
			}
		}
	}
</style>
