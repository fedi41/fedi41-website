<script>
    import ButtonBar from "./ButtonBar.svelte";
</script>

<div class="sidebar">
    <div class="top">
        <section style="color: #5522ff;">--^.^--</section>
        <hr />
        <section>
            <ButtonBar></ButtonBar>
            <a href="/buttons" class="more-buttons-link">
                <img
                    class="rect88"
                    src="/assets/morebuttons.png"
                    alt="more buttons"
                />
            </a>
            <iframe
                src="//incr.easrng.net/badge?key=fedi41"
                style="background: url(//incr.easrng.net/bg.gif)"
                title="increment badge"
                width="88"
                height="31"
                frameborder="0"
            ></iframe>
            <script
                type="text/javascript"
                src="https://counter.websiteout.com/js/35/0/0/1"
            ></script>
            <hr />
            <div class="links">
                <a href="/">home</a>
                <a href="/about">about</a>
                <a href="/guestbook">guestbook</a>
                <a href="/links">links</a>
                <a href="/test">test</a>
            </div>
        </section>
    </div>
    <div class="bottom">
        <section>
            <img class="rect88 logo-bottom" src="/assets/logo.svg" alt="" />
        </section>
    </div>
</div>

<style>
    .links {
        font-size: 10px;
        font-weight: bold;
        text-align: center;
    }
    .links a {
        color: black;
    }
    .sidebar .bottom {
        margin-top: auto;
    }
    img.rect88 {
        width: 88px;
        height: 88px;
    }
    .logo-bottom {
        opacity: 0.5;
        transition: 0.3s;
    }
    .logo-bottom:hover {
        opacity: 1;
    }

    .sidebar {
        position: fixed;
        left: 0;
        top: 0;
        height: 100%;
        width: 88px;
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
        transition: 0.03s;
    }
    .more-buttons-link img:hover {
        content: url("/assets/morebuttons_color.png");
        rotate: -9deg;
    }
</style>
