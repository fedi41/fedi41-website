<script>
    import { onMount } from "svelte";

    let time = $state(new Date());

    // these automatically update when `time`
    // changes, because of the $derived
    let month = $derived(time.getMonth());
    let day = $derived(time.getDate());
    let year = $derived(time.getFullYear());
    let hours = $derived(time.getHours());
    let minutes = $derived(time.getMinutes());
    let seconds = $derived(time.getSeconds());

    let banner = $derived("the best way to predict the future is to create it");

    onMount(() => {
        const interval = setInterval(() => {
            time = new Date();
        }, 1000);

        return () => {
            clearInterval(interval);
        };
    });
</script>

<div class="bottom-bar">
    <div class="links">
        <span>[fedi41.com]</span>
        <a href="/">0:home</a>
        <a href="/about">1:about</a>
        <a href="/guest book">2:guest book</a>
        <a href="/links">3:links</a>
        <a href="/test">4:test</a>
    </div>

    <div class="time">
        <span>{hours}:{minutes}</span>
        <span>{day}-{month}-{year}</span>
    </div>
</div>

<style>
    .bottom-bar {
        background-color: green;
        color: black;

        width: 100%;
        position: fixed;

        display: flex;
        flex: row;
        justify-content: space-between;

        padding: 10px 10px;

        bottom: 0;
        left: 0;
    }
    .bottom-bar * {
        margin: 0px 2px;
    }
    .bottom-bar a {
        color: black;
        text-decoration: none;
    }
    .bottom-bar > div {
        line-height: 20px;
    }

    .links {
        display: box;
    }
</style>
