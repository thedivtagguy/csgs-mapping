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
/* Background container */

.blob-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  overflow: visible;
  pointer-events: none;
}
.goo-layer {
  position: absolute;
  inset: 0;
  filter: url("#goo");
}

/* Blob styling */

.blob {
  position: absolute;
  will-change: transform, border-radius;

  background: radial-gradient(
    circle,
    #fcbac199 0%,
    #fadcf899 100%
  );

  border-radius: 42% 58% 63% 37% / 45% 42% 58% 55%;
}

/* Blob 1 — bottom left */

.blob1 {
  width: 25vw;
  height: 25vw;
  left: 5%;
  top: 65%;

  animation:
    move1 19s ease-in-out infinite,
    morph1 11s ease-in-out infinite;
}

/* Blob 2 — top left */

.blob2 {
  width: 18vw;
  height: 18vw;
  left: 12%;
  top: 8%;

  animation:
    move2 18s ease-in-out infinite,
    morph2 13s ease-in-out infinite;
}

/* Blob 3 — right centre */

.blob3 {
  width: 22vw;
  height: 22vw;
  left: 72%;
  top: 30%;

  animation:
    move3 23s ease-in-out infinite,
    morph3 9s ease-in-out infinite;
}

/* Blob 4 — top right */

.blob4 {
  width: 15vw;
  height: 15vw;
  left: 82%;
  top: 5%;

  animation:
    move4 20s ease-in-out infinite,
    morph1 12s ease-in-out infinite reverse;
}

/* Blob 5 — left centre */

.blob5 {
  width: 24vw;
  height: 24vw;
  left: -12%;
  top: 35%;

  animation:
    move5 26s ease-in-out infinite,
    morph2 10s ease-in-out infinite reverse;
}

/* Blob 6 — bottom centre */

.blob6 {
  width: 20vw;
  height: 20vw;
  left: 42%;
  top: 78%;

  animation:
    move6 22s ease-in-out infinite,
    morph3 14s ease-in-out infinite reverse;
}

/* Movement animations */

@keyframes move1 {
  0%, 100% {
    transform: translate(0, 0);
  }
  50% {
    transform: translate(42vw, -35vh);
  }
}

@keyframes move2 {
  0%, 100% {
    transform: translate(0, 0);
  }
  50% {
    transform: translate(35vw, 32vh);
  }
}

@keyframes move3 {
  0%, 100% {
    transform: translate(0, 0);
  }
  50% {
    transform: translate(-38vw, -28vh);
  }
}

@keyframes move4 {
  0%, 100% {
    transform: translate(0, 0);
  }
  50% {
    transform: translate(-32vw, 35vh);
  }
}

@keyframes move5 {
  0%, 100% {
    transform: translate(0, 0);
  }
  50% {
    transform: translate(38vw, -25vh);
  }
}

@keyframes move6 {
  0%, 100% {
    transform: translate(0, 0);
  }
  50% {
    transform: translate(-20vw, -38vh);
  }
}

/* Organic shape morphing */

@keyframes morph1 {
  0%, 100% {
    border-radius: 42% 58% 63% 37% / 45% 42% 58% 55%;
  }

  25% {
    border-radius: 58% 42% 38% 62% / 55% 60% 40% 45%;
  }

  50% {
    border-radius: 35% 65% 55% 45% / 40% 35% 65% 60%;
  }

  75% {
    border-radius: 60% 40% 45% 55% / 60% 45% 55% 40%;
  }
}

@keyframes morph2 {
  0%, 100% {
    border-radius: 60% 40% 45% 55% / 55% 35% 65% 45%;
  }

  25% {
    border-radius: 38% 62% 58% 42% / 42% 60% 40% 58%;
  }

  50% {
    border-radius: 65% 35% 40% 60% / 50% 55% 45% 50%;
  }

  75% {
    border-radius: 45% 55% 65% 35% / 62% 40% 60% 38%;
  }
}

@keyframes morph3 {
  0%, 100% {
    border-radius: 35% 65% 55% 45% / 40% 35% 65% 60%;
  }

  25% {
    border-radius: 55% 45% 35% 65% / 60% 50% 50% 40%;
  }

  50% {
    border-radius: 45% 55% 65% 35% / 35% 65% 35% 65%;
  }

  75% {
    border-radius: 65% 35% 45% 55% / 55% 40% 60% 45%;
  }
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