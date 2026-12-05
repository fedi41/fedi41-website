<script>
    let { name, link, gif } = $props();
</script>

{#if link == "#"}
    <img src={gif} alt={name} />
{:else}
    <a href={link} target="_blank" class="badge">
        <img src={gif} alt={name} />
    </a>
{/if}
