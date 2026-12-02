
<div class="blob-bg">
  <div class="goo-layer">
    <div class="blob blob1"></div>
    <div class="blob blob2"></div>
    <div class="blob blob3"></div>
    <div class="blob blob4"></div>
    <div class="blob blob5"></div>
    <div class="blob blob6"></div>
  </div>
</div>

<svg xmlns="http://www.w3.org/2000/svg" class="filter-svg">
  <defs>
    <filter id="goo">
      <feGaussianBlur
        in="SourceGraphic"
        stdDeviation="24"
        result="blur"
      />
      <feColorMatrix
        in="blur"
        mode="matrix"
        values="
          1 0 0 0 0
          0 1 0 0 0
          0 0 1 0 0
          0 0 0 34 -10"
        result="goo"
      />
      <feBlend in="SourceGraphic" in2="goo" />
    </filter>
  </defs>
</svg>

<style>
.blob-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  pointer-events: none;
}

.goo-layer {
  position: absolute;
  inset: 0;
  filter: url("#goo");
}

.blob {
  position: absolute;
  border-radius: 50%;
  will-change: transform;

  /* Coral centre, green middle, yellow edge */
  background: radial-gradient(
    circle,
    #F67C8799 0%,
    /* #F3BEF1 14%,
    #F1EFE2 25%,
    #F1EFE2 35%, */
    #F3BEF199 100%
  );
}
/* Blob 1 — bottom left */
.blob1 {
  width: 25vw;
  height: 25vw;
  left: 5%;
  top: 65%;
  animation: move1 19s ease-in-out infinite;
}

/* Blob 2 — top left */
.blob2 {
  width: 18vw;
  height: 18vw;
  left: 12%;
  top: 8%;
  animation: move2 18s ease-in-out infinite;
}

/* Blob 3 — right centre */
.blob3 {
  width: 22vw;
  height: 22vw;
  left: 72%;
  top: 30%;
  animation: move3 23s ease-in-out infinite;
}

/* Blob 4 — top right */
.blob4 {
  width: 15vw;
  height: 15vw;
  left: 82%;
  top: 5%;
  animation: move4 20s ease-in-out infinite;
}

/* Blob 5 — left centre */
.blob5 {
  width: 24vw;
  height: 24vw;
  left: -12%;
  top: 35%;
  animation: move5 26s ease-in-out infinite;
}

/* Animations */
@keyframes move1 {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(42vw, -35vh); }
}

@keyframes move2 {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(35vw, 32vh); }
}

@keyframes move3 {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(-38vw, -28vh); }
}

@keyframes move4 {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(-32vw, 35vh); }
}

@keyframes move5 {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(38vw, -25vh); }
}


/* Hidden SVG filter */

.filter-svg {
  position: absolute;
  width: 0;
  height: 0;
}

/* Accessibility */

@media (prefers-reduced-motion: reduce) {
  .blob {
    animation: none;
  }
}
</style>
