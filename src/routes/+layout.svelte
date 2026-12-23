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
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link
        href="https://fonts.googleapis.com/css2?family=Hanalei+Fill&display=swap"
        rel="stylesheet"
    />
</svelte:head>

<Background />

<MainPage>
    {@render children()}
</MainPage>

<Sidebar />
