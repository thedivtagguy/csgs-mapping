
<script>
  import  { onMount } from "svelte";
  let toRender = false;

  onMount(() => {
    toRender = true;
  });
  
import StackedBar from "../components/charts/StackedBar.svelte";
import Circles from "../components/charts/Circles.svelte";
import Mapbox from "../components/charts/Mapbox.svelte";
import Events from "../components/Events.svelte";

  import av from "$data/avMaterial.csv";
  import publications from "$data/publications.csv";

  let genreColors = [
    "#F3DF8C", "#C2DF97", "#F67C87", "#F3BEF1",
    "#F7B289", "#D1BB80", "#D08C87", "#A8DCC6",
    "#C0AAAF", "#79A5AE", "#F8CAB0", "#818181"
  ];
</script>
<section id="map">
  <Mapbox />
</section>

<section id="publications">
  <StackedBar
    id="publications"
    title="Publications"
    width={950}
    colorBy="genre"
    dataset={publications}
    facet="keyword"
    facetTwo="keyword2"
    combine={["keyword", "keyword2", "keyword3"]}
    colors={genreColors}
    sortBy="year"
    modalContent={{
      label: "genre",
      title: "title",
      link: "link"
    }}
    combineYear={true}
  />
</section>

<section id="events">
  <Events upcoming={true} />
</section>

<section id="digital-spaces">
  <Circles
    modalContent={{
      label: "genre",
      title: "name",
      year: "active",
      link: "link",
      contact: "contact"
    }}
  />
</section>

<section id="av-material">
  <StackedBar
    id="av"
    title="Audio Visual Material"
    dataset={av}
    facet="keyword"
    facetTwo="keyword2"
    combine={["keyword", "keyword2", "keyword3"]}
    colorBy="format"
    colors={genreColors}
    sortBy="year"
    modalContent={{
      label: "format",
      title: "title",
      year: "year",
      link: "link"
    }}
    direction="left"
    combineYear={false}
  />
</section>




<style>    

#map{
    position:relative;
    z-index: 9;
}.container {
    width: 100vw;
    height: 100vh;
    position: relative;
    margin: 0;
    padding: 0;
}

.box {
    width: 100%;
    height: 100%;
    position: absolute;
    top: 0;
    left: 0;
    margin: 0;
}

.stack-top {
    z-index: 2;
    overflow-y: auto;
}

/* Mobile */
@media (max-width: 768px) {
    .container {
        height: 80vh;
    }
}
</style>
