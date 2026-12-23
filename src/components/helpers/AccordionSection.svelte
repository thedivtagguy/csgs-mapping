<script>
  import { slide } from "svelte/transition";

  export let title = "";
  export let open = false;
  export let orientation = "horizontal"; // "horizontal" | "vertical"
  export let onToggle = () => {};
  export let lineColor = "#d1d5db"; // default gray-300

  $: isVertical = orientation === "vertical";
</script>

{#if !isVertical}
  <!-- Horizontal dropdown -->
  <div class="w-full">
    <button
      type="button"
      on:click={onToggle}
      aria-expanded={open}
      class="w-full text-left cursor-pointer focus:outline-none group"
    >
      <div class="w-full flex items-center justify-between gap-4 pb-2">
        <span class="text-xl font-light font-sans text-gray-700 sm:text-5xl sm:tracking-tight lg:text-3xl">
          {title}
        </span>
        <svg
          class="w-5 h-5 shrink-0 text-gray-500 transition-transform duration-200 {open
            ? 'rotate-180'
            : ''}"
          fill="none"
          stroke="currentColor"
          stroke-width="1.75"
          viewBox="0 0 24 24"
          aria-hidden="true"
        >
          <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
        </svg>
      </div>

      <!-- Thicker horizontal line directly under the subheading row -->
      <div
        class="thin-line-h"
        style:background-color={lineColor}
        aria-hidden="true"
      ></div>
    </button>

    {#if open}
      <div transition:slide={{ duration: 220 }} class="pt-4 pb-2">
        <slot />
      </div>
    {/if}
  </div>
{:else}
  <!-- Vertical accordion: header column on left, content expands horizontally to the right -->
  <div class="inline-flex items-stretch min-h-[260px]">
    <button
      type="button"
      on:click={onToggle}
      aria-expanded={open}
      class="flex items-stretch gap-2 py-3 px-2 text-gray-700 cursor-pointer focus:outline-none select-none"
    >
      <div class="flex flex-col items-center justify-between">
        <span
          class="vertical-heading text-lg font-light font-sans tracking-tight whitespace-nowrap"
        >
          {title}
        </span>

        <svg
          class="w-4 h-4 shrink-0 mt-3 text-gray-500 transition-transform duration-200 {open
            ? '-rotate-90'
            : 'rotate-90'}"
          fill="none"
          stroke="currentColor"
          stroke-width="1.75"
          viewBox="0 0 24 24"
          aria-hidden="true"
        >
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
        </svg>
      </div>

      <!-- Thicker vertical line beside the subheading column -->
      <div
        class="thin-line-v"
        style:background-color={lineColor}
        aria-hidden="true"
      ></div>
    </button>

    {#if open}
      <div
        transition:slide={{ axis: "x", duration: 220 }}
        class="px-5 py-3 max-w-md text-gray-500"
      >
        <slot />
      </div>
    {/if}
  </div>
{/if}

<style>
  .thin-line-h {
    width: 100%;
    height: 3px;
    background-color: #d1d5db; /* fallback */
  }

  .thin-line-v {
    width: 3px;
    align-self: stretch;
    background-color: #d1d5db; /* fallback */
  }

  .vertical-heading {
    writing-mode: vertical-rl;
    transform: rotate(180deg);
  }
</style>