<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Abril+Fatface&display=swap" rel="stylesheet">

<script>
import BlobBackground from "./BlobBackground.svelte";

  import MainButton from "./helpers/MainButton.svelte";
  import MainButton2 from "./helpers/MainButton2.svelte";
  import MainButton3 from "./helpers/MainButton3.svelte";

  let pages = [
    {
      title: "Institutions",
      url: "#map",
    },
    {
      title: "Publications",
      url: "#publications",
    },
    {
      title: "Events",
      url: "#events",
    },
    {
      title: "Afterlife of the Law",
      url: "#judgements",
    },
    {
      title: "Queer Performance Archive",
      url: "#qa",
    },

    {
      title: "Resources",
      url: "#map",
    },
  
  ];
  </script>
  <div class="intro-section w-full max-w-none ">
 <div class="background-layer ">
    <BlobBackground />
  </div>
<div
  class="w-full max-w-7xl mx-auto pt-16 md:pt-20"
  style="z-index: 50; margin-left: auto; margin-right: auto;"
>
  <section class="flex flex-col md:flex-row justify-between items-start gap-8 px-6 md:px-12">

    <!-- Left: Introductory text -->
    <div class="w-full md:w-1/2 text-left">
      <div class="max-w-3xl">
        <p class="font-serif text-4xl font-normal leading-[1.25] text-gray-600">
          A curated and mappable knowledge companion on gender and sexuality in India located at the triad of
          <span class="bg-yellow-300 text-gray-800 px-1">art, academia and activism</span>
          on all things gender and sexuality in India
        </p>
      </div>
    </div>

    <!-- Right: Stacked buttons -->
    <div class="w-full md:w-1/2 flex flex-col items-center md:items-start gap-4 px-6 py-2">
      <div class="relative">
        <MainButton label={pages[3].title} link={pages[3].url} />
      </div>
      <div class="relative">
        <MainButton2 label={pages[4].title} link={pages[4].url} />
      </div>
      <div class="relative">
        <MainButton3 label={pages[5].title} link={pages[5].url} />
      </div>
    </div>

  </section>
</div>
</div>
<style>
.intro-section {
  position: relative;
  width: 100%;
  min-height: 100vh;
  
  overflow: hidden;
  isolation: isolate;
  display: flex;
    justify-content: center;

  align-items: flex-start;
}

.background-layer {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: -1;
  overflow: hidden;
}


</style>

