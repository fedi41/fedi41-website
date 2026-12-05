<script>
    import ButtonBar from "./ButtonBar.svelte";
</script>

<div class="sidebar">
    <section>--^.^--</section>
    <hr />
    <hr />
    <section>
        <ButtonBar></ButtonBar>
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
        width: 95px;
        background-color: transparent;
        background-image: url("/assets/sidebarblue.png");
        border-right: 1px solid #111;

        display: flex;
        flex-direction: column;
        gap: 2px;
    }
    .sidebar section {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 0;
    }
</style>
