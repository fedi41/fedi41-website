<script>
    let { children } = $props();

    let x = $state(0);
    let y = $state(0);

    let dragging = false;
    let startX = 0;
    let startY = 0;

    function startDrag(event) {
        dragging = true;

        startX = event.clientX - x;
        startY = event.clientY - y;

        event.currentTarget.setPointerCapture(event.pointerId);
    }

    function drag(event) {
        if (!dragging) return;

        x = event.clientX - startX;
        y = event.clientY - startY;
    }

    function stopDrag() {
        dragging = false;
    }
</script>

<div class="window" style:transform="translate({x}px, {y}px)">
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

        width: 800px;
        height: 600px;

        background: #eee;
        border: 1px solid #333;
        overflow: hidden;
    }

    .titlebar {
        height: 40px;
        padding: 0 15px;

        display: flex;
        align-items: center;
        justify-content: space-between;

        background: #eee;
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
