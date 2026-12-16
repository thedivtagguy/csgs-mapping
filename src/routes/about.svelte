<script context="module">
  import "../styles/tailwind.css";
  export const prerender = true;
  export const router = true;
</script>

<script>
  import AccordionSection from "$components/helpers/AccordionSection.svelte";
  import Footer from "$components/Footer.svelte";
  import Meta from "$components/Meta.svelte";
  import Home from "$components/Home.svelte";
  import Menu from "$components/Menu.svelte";

  // Holds the active section key, or `null` when all sections are closed
  let activeSection = null;

  function toggleSection(key) {
    activeSection = activeSection === key ? null : key;
  }
</script>

<Meta />
<Menu />

<!-- Section 1 -->
<section class="h-auto">
  <div class="bg"></div>
  <div class="max-w-7xl content py-8 px-4 sm:text-left">
    <div class="mt-4">
      <AccordionSection
        title="About the Archive"
        open={activeSection === "archive"}
        onToggle={() => toggleSection("archive")}
      >
        <p class="whitespace-pre-line mx-auto text-gray-500">
          The CSGS compiled an urgently needed archive on gender and sexuality studies in India called <a href = "https://mappingsexuality.ashoka.edu.in" target="_blank" class="underline" rel="noopener noreferrer"> Mapping Sexuality in India</a> This archive is a curated collection of major institutions, organisations, performances, audio-visual materials judgements and individuals in the country working in these fields. Through such data visualisation, we aim to map the trends in research, culture and socio-politics over the last five decades. The archive is crucial for all researchers, activists, artists, policy-makers and all other stakeholders  in the field, in India, as well as international scholars and organisations who would like to work in India. The larger goal of the project is to continue being a living, breathing resource on gender and sexuality that only becomes more comprehensive over time and ensures easy accessibility. The Mapping Sexuality Archive is a knowledge companion which transgresses the conventional modes of cartography, knowledge and meaning-making. It uses mapping as an exercise of radical inclusion by advocating for varied voices, spaces, texts and readings. In a world focused on creating borders, boundaries, and walls for maps, we aim to create a space that inhabits multiplicities. 
          </p>
         <!-- Inner Subheading -->
      <h4 class="text-lg font-medium text-gray-700 mt-4">
        The Archive has three main sections: 1) Afterlife of the Law 2) The Queer Performance Archive 3) The Resource Directory
      </h4>

      <p class="whitespace-pre-line mx-auto text-gray-500">
        Please email us at <a href="mailto:csgs@ifre.org.in" class="underline">csgs@ifre.org.in</a> or click on Submit a Resource on the top bar, if you’d like to make a curated submission to our live archive. We update the archive with new resources regularly.
      </p>
      </AccordionSection>
    </div>

    <div class="mt-8">
      <AccordionSection
        title="About the design"
        open={activeSection === "design"}
        onToggle={() => toggleSection("design")}
      >
        <p class="whitespace-pre-line mx-auto text-gray-500">
          The design attempts to capture the diversity of the directory in its use of line, colour, shape, and interaction. The main buttons on the homepage break open when hovered over, to echo the CSGS logo and the idea that gender and sexuality do not fit into neat little boxes.

          Similarly, in the charts, no shape is quite rectangular or perfectly circular. Instead, they are all unique, and not one is exactly the same as the other. The shapes are generated differently each time the website loads. The animation on the homepage morphs shape and colour continuously, as a visual metaphor for the fluidity of gender and sexuality and how they interact with one another.
        </p>
      </AccordionSection>
    </div>

    <div class="mt-8">
      <AccordionSection
        title="About CSGS"
        open={activeSection === "csgs"}
        onToggle={() => toggleSection("csgs")}
      >
        <p class="whitespace-pre-line mx-auto text-gray-500">
        The Centre for Studies in Gender and Sexuality (CSGS) was established at Ashoka University in 2015, and is one of the Centres of Excellence at the university. It is the first Centre of its kind in India to study the spectrum of questions relating to both gender and sexuality. The mandate of the Centre is to take seriously the multiplicity of norms, identities, issues, practices, and movements in the broad spheres covered by both gender and sexuality. Our engagement with these fields takes place through invited talks, international conferences, published articles, research fellowships and multiple workshops.

          Project Lead: Samreen Mushtaq
          Research Assistants: Yanam Bage, with support from Varun Tiwari
          Project Contributors: Shreyashi Sharma, Srija, Neel
          Data Visualisation and Design by: <a href="https://www.nithyasubramanian.com/" target="_blank" rel="noopener noreferrer" class="underline"
            >Nithya Subramanian</a> and <a href="https://thedivtagguy.com/" target="_blank" rel="noopener noreferrer" class="underline"
            >Aman Bhargava</a
          >
        </p>
      </AccordionSection>
    </div>

    <div class="mt-8">
      <AccordionSection
        title="Afterlife of the  Law"
        open={activeSection === "law"}
        onToggle={() => toggleSection("law")}
      >
        <div class="space-y-5">
          <p class="whitespace-pre-line mx-auto text-gray-500">
        Sex, Sexuality and the Law was conceptualized by the CSGS as an Experiential Learning Module for Young India Fellowship. It attempts to map the legal judgments over the past five decades which have contributed to the development of the discourse around sex, sexuality, and sexual justice in India.
        The CSGS aims to map these plethora of judgments to examine India as a sexual state through the law’s engagement with, and regulation of, sexuality. It builds on the Centre’s existing work to map the field of gender and sexuality studies in India, which is significantly shaped by discursive formations pushed through the law. It will act as a valuable repository for lawyers, activists, scholars and anyone curious to navigate the field of sexuality and sexual justice through the legal lens.
        In addition to this visualization, the Young India Fellows have also created the <a
          href="https://open.spotify.com/show/5XwPMRHgiOcGSwtUXUM0sP?si=3066ee46e3e24d08&nd=1&dlsi=8be13677b89b492a"
          target="_blank"
          rel="noopener noreferrer"
          class="underline"
          >Sexual Justice Project</a> podcast series under the aegis of the CSGS with discussions from eminent legal scholars and lawyers around these judgments.
      </p>

      <!-- First Iteration Credits -->
      <div class="text-gray-500 space-y-1">
        <p><span class="font-medium text-gray-700">Project Leads:</span> Samreen Mushtaq, Shreyashi Sharma</p>
        <p><span class="font-medium text-gray-700">Project Contributor:</span> Charul Mehndiratta</p>
        <p><span class="font-medium text-gray-700">Research Team:</span> Aliya Sheriff, Kuhoo Tiwari, Nishita Singh, Shreya Kaul, Sonakshi Grover</p>
        <p>
          <span class="font-medium text-gray-700">Design and Data Visualisation:</span>
          <a
            href="https://www.nithyasubramanian.com/"
            target="_blank"
            rel="noopener noreferrer"
            class="underline"
            >Nithya Subramanian</a
          >
        </p>
      </div>

      <!-- Second Iteration Description & Credits -->
      <p class="whitespace-pre-line mx-auto text-gray-500 pt-2">
        The second iteration of this project was aimed to expand the timeline. After the first iteration was completed in 2022, several important judgments were passed by Indian courts that added to the discourse on gender and sexuality in the country. To include them in the archive, CSGS onboarded Young India Fellows in 2025 - Taif Altaf, Jasmin Shaukat Ali Khoja, Deveshee Chatterjee, Samra Iqbal. The fellows were trained in reading and interpreting judgments before they expanded the judgments timeline further, making the judgments timeline a living, growing resource that tracks socio-legal histories of gender and sexuality.
      </p>

      <div class="text-gray-500 space-y-1">
        <p><span class="font-medium text-gray-700">Project Lead:</span> Arunima Theraja</p>
        <p><span class="font-medium text-gray-700">Project Co-ordinators:</span> Ekta Rathore and Jagriti Jain</p>
        <p><span class="font-medium text-gray-700">Research Team:</span> Taif Altaf, Jasmin Shaukat Ali Khoja, Deveshee Chatterjee, Samra Iqbal (YIF 2026)</p>
      </div>
      </AccordionSection>
    </div>
<!-- The Queer Performance Archive -->
<div class="mt-8">
  <AccordionSection
    title="The Queer Performance Archive"
    open={activeSection === "performance"}
    onToggle={() => toggleSection("performance")}
  >
    <div class="space-y-5 text-gray-500">
      <p class="whitespace-pre-line mx-auto">
        The Archive focuses on queer Indian performances. Here, ‘Queer’ serves as an umbrella term encompassing both sexual and gender identities that digress from normative frameworks. It also represents a political stance broadly defined as resistant to heteronormative structures (Dasgupta, 2017). In the context of the archive, ‘queer’ encompasses both these dimensions. Building on insights from scholarly and activist perspectives on queer identities (Bhaskaran, 2004; Dave, 2012; Shahani, 2008), the term not only questions heteronormative power structures but also challenges and unsettles the status quo.
      </p>

      <p class="whitespace-pre-line mx-auto">
        The archive’s timeline stretches from the 1990s to contemporary times. The 1990s marked a transformative period for India’s queer community, shaped by the liberalization policies of 1991 and the advent of digital technologies (Dasgupta, 2017). As globalization fostered the rise of an English-speaking, educated middle class, the internet emerged as a critical space for queer individuals to explore identity, foster social connections, critique exclusionary nationalism, and reclaim South Asia’s queer histories (Vanita and Kidwai, 2000). A queer digital archive offers a dynamic record of how digital spaces facilitated identity formation, intersectional activism, and cultural expression.
      </p>

      <div>
        <p class="mb-2">Performances were classified into two main types:</p>
        <ul class="list-disc pl-5 space-y-2">
          <li>
            <span class="font-medium text-gray-700">Primary Resources:</span> These entries were based on performances for which the team had clips of the performance, even if they were short clips.
          </li>
          <li>
            <span class="font-medium text-gray-700">Secondary Resources:</span> These included performances for which no direct clips or primary materials were available. These entries relied on scholarly reviews, articles, or indirect accounts and played a complementary role in contextualizing the archive.
          </li>
        </ul>
      </div>

      <p class="whitespace-pre-line mx-auto">
        The archive has 4 main sub-themes: Body, Space, Language and Re-writings. To read more about the queer performance archive
        <a href="/about qa" target="_blank" rel="noopener noreferrer" class="underline">click here</a>.
      </p>

      <div class="space-y-1 pt-2">
        <p><span class="font-medium text-gray-700">Project Heads:</span> Dr. Arunima Theraja and Charul Mehndiratta</p>
        <p><span class="font-medium text-gray-700">Project Lead:</span> Jagriti Jain</p>
        <p><span class="font-medium text-gray-700">Core ELM Student Team:</span> Serene George, Kehkasha, Heer Nimavat with support from Kallol Kashyap</p>
        <p>
          <span class="font-medium text-gray-700">Data Visualization and Design:</span>
          <a
            href="https://www.nithyasubramanian.com/"
            target="_blank"
            rel="noopener noreferrer"
            class="underline"
            >Nithya Subramanian</a
          >
        </p>
      </div>
    </div>
  </AccordionSection>
</div>

<!-- The Resource Directory -->
<div class="mt-8">
  <AccordionSection
    title="The Resource Directory"
    open={activeSection === "directory"}
    onToggle={() => toggleSection("directory")}
  >
    <div class="space-y-5 text-gray-500">
      <p class="whitespace-pre-line mx-auto">
        The Directory is a compendium of the names of institutions, organisations, publications, audio-visual material, digital outlets, and events in the broad sphere of gender and sexuality studies in India. We have compiled this directory as an urgent resource to produce knowledge that can help researchers, activists, and media outlets as they work on gender and sexuality in India.
      </p>

      <p class="whitespace-pre-line mx-auto">
        The resources listed in the Directory are ones that engage with questions of identity, rights, inequality, fantasy, pleasure, and politics through which we approach the domains of gender and sexuality. While this list is far from exhaustive, the Centre hopes that these interactive maps, charts, and figures in the Directory provide an enriching and user-friendly experience to anyone who wishes to navigate the diverse kinds of interventions in the field. For more in-depth information about the project, the process and the relevance of creating such a repository, <a
          href="https://medium.com/@csgs/mapping-sexuality-in-india-insights-from-the-csgs-project-10c8af3871"
          target="_blank"
          rel="noopener noreferrer"
          class="underline"
          >click here</a
        >.
      </p>
    </div>
  </AccordionSection>
</div>
    
  </div>
</section>

<Footer />

<style>
  section {
    position: relative;
  }

  .bg {
    position: absolute;
    z-index: -1;
    top: 0;
    bottom: 0;
    left: 0;
    right: 0;
    
    opacity: 0.4;
    width: 100%;
    height: 100%;
  }
</style>