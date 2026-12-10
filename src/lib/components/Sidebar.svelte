<script>
    import ButtonBar from "./sidebar/ButtonBar.svelte";
</script>

<div class="sidebar">
    <section style="color: #5522ff;">--^.^--</section>
    <hr />
    <hr />
    <section>
        <p>My favorite Sites!</p>
        <ButtonBar></ButtonBar>
        <a href="/buttons" class="more-buttons-link">
            <img src="/assets/morebuttons.png" alt="more buttons" />
        </a>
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
        width: 100px;
        background-color: transparent;
        background-image: url("/assets/sidebarblue.png");
        border-right: 1px solid #111;

        display: flex;
        flex-direction: column;
        gap: 2px;
    }
    .sidebar p {
        font-size: 13px;
        text-align: center;
        color: aliceblue;
    }
    .sidebar hr {
        width: 100%;
        color: aliceblue;
    }
    .sidebar section {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 0;
    }
    .more-buttons-link img {
        content: url("/assets/morebuttons.png");
    }
    .more-buttons-link img:hover {
        content: url("/assets/morebuttons_color.png");
        rotate: 9deg;
    }
</style>
