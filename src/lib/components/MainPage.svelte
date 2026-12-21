<script lang="ts">
    let { children } = $props();
</script>

<div class="content">
    {@render children()}
</div>

<style>
    .content {
        padding: 50px 150px;
    }
</style>
