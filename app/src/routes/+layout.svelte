<script lang="ts">
    import { onMount } from 'svelte';
    import type { Snippet } from 'svelte';

    let { children }: { children: Snippet } = $props();

    onMount(() => {
        const saved = localStorage.getItem('font-choice');
        if (saved) {
            document.documentElement.style.setProperty('--body-font', saved);
        }
    });
</script>

{@render children()}
