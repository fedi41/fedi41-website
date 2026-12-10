<script>
    import Button from "../Button.svelte";
    const badges = [
        {
            name: "onio.club",
            link: "https://onio.club",
            image: "/buttons/oniobutton2.gif",
        },
        {
            name: "melonland forum",
            link: "https://forum.melonland.net/",
            image: "/buttons/melon.gif",
        },
        {
            name: "nightscape",
            link: "https://nightscape.xobyte.org/",
            image: "/buttons/nightscape.gif",
        },
        {
            name: "hackclub",
            link: "https://hackclub.com/",
            image: "/buttons/hackclub.png",
        },
        {
            name: "winbows",
            link: "https://winbows.neocities.org/",
            image: "/buttons/winbows-btn.png",
        },
        {
            name: "neovim",
            link: "#",
            image: "/buttons/neovim.gif",
        },
        {
            name: "fedi41",
            link: "https://fedi41.com/",
            image: "/buttons/fedi41.png",
        },
    ];
</script>

<div class="badges">
    {#each badges as badge}
        <Button name={badge.name} link={badge.link} gif={badge.image}></Button>
    {/each}
</div>

<style>
    .badges {
        display: flex;
        flex-direction: column;
        align-items: center;
    }

    .badges a {
        margin: 0;
        padding: 0;
    }
    .badges img {
        width: 88px;
        height: 31px;
        margin: 0;
        padding: 0;
        object-fit: contain;
        image-rendering: pixelated;
    }
</style>
