<!-- obsidian --><h1 data-heading="SVG Style Guide">SVG Style Guide</h1>
<p>This guide explains how to prepare SVG icons for GHIcons. Following these standards ensures every icon in the library looks consistent, scales correctly, and works reliably across all React projects.</p>
<p>Read this before submitting an SVG — the automated validation workflow will catch most technical errors, but visual quality and cultural accuracy require a human eye.</p>
<hr>
<h2 data-heading="The Basics">The Basics</h2>
<p>Every icon in GHIcons is a 24×24 SVG component. This is the industry standard (used by Lucide, Heroicons, and others) and gives icons a predictable, scalable baseline.</p>
<h3 data-heading="Required attributes">Required attributes</h3>
<pre><code class="language-svg">&#x3C;svg
  width="24"
  height="24"
  viewBox="0 0 24 24"
  fill="currentColor"
  xmlns="http://www.w3.org/2000/svg"
>
  &#x3C;path d="..." />
&#x3C;/svg>
</code></pre>

Attribute | Required value | Why
-- | -- | --
viewBox | 0 0 24 24 | Defines the coordinate space. Must be consistent across all icons
fill | currentColor | Allows consumers to control icon color via CSS
xmlns | http://www.w3.org/2000/svg | Required for valid SVG
width / height | 24 | The component overrides these via props, but set them as fallback


<hr>
<h2 data-heading="Questions?">Questions?</h2>
<p>If you're unsure whether your SVG meets the standards, paste it into a <a href="https://github.com/ProfessorBlackman/ghicons/discussions/categories/q-a" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/ProfessorBlackman/ghicons/discussions/categories/q-a" data-tooltip-position="top">Discussion</a> or open a draft PR and ask for feedback. We'd rather help you get it right than have you stuck.</p>