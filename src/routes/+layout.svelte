<script lang="ts">
    import "../app.css";
    import favicon from "/assets/favicon.svg";
    import type { LayoutProps } from "./$types";
    import Background from "#lib/components/background/Background.svelte";
    import MainPage from "#lib/components/MainPage.svelte";
    import Sidebar from "#lib/components/sidebar/Sidebar.svelte";

    let { children }: LayoutProps = $props();
</script>

<svelte:head>
    <link rel="icon" href={favicon} />
</svelte:head>

<Background />

<MainPage>
    {@render children()}
</MainPage>

<Sidebar />
