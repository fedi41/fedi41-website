<script lang="ts">
    import "../app.css";
    import favicon from "/assets/favicon.svg";
    import type { LayoutProps } from "./$types";
    import Background from "#lib/components/background/Background.svelte";
    import Window from "#lib/components/Window.svelte";
    import BottomBar from "#lib/components/BottomBar.svelte";
    import Sidebar from "#lib/components/sidebar/Sidebar.svelte";

    let { children }: LayoutProps = $props();
</script>

<svelte:head>
    <link rel="icon" href={favicon} />
</svelte:head>

<Background />

<Window>
    {@render children()}
    <BottomBar />
</Window>

<Sidebar />
