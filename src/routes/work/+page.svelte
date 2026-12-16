<script lang="ts">
	import { blur } from 'svelte/transition';
	import ProjectBlurb from '#lib/components/ProjectBlurb.svelte';
    import ColorTitle from '#lib/components/ColorTitle.svelte';
    import ExperienceBlurb from '#lib/components/ExperienceBlurb.svelte';
	import { render } from 'svelte/server';
</script>

{#snippet hbar()}
	<hr class="border-secondary/60 mt-2 mb-8" />
{/snippet}


<div class="prose absolute flex w-full max-w-full flex-col" transition:blur>
	<div class="flex flex-col">
        <ColorTitle title="my work" />
        <p>
            Where I've worked and what I've done. A digital resume of sorts.
        </p>

        {@render hbar()}
        
        <ExperienceBlurb title="Strider Technologies" role="Senior Software Engineer" years={1}>
            Did things
        </ExperienceBlurb>
        
        <ExperienceBlurb title="Kevala Analytics" role="Senior Fullstack Engineer" years={3}>
            Did stuff!
        </ExperienceBlurb>

        <ExperienceBlurb title="Mapbox" role="Senior Software Engineer" years={6}>
            Did Very Cool Stuff!
        </ExperienceBlurb>
        
        <ExperienceBlurb title="MyFarms" role="Software Engineer" years={4}>
            DID something!
        </ExperienceBlurb>
    </div>
</div>