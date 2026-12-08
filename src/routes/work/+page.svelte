<script lang="ts">
	import { blur } from 'svelte/transition';
	import ProjectBlurb from '#lib/components/ProjectBlurb.svelte';
</script>

{#snippet hbar()}
	<hr class="border-secondary/60 mt-2 mb-8" />
{/snippet}


<div class="prose absolute flex w-full max-w-full flex-col" transition:blur>
	<div class="flex flex-col">
        <p>
            Where I've worked and what I've done. A digital resume of sorts.
        </p>

        <ProjectBlurb title="">
            {#snippet col1()}
                Beep
            {/snippet}
        </ProjectBlurb>
    </div>
</div>