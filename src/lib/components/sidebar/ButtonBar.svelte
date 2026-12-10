<script>
    import Button from "../Button.svelte";
    const buttons = [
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
    ];
</script>

<div class="buttons">
    {#each buttons as button}
        <Button name={button.name} link={button.link} gif={button.image}
        ></Button>
    {/each}
</div>

<style>
    .buttons {
        display: flex;
        flex-direction: column;
        align-items: center;
    }

    .buttons a {
        margin: 0;
        padding: 0;
    }
    .buttons img {
        width: 88px;
        height: 31px;
        margin: 0;
        padding: 0;
        object-fit: contain;
        image-rendering: pixelated;
    }
</style>
