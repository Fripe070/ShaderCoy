<script lang="ts">
	import { appState } from "#lib/state.svelte.js";
	import { canUseLocalStorage } from "#lib/utils.svelte.js";
	import DropdownPicker, { type DropdownElement } from "./generic/DropdownPicker.svelte";
	import { THEMES, type ThemeElement } from "./ThemeLoader.svelte";

	let elements: ThemeElement[] = Object.entries(THEMES).map(([id, name]) => ({
		name,
		callback: () => {
			appState.persistent.theme = id;
			if (canUseLocalStorage()) {
				localStorage.setItem("theme", id);
			}
		},
		themeId: id,
	}));
</script>

{#snippet elementSnippet(element: DropdownElement)}
	<div
		class={[
			"flex h-full w-full flex-row items-center gap-1 px-1",
			"bg-background-primary text-foreground-primary hover:bg-background-selected",
			element.themeId === appState.persistent.theme ? "border-l-3 border-accent" : "",
		]}
		data-theme={/* Used for preview styling */ element.themeId}
	>
		<iconify-icon icon="material-symbols:style"></iconify-icon>
		<span>{element.name}</span>
	</div>
{/snippet}

<DropdownPicker
	label="Select App Theme"
	showLabel={false}
	icon="material-symbols:format-paint"
	{elements}
	{elementSnippet}
/>
