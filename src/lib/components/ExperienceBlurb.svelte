<script lang="ts">
	import { darkMode } from '#lib/stores';
	import type { Snippet } from 'svelte';
	
	interface Props {
		title: string;
        role?: string;
		years: number;
        children?: Snippet;
	}
	let { title, years, children, role }: Props = $props();

</script>

<div class="mb-6">
    <div class="flex items-center justify-between">
        <div>
            <strong class="text-xl underline decoration-secondary">{title}</strong>{role ? "," : ""}
            <span>{role}</span>
        </div>
        <div><em>{years} {years > 1 ? "years" : "year"}</em></div>
    </div>

    <div class="mx-6">
        {@render children?.()}
    </div>
</div>