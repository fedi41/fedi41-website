<script>
    let { name, link, gif } = $props();
</script>

<a href={link} target="_blank" class="badge">
    <img src={gif} alt={name} />
</a>
