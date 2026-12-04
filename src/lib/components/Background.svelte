<div class="background">
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
    <div class="strip"></div>
</div>

<style>
    .background {
        background-color: #eee;
        position: fixed;
        inset: 0;
        display: flex;
        flex-direction: column;
        overflow: hidden;
        pointer-events: none;
        z-index: -1;
    }

    .strip {
        height: 60px;
        flex-shrink: 0;

        background-image: url("../assets/bg-logo.svg");
        background-repeat: repeat-x;
        background-size: 360px 60px;
    }

    .strip:nth-child(odd) {
        animation: slide-left 30s linear infinite;
    }

    .strip:nth-child(even) {
        animation: slide-right 30s linear infinite;
    }

    @keyframes slide-left {
        to {
            background-position-x: -360px;
        }
    }

    @keyframes slide-right {
        to {
            background-position-x: 360px;
        }
    }
</style>
