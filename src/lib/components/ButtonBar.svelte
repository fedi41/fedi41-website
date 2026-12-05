<script>
    import Button from "./Button.svelte";
    const badges = [
        {
            name: "onio.club",
            link: "https://onio.club",
            image: "https://onio.club/buttons/oniobutton2.gif",
        },
        {
            name: "melonland forum",
            link: "https://forum.melonland.net/",
            image: "/assets/buttons/melon.gif",
        },
        {
            name: "nightscape",
            link: "https://nightscape.xobyte.org/",
            image: "https://nightscape.xobyte.org/buttons/nightscape.gif",
        },
        {
            name: "neovim",
            link: "#",
            image: "/assets/buttons/neovim.gif",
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
