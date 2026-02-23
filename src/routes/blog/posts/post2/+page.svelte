<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>How the Basic and Scientific Modes Work Together | Simple Calculator Blog</title>
  <meta name="description" content="Learn how the seamless mode toggle keeps the interface clean for basic math while instantly unlocking scientific functions without page reloads." />
  <meta property="og:title" content="How the Basic and Scientific Modes Work Together | Simple Calculator Blog" />
  <meta property="og:description" content="Learn how the seamless mode toggle keeps the interface clean for basic math while instantly unlocking scientific functions without page reloads." />
  <meta property="og:url" content="{base}/blog/posts/post2" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/blog">Blog</a>
    <span>/</span>
    <p>How the Basic and Scientific Modes Work Together</p>
  </div>

  <article class="prose">
    <h1>How the Basic and Scientific Modes Work Together</h1>

    <p class="post-meta">Published: February 21, 2026</p>

    <p>The standout feature of this calculator is its single toggle switch that controls basic versus scientific mode. In basic mode you see only the essentials: digits zero through nine, decimal point, four arithmetic operators, percent, clear, and equals. The layout feels familiar and distraction-free, ideal for everyday tasks such as budgeting, tipping, or simple unit conversions.</p>

    <h2>Instant Expansion to Scientific Mode</h2>
    <p>When you flip the toggle, additional buttons appear immediately below the basic grid. These include square root, power operator, sine, cosine, tangent, and logarithm. No page refresh occurs, no layout shift disrupts your flow, and the display keeps whatever number or expression you already entered. This design ensures you can switch modes mid-calculation without losing context.</p>

    <h3>Technical Simplicity Behind the Scenes</h3>
    <p>The mode change is handled purely with conditional rendering. Basic buttons are always visible, while scientific buttons are shown only when the toggle is active. All functions rely on standard browser math capabilities, so results remain consistent across devices and require no external libraries.</p>

    <h2>Practical Scenarios for Switching Modes</h2>
    <p>Start in basic mode to calculate a restaurant tip. Then toggle to scientific to quickly compute compound interest using exponentiation. Or enter an angle in degrees, switch modes, and apply sine or cosine for trigonometry homework. The toggle encourages fluid workflow instead of forcing you to choose one mode for the entire session.</p>

    <h2>Visual and Usability Advantages</h2>
    <p>The interface uses a card layout with large, touch-friendly buttons. Basic mode shows a compact four-column grid. Scientific mode adds one or two extra rows without making the calculator feel crowded. Colors differentiate operator types so you can scan and select faster.</p>

    <h2>FAQ</h2>
    <details>
      <summary>Does switching modes reset my current calculation?</summary>
      <p>No, the display and expression stay exactly as they were before the toggle.</p>
    </details>
    <details>
      <summary>Can I use scientific functions in basic mode?</summary>
      <p>No, they are hidden until you enable scientific mode to keep the interface clean.</p>
    </details>
    <details>
      <summary>Is the toggle accessible via keyboard?</summary>
      <p>Currently the toggle requires a mouse or touch click, but keyboard navigation for buttons is fully supported.</p>
    </details>

    <p class="italic-note">Next post covers input methods and keyboard shortcuts in detail.</p>
  </article>
</div>

<style>
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
    margin: 0 auto;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--color-text-muted);
  }

  .breadcrumbs a {
    color: var(--color-accent);
    text-decoration: none;
  }

  .breadcrumbs a:hover {
    text-decoration: underline;
  }

  .breadcrumbs span,
  .breadcrumbs p {
    margin: 0;
    color: var(--color-text-muted);
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--color-text-muted);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--glass-border);
    padding-bottom: 1rem;
  }

  .prose h1,
  .prose h2,
  .prose h3 {
    color: var(--color-accent);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
    font-weight: 700;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid var(--glass-border);
    padding-bottom: 0.5rem;
    font-weight: 600;
  }

  .prose p {
    color: var(--color-text-main);
    margin-bottom: 1.25rem;
  }

  .prose details {
    background: var(--glass-bg);
    border: 1px solid var(--glass-border);
    border-radius: var(--radius-lg);
    padding: 1rem;
    margin-bottom: 1rem;
    transition: background-color 0.3s ease, border-color 0.3s ease;
  }

  .prose details[open] {
    background: rgba(var(--color-accent), 0.08);
  }

  .prose summary {
    cursor: pointer;
    font-weight: 600;
    color: var(--color-accent);
    list-style: none;
    user-select: none;
  }

  .prose summary::-webkit-details-marker {
    display: none;
  }

  .prose summary::before {
    content: '+';
    margin-right: 0.75rem;
    color: var(--color-accent);
    font-weight: bold;
    display: inline-block;
    transition: transform 0.25s ease;
  }

  .prose details[open] summary::before {
    transform: rotate(45deg);
  }

  .prose details p {
    margin-top: 1rem;
    padding-left: 1.5rem;
    border-left: 3px solid var(--color-accent);
    color: var(--color-text-main);
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--color-text-muted);
    text-align: center;
    margin-top: 3rem;
    font-size: 0.95rem;
    padding: 1rem;
    border-top: 1px dashed var(--glass-border);
  }

  @media (max-width: 768px) {
    .post-layout {
      padding-left: 1rem;
      padding-right: 1rem;
    }

    .prose h1 {
      font-size: 2.1rem;
    }
  }
</style>