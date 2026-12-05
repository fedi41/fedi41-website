<script>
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
    ];
</script>

<div class="badges">
    {#each badges as badge}
        <a href={badge.link} target="_blank">
            <img src={badge.image} alt={badge.name} />
        </a>
    {/each}
</div>

<style>
    .badges {
        display: flex;
        flex-direction: column;
        gap: 4px;
        align-items: center;
    }

    .badges img {
        width: 88px;
        height: 31px;
        object-fit: contain;
        image-rendering: pixelated;
    }
</style>
