<script>
  import { onMount } from "svelte";
  let toRender = false;

  onMount(() => {
    toRender = true;
  });
  import Header from "./Header.svelte";
  import Menu from "./Menu.svelte";
  
  import Judgements from "./charts/Judgements copy.svelte";
  import judge from "$data/judgements.csv";
  import QA from "./charts/qa.svelte";
  let genreColors = [
    "#F3DF8C",
    "#C2DF97",
    "#F67C87",
    "#F3BEF1",
    "#F7B289",
    "#D1BB80",
    "#D08C87",
    "#A8DCC6",
    "#C0AAAF",
    "#79A5AE",
    "#F8CAB0",
    "#818181"
  ];
</script>

<!-- Iterate and show all story headings -->
<main class="">
  <Menu />

  <div class="container">
    <div class="box stack-top">
      <Header />
    </div>
  </div>


  <section class="px-6 py-16">
   <div class="heading">
        <h1 class="text-4xl px-10 uppercase font-bold">Afterlife of the Law</h1>
        <p class="text-gray-700 py-6 px-10 text-sm font-medium">
          This section of the archive examines gender and sexuality related laws and their impact on lived realities. We do this through a mapped timeline of judgements and our podcast series “The Sexual Justice Project”. 

        </p>
      </div>
    <div class="flex flex-row gap-2 h-[80vh] w-full">
      <div
        class="group relative flex-1 hover:flex-[5] transition-all duration-500 ease-in-out rounded-2xl bg-[#F3DF8C] overflow-hidden cursor-pointer"
      >
        <span
          class="absolute inset-0 flex items-center justify-center [writing-mode:vertical-rl] rotate-180 group-hover:rotate-0 group-hover:[writing-mode:horizontal-tb] text-gray-800 text-lg font-medium whitespace-nowrap transition-all duration-300"
        >
          Post 2010
        </span>
      </div>

      <div
        class="group relative flex-1 hover:flex-[5] transition-all duration-500 ease-in-out rounded-2xl bg-[#C2DF97] overflow-hidden cursor-pointer"
      >
        <span
          class="absolute inset-0 flex items-center justify-center [writing-mode:vertical-rl] rotate-180 group-hover:rotate-0 group-hover:[writing-mode:horizontal-tb] text-gray-800 text-lg font-medium whitespace-nowrap transition-all duration-300"
        >
          2000–2009
        </span>
      </div>

      <div
        class="group relative flex-1 hover:flex-[5] transition-all duration-500 ease-in-out rounded-2xl bg-[#F67C87] overflow-hidden cursor-pointer"
      >
        <span
          class="absolute inset-0 flex items-center justify-center [writing-mode:vertical-rl] rotate-180 group-hover:rotate-0 group-hover:[writing-mode:horizontal-tb] text-gray-800 text-lg font-medium whitespace-nowrap transition-all duration-300"
        >
          1991–1999
        </span>
      </div>

      <div
        class="group relative flex-1 hover:flex-[5] transition-all duration-500 ease-in-out rounded-2xl bg-[#F3BEF1] overflow-hidden cursor-pointer"
      >
        <span
          class="absolute inset-0 flex items-center justify-center [writing-mode:vertical-rl] rotate-180 group-hover:rotate-0 group-hover:[writing-mode:horizontal-tb] text-gray-800 text-lg font-medium whitespace-nowrap transition-all duration-300"
        >
          1981–1990
        </span>
      </div>

      <div
        class="group relative flex-1 hover:flex-[5] transition-all duration-500 ease-in-out rounded-2xl bg-[#F7B289] overflow-hidden cursor-pointer"
      >
        <span
          class="absolute inset-0 flex items-center justify-center [writing-mode:vertical-rl] rotate-180 group-hover:rotate-0 group-hover:[writing-mode:horizontal-tb] text-gray-800 text-lg font-medium whitespace-nowrap transition-all duration-300"
        >
          1971–1980
        </span>
      </div>

      <div
        class="group relative flex-1 hover:flex-[5] transition-all duration-500 ease-in-out rounded-2xl bg-[#D1BB80] overflow-hidden cursor-pointer"
      >
        <span
          class="absolute inset-0 flex items-center justify-center [writing-mode:vertical-rl] rotate-180 group-hover:rotate-0 group-hover:[writing-mode:horizontal-tb] text-gray-800 text-lg font-medium whitespace-nowrap transition-all duration-300"
        >
          1961–1970
        </span>
      </div>

      <div
        class="group relative flex-1 hover:flex-[5] transition-all duration-500 ease-in-out rounded-2xl bg-[#D08C87] overflow-hidden cursor-pointer"
      >
        <span
          class="absolute inset-0 flex items-center justify-center [writing-mode:vertical-rl] rotate-180 group-hover:rotate-0 group-hover:[writing-mode:horizontal-tb] text-gray-800 text-lg font-medium whitespace-nowrap transition-all duration-300"
        >
          1951–1960
        </span>
      </div>
    </div>
  </section>
  <section id="judgements">
    <Judgements
      id="judge"
      modalContent={{
        label: "court",
        title: "judgement",
        year: "year",
        asset: "asset",
        link: "link"
      }}
      title="judgments"
      dataset={judge}
    />
  </section>

  <section id="qa">
    <QA
      modalContent={{
        label: "keywords",
        title: "title",

        link: "link",
        plot: "plot",
        rationale: "rationale"
      }}
    />
  </section>
  <section id="resources" class="px-6 py-16">
    <div class="grid grid-cols-1 h-[80vh] md:grid-cols-2 gap-10 items-center max-w-6xl mx-auto">
      <!-- Column 1: Title and text -->
      <div>
        <h2 class="text-4xl font-bold mb-6">Resources</h2>
        <p class="text-lg leading-relaxed text-gray-600">
          Add your text here. This section can introduce the resources, explain what they contain,
          or guide visitors on how to use them.
        </p>
      </div>

      <!-- Column 2: Image placeholder -->
      <div class="w-full aspect-[3/4] bg-gray-200 flex items-center justify-center">
        <span class="text-gray-500">Image placeholder</span>
      </div>
    </div>
  </section>

  <div class="pt-2 sm:py-2 " />
</main>

<style>
.container {
  width: 100%;
  min-height: 100vh;
  min-height: 100dvh;
  position: relative;
  margin: 0;
  padding: 0;
}

.box {
  width: 100%;
  min-height: 100vh;
  min-height: 100dvh;
  position: absolute;
  top: 0;
  left: 0;
  margin: 0;
}
  .stack-top {
  z-index: 2;
  overflow: visible;
}

  /* Mobile */
  @media (max-width: 768px) {
    .container {
      height: 80vh;
    }
  }
</style>
