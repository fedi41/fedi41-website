<script>
    import { windowState } from "#lib/windowState.svelte.js";

    let { children } = $props();

    let dragging = false;
    let startX = 0;
    let startY = 0;

    function startDrag(event) {
        dragging = true;

        startX = event.clientX - windowState.x;
        startY = event.clientY - windowState.y;

        event.currentTarget.setPointerCapture(event.pointerId);
    }

    function drag(event) {
        if (!dragging) return;

        windowState.x = event.clientX - startX;
        windowState.y = event.clientY - startY;
    }

    function stopDrag() {
        dragging = false;

        localStorage.setItem(
            "window-position",
            JSON.stringify({
                x: windowState.x,
                y: windowState.y,
            }),
        );
    }
</script>

<div
    class="window"
    style:transform="translate(calc(-50% + {windowState.x}px), calc(-50% + {windowState.y}px))"
>
    <div
        class="titlebar"
        onpointerdown={startDrag}
        onpointermove={drag}
        onpointerup={stopDrag}
        onpointercancel={stopDrag}
    ></div>

    <div class="content">
        {@render children()}
    </div>
</div>

<style>
    .window {
        position: fixed;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);

        width: 900px;
        height: 600px;

        background: #eee;
        border: 1px solid #333;
        overflow: hidden;
        box-shadow: 13px 13px 10px 10px #00000055;
    }

    .titlebar {
        height: 40px;
        padding: 0 15px;

        display: flex;
        align-items: center;
        justify-content: space-between;

        background: #eee;
        background-image: url("/assets/schlange.png");
        border-bottom: 1px solid #333;
        cursor: grab;
        user-select: none;
        touch-action: none;
    }

    .titlebar:active {
        cursor: grabbing;
    }

    .content {
        padding: 30px;
        height: calc(100% - 40px);
        overflow: auto;
    }
</style>
