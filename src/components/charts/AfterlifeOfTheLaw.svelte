<script>
  import { onMount } from "svelte";
  import AccordionSection from "../helpers/AccordionSection.svelte";
  import ModalOpen from "../modal/ModalOpen.svelte";
  import judgements from "$data/indices/judgements.csv.json";

  let modal;
  let innerWidth = 1024;
  let openEraIndex = 0; // "Post 2010" open by default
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
    .sort((a, b) => a.numericYear - b.numericYear);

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
    { title: "Post 2010", minYear: 2010, maxYear: 9999 },
    { title: "2000–2009", minYear: 2000, maxYear: 2009 },
    { title: "1991–1999", minYear: 1991, maxYear: 1999 },
    { title: "1981–1990", minYear: 1981, maxYear: 1990 },
    { title: "1971–1980", minYear: 1971, maxYear: 1980 },
    { title: "1961–1970", minYear: 1961, maxYear: 1970 },
    { title: "1951–1960", minYear: 1951, maxYear: 1960 }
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
    // Pass the original data object (D3 v6+ passes datum as 2nd arg `i` in `function(event, d)`)
    modal.handleOpen(item.raw, modalContent);
  }
</script>

<svelte:window bind:innerWidth />

<ModalOpen bind:this={modal} />

<section class="px-6 py-16">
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

  <div class="era-accordions px-4 md:px-10 flex flex-col md:flex-row gap-4 w-full">
    {#each erasWithJudgements as era, i}
      {@const hasKeywordMatch =
        selectedKeyword !== "All keywords" && era.matchingCount > 0}
      {@const isDimmedDecade =
        selectedKeyword !== "All keywords" && era.matchingCount === 0}

      <div
        class="era-wrapper transition-opacity duration-200 {isDimmedDecade
          ? 'opacity-40'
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
                  class="absolute left-4 right-4 top-1/2 -translate-y-1/2 h-[1px] bg-gray-400"
                  aria-hidden="true"
                ></div>

                {#each era.items as item, idx}
                  {@const isMatch =
                    selectedKeyword === "All keywords" ||
                    item.keyword?.trim() === selectedKeyword}
                  {@const isAbove = idx % 2 === 0}
                  <!-- Stagger stem heights across 2 tiers above and 2 tiers below so dense decades never overlap -->
                  {@const isOuterTier = Math.floor(idx / 2) % 2 === 1}
                  {@const stemHeight = isOuterTier ? 76 : 30}
                  {@const leftPercent = ((idx + 0.5) / era.items.length) * 100}

                  <div
                    style:left="{leftPercent}%"
                    class="absolute top-1/2 -translate-x-1/2 transition-opacity duration-200 {isMatch
                      ? 'opacity-100 z-10 hover:z-30'
                      : 'opacity-15 pointer-events-none z-0'}"
                  >
                    <!-- Vertical stem linking the straight axis line to the node -->
                    <div
                      style:height="{stemHeight}px"
                      class="w-[1px] bg-gray-400 mx-auto {isAbove
                        ? '-translate-y-full'
                        : 'translate-y-0'}"
                      aria-hidden="true"
                    ></div>

                    <!-- Node dot + label positioned at the end of the vertical stem -->
                    <button
                      type="button"
                      on:click={() => handleNodeClick(item)}
                      disabled={!isMatch}
                      style:transform="translate(-50%, {isAbove
                        ? `calc(-100% - ${stemHeight}px)`
                        : `${stemHeight}px`})"
                      class="group absolute left-1/2 top-0 flex flex-col items-center w-28 lg:w-32 text-center cursor-pointer focus:outline-none"
                    >
                      {#if isAbove}
                        <!-- Content sits above the node dot -->
                        <div class="flex flex-col items-center mb-1.5 transition-transform duration-200 group-hover:scale-105">
                          {#if mounted && item.asset}
                            <img
                              src={item.asset}
                              alt={item.judgement}
                              class="w-8 h-8 object-contain mb-1 group-hover:drop-shadow"
                            />
                          {/if}
                          <span class="text-[10px] font-semibold text-gray-800 leading-tight">
                            {item.year}
                          </span>
                          <span class="text-[10px] leading-tight text-gray-700 line-clamp-2">
                            {item.judgement}
                          </span>
                        </div>
                        <span
                          class="w-2.5 h-2.5 rounded-full transition-transform duration-200 group-hover:scale-125 {selectedKeyword !==
                            'All keywords' && isMatch
                            ? 'bg-gray-900 ring-4 ring-amber-300/70'
                            : 'bg-gray-800'}"
                        ></span>
                      {:else}
                        <!-- Content sits below the node dot -->
                        <span
                          class="w-2.5 h-2.5 rounded-full mb-1.5 transition-transform duration-200 group-hover:scale-125 {selectedKeyword !==
                            'All keywords' && isMatch
                            ? 'bg-gray-900 ring-4 ring-amber-300/70'
                            : 'bg-gray-800'}"
                        ></span>
                        <div class="flex flex-col items-center transition-transform duration-200 group-hover:scale-105">
                          {#if mounted && item.asset}
                            <img
                              src={item.asset}
                              alt={item.judgement}
                              class="w-8 h-8 object-contain mb-1 group-hover:drop-shadow"
                            />
                          {/if}
                          <span class="text-[10px] font-semibold text-gray-800 leading-tight">
                            {item.year}
                          </span>
                          <span class="text-[10px] leading-tight text-gray-700 line-clamp-2">
                            {item.judgement}
                          </span>
                        </div>
                      {/if}
                    </button>
                  </div>
                {/each}
              </div>

              <!-- Mobile: Vertical timeline list -->
              <div class="md:hidden relative pl-6 py-2 space-y-4">
                <div class="absolute left-2 top-2 bottom-2 w-[1px] bg-gray-400"></div>
                {#each era.items as item}
                  {@const isMatch =
                    selectedKeyword === "All keywords" ||
                    item.keyword?.trim() === selectedKeyword}
                  <button
                    type="button"
                    on:click={() => handleNodeClick(item)}
                    disabled={!isMatch}
                    class="relative flex items-center gap-3 text-left w-full transition-opacity {isMatch
                      ? 'opacity-100'
                      : 'opacity-20 pointer-events-none'}"
                  >
                    <!-- Horizontal stem + dot on mobile -->
                    <span class="absolute -left-4 w-3 h-[1px] bg-gray-400"></span>
                    <span class="w-2 h-2 rounded-full bg-gray-800 shrink-0"></span>
                    {#if mounted && item.asset}
                      <img src={item.asset} alt={item.judgement} class="w-8 h-8 object-contain shrink-0" />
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
      height: 62vh;
      width: 100%;
    }

    .era-accordions :global(.era-wrapper > div > div) {
      max-width: none;
      width: 100%;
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