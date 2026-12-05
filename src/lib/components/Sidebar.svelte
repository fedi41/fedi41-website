<script>
    import BadgeBar from "./BadgeBar.svelte";
</script>

<div class="sidebar">
    <BadgeBar></BadgeBar>
</div>

<style>
    .sidebar {
        position: fixed;
        left: 0;
        top: 0;
        height: 100%;
        width: 88px;
        background-color: #eee;
        border-right: 1px solid #111;

        display: flex;
        flex-direction: column;
        gap: 2px;
    }
</style>
