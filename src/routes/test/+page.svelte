<script lang="ts">
    let isMobile = $state(false);

    $effect(() => {
        const query = window.matchMedia("(max-aspect-ratio: 1/1) ");

        console.log("Width:", window.innerWidth);
        console.log("Matches:", query.matches);

        const listener = (event: MediaQueryListEvent) => {
            console.log("Changed:", event.matches);
            isMobile = event.matches;
        };

        isMobile = query.matches;

        query.addEventListener("change", listener);

        return () => query.removeEventListener("change", listener);
    });
</script>

<p>enjoy the uselessnes of this page!</p>

{#if isMobile}
    <h1>
        Mobile
        layout--------------------------------------------------------------
    </h1>
{:else}
    <h1>
        Desktop
        layout===============================================================
    </h1>
{/if}
