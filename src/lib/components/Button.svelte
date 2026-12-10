<script>
    let { name, link, gif } = $props();
</script>

{#if link == "#"}
    <img class="button-img" src={gif} alt={name} />
{:else}
    <a href={link} target="_blank" class="badge">
        <img class="button-img" src={gif} alt={name} />
    </a>
{/if}

<style>
    .button-img {
        transition: 0.03s;
    }
    .button-img:hover {
        rotate: 5deg;
    }
</style>
