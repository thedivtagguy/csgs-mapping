<script>
  import { onMount } from "svelte";
  import AccordionSection from "../helpers/AccordionSection.svelte";
  import ModalOpen from "../modal/ModalOpen.svelte";
  import judgements from "$data/indices/judgements.csv.json";

  let modal;
  let innerWidth = 1024;
  let openEraIndex = 0; // "Post 2020" open by default
  let selectedKeyword = "All keywords";
  let mounted = false;

  onMount(() => {
    mounted = true;
  });

  $: eraOrientation = innerWidth >= 768 ? "vertical" : "horizontal";

  function toggleEra(index) {
    openEraIndex = openEraIndex === index ? null : index;
  }

  // Keep the raw object intact for ModalOpen, plus parsed numericYear for grouping
  const rawEntries = Array.isArray(judgements) ? judgements : Object.values(judgements);

  const allJudgements = rawEntries
    .map((d, originalIndex) => ({
      ...d,
      raw: d,
      originalIndex,
      numericYear: parseInt(String(d.year).match(/\d{4}/)?.[0] || "0", 10)
    }))
    // Most recent judgement first, going backwards
    .sort((a, b) => b.numericYear - a.numericYear);

  // Build unique keyword list matching Judgements copy.svelte
  const keywords = [
    "All keywords",
    ...new Set(allJudgements.map((d) => d.keyword?.trim()).filter(Boolean))
  ];

  const modalContent = {
    label: "court",
    title: "judgement",
    year: "year",
    asset: "asset",
    link: "link"
  };

  const eras = [
    { title: "Post 2020", minYear: 2020, maxYear: 9999 },
    { title: "2010–2019", minYear: 2010, maxYear: 2019 },
    { title: "2000–2009", minYear: 2000, maxYear: 2009 },
    { title: "1990–1999", minYear: 1990, maxYear: 1999 },
    { title: "1980–1989", minYear: 1980, maxYear: 1989 },
    { title: "1970–1979", minYear: 1970, maxYear: 1979 },
    { title: "1960–1969", minYear: 1960, maxYear: 1969 }
  ];

  // Reactively compute items and keyword match counts for EVERY decade
  $: erasWithJudgements = eras.map((era) => {
    const items = allJudgements.filter(
      (j) => j.numericYear >= era.minYear && j.numericYear <= era.maxYear
    );
    const matchingCount =
      selectedKeyword === "All keywords"
        ? items.length
        : items.filter((j) => j.keyword?.trim() === selectedKeyword).length;

    return {
      ...era,
      items,
      matchingCount
    };
  });

  function handleNodeClick(item) {
    if (!modal) return;
    modal.handleOpen(item.raw, modalContent);
  }
</script>

<svelte:window bind:innerWidth />

<ModalOpen bind:this={modal} />

<section class="px-6 py-20">
  <div class="heading flex flex-col md:flex-row md:items-end justify-between px-4 md:px-10 gap-4">
    <div>
      <h1 class="text-4xl uppercase font-bold">Afterlife of the Law</h1>
      <p class="text-gray-700 py-6 text-sm font-medium max-w-3xl">
        This section of the archive examines gender and sexuality related laws and their impact on lived realities. We do this through a mapped timeline of judgements and our podcast series “The Sexual Justice Project”.
      </p>
    </div>

    <!-- Keyword filter -->
    <div class="pb-6 shrink-0 flex items-center gap-3">
      {#if selectedKeyword !== "All keywords"}
        <button
          type="button"
          on:click={() => (selectedKeyword = "All keywords")}
          class="text-xs text-gray-500 underline hover:text-gray-800 cursor-pointer"
        >
          Reset
        </button>
      {/if}
      <select
        bind:value={selectedKeyword}
        class="px-3 py-2 text-sm font-medium text-gray-800 bg-transparent border border-gray-300 capitalize cursor-pointer focus:outline-none"
      >
        {#each keywords as kw}
          <option value={kw}>{kw}</option>
        {/each}
      </select>
    </div>
  </div>

  <div class="era-accordions px-2 md:px-4 flex flex-col md:flex-row gap-4 md:gap-1 w-full">
    {#each erasWithJudgements as era, i}
      {@const hasKeywordMatch =
        selectedKeyword !== "All keywords" && era.matchingCount > 0}
      {@const isDimmedDecade =
        selectedKeyword !== "All keywords" && era.matchingCount === 0}

      <div
        class="era-wrapper transition-opacity duration-200 {isDimmedDecade
          ? 'opacity-25'
          : 'opacity-100'}"
        data-has-match={hasKeywordMatch}
      >
        <AccordionSection
          title={selectedKeyword !== "All keywords"
            ? `${era.title} (${era.matchingCount})`
            : era.title}
          orientation={eraOrientation}
          open={openEraIndex === i}
          onToggle={() => toggleEra(i)}
        >
          <div class="w-full h-full flex flex-col justify-between py-2 overflow-hidden">
            <!-- Top metadata bar -->
            <div class="flex items-center justify-between text-xs uppercase tracking-wider text-gray-500">
              <span>{era.title}</span>
              <span>
                {#if selectedKeyword !== "All keywords"}
                  {era.matchingCount} of {era.items.length} matching
                {:else}
                  {era.items.length} {era.items.length === 1 ? "Judgement" : "Judgements"}
                {/if}
              </span>
            </div>

            {#if era.items.length === 0}
              <div class="flex-1 flex items-center justify-center text-sm text-gray-400">
                No judgements recorded in this period.
              </div>
            {:else}
              <!-- Desktop: Full-fit straight-line timeline (no horizontal scroll) -->
              <div class="hidden md:block relative w-full flex-1 my-4">
                <!-- Center straight horizontal axis line -->
                <div
                  class="absolute left-4 right-4 top-1/2 -translate-y-1/2 h-[1px] bg-gray-400 transition-opacity duration-200 {selectedKeyword !==
                  'All keywords'
                    ? 'opacity-20'
                    : 'opacity-100'}"
                  aria-hidden="true"
                ></div>

                {#each era.items as item, idx}
                  {@const isMatch =
                    selectedKeyword === "All keywords" ||
                    item.keyword?.trim() === selectedKeyword}
                  {@const isAbove = idx % 2 === 0}
                  <!-- 3 wider-spaced stem lengths above and below the axis -->
                  {@const stemHeights = [75, 165, 255]}
                  {@const tier = Math.floor(idx / 2) % 3}
                  {@const stemHeight = stemHeights[tier]}
                  {@const leftPercent = ((idx + 0.5) / era.items.length) * 100}

                  <div
                    style:left="{leftPercent}%"
                    class="absolute top-1/2 -translate-x-1/2 transition-opacity duration-200 {isMatch
                      ? 'z-10 hover:z-30'
                      : 'pointer-events-none z-0'}"
                  >
                    <!-- Vertical stem linking the straight axis line to the center of the button -->
                    <div
                      style:height="{stemHeight}px"
                      class="w-[1px] bg-gray-400 mx-auto transition-opacity duration-200 {isAbove
                        ? '-translate-y-full'
                        : 'translate-y-0'} {selectedKeyword !== 'All keywords'
                        ? 'opacity-15'
                        : 'opacity-100'}"
                      aria-hidden="true"
                    ></div>

                    <!-- Button centered directly over the end of the vertical stem, text on top -->
                    <button
                      type="button"
                      on:click={() => handleNodeClick(item)}
                      disabled={!isMatch}
                      style:top="{isAbove ? -stemHeight : stemHeight}px"
                      class="group absolute left-1/2 -translate-x-1/2 -translate-y-1/2 z-10 flex flex-col items-center w-28 lg:w-32 p-1 text-center cursor-pointer focus:outline-none transition-opacity duration-200 {isMatch
                        ? 'opacity-100'
                        : 'opacity-15'}"
                    >
                      <div class="flex flex-col items-center transition-transform duration-200 group-hover:scale-105">
                        <span class="text-[10px] font-semibold text-gray-800 leading-tight">
                          {item.year}
                        </span>
                        <span class="text-[10px] leading-tight text-gray-700 line-clamp-2 mb-1">
                          {item.judgement}
                        </span>
                        {#if mounted && item.asset}
                          <img
                            src={item.asset}
                            alt={item.judgement}
                            class="w-8 h-8 object-contain group-hover:drop-shadow"
                          />
                        {/if}
                      </div>
                    </button>
                  </div>
                {/each}
              </div>

              <!-- Mobile: Vertical timeline list -->
              <div class="md:hidden relative pl-6 py-2 space-y-4">
                <div
                  class="absolute left-2 top-2 bottom-2 w-[1px] bg-gray-400 transition-opacity duration-200 {selectedKeyword !==
                  'All keywords'
                    ? 'opacity-20'
                    : 'opacity-100'}"
                ></div>
                {#each era.items as item}
                  {@const isMatch =
                    selectedKeyword === "All keywords" ||
                    item.keyword?.trim() === selectedKeyword}
                  <button
                    type="button"
                    on:click={() => handleNodeClick(item)}
                    disabled={!isMatch}
                    class="relative flex items-center gap-3 text-left w-full transition-opacity duration-200 {isMatch
                      ? 'opacity-100'
                      : 'opacity-15 pointer-events-none'}"
                  >
                    <!-- Horizontal stem fading with keyword filter -->
                    <span
                      class="absolute -left-4 w-4 h-[1px] bg-gray-400 transition-opacity duration-200 {selectedKeyword !==
                      'All keywords'
                        ? 'opacity-15'
                        : 'opacity-100'}"
                    ></span>
                    {#if mounted && item.asset}
                      <img
                        src={item.asset}
                        alt={item.judgement}
                        class="relative z-10 w-8 h-8 object-contain shrink-0"
                      />
                    {/if}
                    <div>
                      <div class="text-xs font-semibold text-gray-800">{item.year}</div>
                      <div class="text-xs text-gray-700">{item.judgement}</div>
                    </div>
                  </button>
                {/each}
              </div>
            {/if}
          </div>
        </AccordionSection>
      </div>
    {/each}
  </div>
</section>

<style>
  @media (min-width: 768px) {
    .era-accordions .era-wrapper {
      display: flex;
      flex-shrink: 0;
    }

    .era-accordions .era-wrapper:has(button[aria-expanded="true"]) {
      flex: 1 1 0%;
      min-width: 0;
    }

    .era-accordions :global(.era-wrapper > div) {
      height: 82vh;
      min-height: 680px;
      width: 100%;
    }

    /* Compress closed tab buttons to free up maximum width for the open panel */
    .era-accordions :global(.era-wrapper > div > button[aria-expanded="false"]) {
      padding-left: 0.25rem;
      padding-right: 0.25rem;
      gap: 0.25rem;
    }

    /* Slightly tighten the open panel's header button & content horizontal padding */
    .era-accordions :global(.era-wrapper > div > button[aria-expanded="true"]) {
      padding-left: 0.35rem;
      padding-right: 0.35rem;
      gap: 0.35rem;
    }

    .era-accordions :global(.era-wrapper > div > div) {
      max-width: none;
      width: 100%;
      padding-left: 0.75rem;
      padding-right: 0.75rem;
    }

    /* Slightly slim down vertical heading text on closed tabs if needed */
    .era-accordions :global(.era-wrapper > div > button[aria-expanded="false"] span) {
      font-size: 0.9rem;
    }

    /* Highlight decade tab heading when it contains matches for the active keyword */
    .era-accordions .era-wrapper[data-has-match="true"] :global(> div > button span) {
      font-weight: 600;
      color: #111827;
    }

    /* Closed state: point right */
    .era-accordions :global(.era-wrapper > div > button[aria-expanded="false"] svg) {
      transform: rotate(0deg);
    }

    /* Open state: point left */
    .era-accordions :global(.era-wrapper > div > button[aria-expanded="true"] svg) {
      transform: rotate(180deg);
    }
  }
</style>