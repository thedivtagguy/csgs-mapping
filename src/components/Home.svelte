<script>
  import { onMount } from "svelte";
  import Header from "./Header.svelte";
  import Menu from "./Menu.svelte";
  import AfterlifeOfTheLaw from "./charts/AfterlifeOfTheLaw.svelte";
  import Judgements from "./charts/Judgements copy.svelte";
  import judge from "$data/judgements.csv";
  import QA from "./charts/qa.svelte";

  let toRender = false;

  onMount(() => {
    toRender = true;
  });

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

  <AfterlifeOfTheLaw />

  <!-- <section id="judgements">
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
  </section> -->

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
    min-height: 50vh;
    min-height: 50dvh;
    position: relative;
    margin: 0;
    padding: 0;
  }

  .box {
    width: 100%;
    min-height: 50vh;
    min-height: 50dvh;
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