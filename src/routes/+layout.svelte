<script lang="ts">
    import "../app.css";
    import favicon from "/assets/favicon.svg";
    import type { LayoutProps } from "./$types";
    import Background from "#lib/components/Background.svelte";
    import Window from "#lib/components/Window.svelte";
    import BottomBar from "#lib/components/BottomBar.svelte";
    import Sidebar from "#lib/components/Sidebar.svelte";
    import TrashBin from "#lib/components/TrashBin.svelte";
    import Heading from "#lib/components/Heading.svelte";

    let { children }: LayoutProps = $props();
</script>

<svelte:head>
    <link rel="icon" href={favicon} />
</svelte:head>

<Background />

<Heading></Heading>

<Window>
    {@render children()}
    <BottomBar />
</Window>

<Sidebar />
