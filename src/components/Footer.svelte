
<script>
  const url = 'https://mappingsexuality.ashoka.edu.in/';
  const title = 'Mapping Sexuality in India';

  const xShare = `https://twitter.com/intent/tweet?url=${encodeURIComponent(url)}&text=${encodeURIComponent(title)}`;
  const linkedInShare = `https://www.linkedin.com/sharing/share-offsite/?url=${encodeURIComponent(url)}`;
</script>

<footer class="w-full bg-[#A8DCC6]">
  <div class="max-w-7xl mx-auto px-6 md:px-16 py-12">

    <div class="grid grid-cols-1 md:grid-cols-3 gap-10 md:gap-16">

      <!-- Section 1: About -->
      <div class="flex flex-col">
        <h3 class="text-lg font-semibold text-gray-800 mb-4">
          About
        </h3>
        <p class="text-sm leading-relaxed text-gray-700">
          Lorem ipsum dolor sit amet, consectetur adipiscing elit.
          Sed do eiusmod tempor incididunt ut labore et dolore magna
          aliqua. Ut enim ad minim veniam, quis nostrud exercitation
          ullamco laboris nisi ut aliquip ex ea commodo consequat.
        </p>
      </div>

      <!-- Section 2: Credits -->
      <div class="flex flex-col">
        <h3 class="text-lg font-semibold text-gray-800 mb-4">
          Credits
        </h3>

        <p class="text-sm text-gray-700 leading-relaxed">
          <span class="font-semibold">Archive created by</span><br />
          XXXXXXXXXX
        </p>

        <p class="text-sm text-gray-700 leading-relaxed mt-4">
          <span class="font-semibold">Designed by</span><br />
          XXXXXXXX
        </p>
      </div>

      <!-- Section 3: Social links -->
      <div class="flex flex-col">
        <h3 class="text-lg font-semibold text-gray-800 mb-4">
          Share this project
        </h3>

        <div class="flex items-center gap-5">

          <!-- X -->
          <a
            href={xShare}
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Share on X"
            class="text-white hover:text-gray-700 transition-colors"
          >
            <svg viewBox="0 0 24 24" class="w-6 h-6 fill-current">
              <path d="M18.9 2H22l-6.8 7.8L23.2 22h-6.3L12 14.6 5.5 22H2.3l7.3-8.4L1.8 2h6.5l4.5 6.8L18.9 2Zm-1.1 18h1.7L7.3 3.9H5.5L17.8 20Z"/>
            </svg>
          </a>

          <!-- LinkedIn -->
          <a
            href={linkedInShare}
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Share on LinkedIn"
            class="text-white hover:text-gray-700 transition-colors"
          >
            <svg viewBox="0 0 24 24" class="w-6 h-6 fill-current">
              <path d="M20.45 2H3.55C2.69 2 2 2.68 2 3.52v16.96c0 .84.69 1.52 1.55 1.52h16.9c.86 0 1.55-.68 1.55-1.52V3.52c0-.84-.69-1.52-1.55-1.52ZM8.1 18.5H5.15V9h2.95v9.5ZM6.62 7.7a1.71 1.71 0 1 1 0-3.42 1.71 1.71 0 0 1 0 3.42ZM18.5 18.5h-2.94v-4.62c0-1.1-.02-2.52-1.54-2.52-1.54 0-1.78 1.2-1.78 2.44v4.7H9.3V9h2.82v1.3h.04c.39-.74 1.35-1.52 2.78-1.52 2.98 0 3.56 1.96 3.56 4.5v5.22Z"/>
            </svg>
          </a>

          <!-- Instagram -->
          <a
            href="https://www.instagram.com/"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Instagram"
            class="text-white hover:text-gray-700 transition-colors"
          >
            <svg viewBox="0 0 24 24" class="w-6 h-6 fill-none stroke-current" stroke-width="1.8">
              <rect x="3" y="3" width="18" height="18" rx="5"/>
              <circle cx="12" cy="12" r="4"/>
              <circle cx="18" cy="6" r="0.8" fill="currentColor" stroke="none"/>
            </svg>
          </a>

        </div>
      </div>

    </div>

    <div class="border-t border-gray-700/20 mt-12 pt-5">
      <p class="text-xs text-gray-600 text-center">
        © Mapping Sexuality in India
      </p>
    </div>

  </div>
</footer>
