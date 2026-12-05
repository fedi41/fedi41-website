<script>
    import BadgeBar from "./BadgeBar.svelte";
</script>

<div class="sidebar">
    <section style="color:white;">clicky stuff</section>
    <section>
        <BadgeBar></BadgeBar>
        <iframe
            src="//incr.easrng.net/badge?key=fedi41"
            style="background: url(//incr.easrng.net/bg.gif)"
            title="increment badge"
            width="88"
            height="31"
            frameborder="0"
        ></iframe>
    </section>
</div>

<style>
    .sidebar {
        position: fixed;
        left: 0;
        top: 0;
        height: 100%;
        width: 89px;
        background-color: #eee;
        background-image: url("/assets/sidebarblue.png");
        border-right: 1px solid #111;

        display: flex;
        flex-direction: column;
        gap: 2px;
    }
    .sidebar section {
        border-bottom: 1px solid #111;
        border-top: 1px solid #111;
        display: flex;
        flex-direction: column;
        gap: 0;
    }
</style>
