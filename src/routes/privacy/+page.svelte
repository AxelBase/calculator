<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | Simple Online Calculator</title>
  <meta name="description" content="Our privacy policy explains why this fully client-side calculator collects absolutely no personal data and keeps everything on your device." />
  <meta property="og:title" content="Privacy Policy | Simple Online Calculator" />
  <meta property="og:description" content="Our privacy policy explains why this fully client-side calculator collects absolutely no personal data and keeps everything on your device." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: February 23, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>Simple Online Calculator</strong>, a lightweight, browser-based tool offering basic arithmetic and scientific functions with a single toggle. We are deeply committed to your privacy. This calculator operates <strong>entirely client-side</strong> — meaning all calculations, inputs, and results stay exclusively on your device. We do not collect, store, transmit, or process any personal information whatsoever. This policy exists to clearly communicate our <strong>zero-data-collection</strong> approach and build trust with every user.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>Because the tool runs completely in your browser using JavaScript:</p>
    <ul>
      <li>We never collect <strong>personal identifiable information</strong> (names, emails, phone numbers, addresses, etc.).</li>
      <li>We do not record <strong>usage analytics</strong>, IP addresses, browser fingerprints, device types, or location data.</li>
      <li>We have no access to your <strong>mathematical expressions</strong>, results, or any input you type or click.</li>
      <li>We do not use cookies, tracking pixels, localStorage for analytics, or any third-party scripts that monitor behavior.</li>
    </ul>
    <p>Your calculations remain <strong>private by design</strong>. Nothing leaves your device unless you manually copy the result.</p>

    <h2>3. How the Calculator Operates</h2>
    <p>All functionality — from button clicks and keyboard input to mode toggling and expression evaluation — happens locally via standard browser APIs (especially the <strong>Math</strong> object). No requests are made to external servers during use. The page may be cached by your browser for offline access after the first load, but this caching is managed by your browser alone. We implement no persistent storage or session tracking.</p>

    <h2>4. Third-Party Services & Dependencies</h2>
    <p>The calculator uses only <strong>essential static assets</strong> (HTML, CSS, JavaScript) and Bootstrap via CDN for styling. These CDNs do not track individual users when loading static files. No advertising, analytics, or social media SDKs are present. If you share a screenshot or copied result, that action is entirely under your control.</p>

    <h2>5. Data Security & User Responsibility</h2>
    <p>Since we collect nothing, there is no server-side data to secure on our end. We recommend you:</p>
    <ul>
      <li>Use up-to-date, secure browsers</li>
      <li>Avoid public computers for sensitive calculations</li>
      <li>Clear browser cache if sharing a device</li>
    </ul>

    <h2>6. Children's Privacy</h2>
    <p>This tool is not directed at children under 13. We do not knowingly process data from minors. Parents or guardians who have concerns should contact us.</p>

    <h2>7. Changes to This Policy</h2>
    <p>We may revise this Privacy Policy occasionally. Updates will appear here with a new effective date. Continued use after changes constitutes acceptance.</p>

    <h2>8. Contact</h2>
    <p>Questions about privacy? Reach out via the GitHub repository linked in the footer.</p>

    <p class="italic-note"><em>By using the Simple Online Calculator you acknowledge and agree to this privacy-first approach. Your math stays yours — always.</em></p>
  </article>
</div>

<style>
  .post-layout {
    max-width: 800px;
    margin: 0 auto;
    padding-top: 2rem;
    padding-bottom: 5rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.6rem;
    margin-bottom: 1.75rem;
    font-size: 0.92rem;
    color: var(--color-text-muted);
  }

  .breadcrumbs a {
    color: var(--color-accent);
    text-decoration: none;
    transition: color 0.2s ease;
  }

  .breadcrumbs a:hover {
    color: var(--color-accent-hover);
    text-decoration: underline;
  }

  .breadcrumbs span,
  .breadcrumbs p {
    margin: 0;
    color: var(--color-text-muted);
  }

  .prose {
    line-height: 1.82;
  }

  .prose .post-meta {
    color: var(--color-text-muted);
    font-size: 0.9rem;
    margin-bottom: 2.25rem;
    border-bottom: 1px solid var(--glass-border);
    padding-bottom: 1.25rem;
  }

  .prose h1,
  .prose h2{
    color: var(--color-accent);
    font-weight: 700;
  }

  .prose h1 {
    font-size: 2.6rem;
    margin-bottom: 0.75rem;
    letter-spacing: -0.4px;
  }

  .prose h2 {
    margin-top: 3rem;
    border-bottom: 1px solid var(--glass-border);
    padding-bottom: 0.6rem;
    font-size: 1.85rem;
    font-weight: 600;
  }

  .prose p {
    color: var(--color-text-main);
    margin-bottom: 1.4rem;
    font-size: 1.05rem;
  }

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.6rem;
    margin-bottom: 1.6rem;
  }

  .prose ul li::marker {
    color: var(--color-accent);
  }

  .prose ul li {
    padding-left: 0.6rem;
    margin-bottom: 0.65rem;
    color: var(--color-text-main);
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--color-text-muted);
    text-align: center;
    margin-top: 3.5rem;
    font-size: 0.98rem;
    padding-top: 1.5rem;
    border-top: 1px dashed var(--glass-border);
  }

  @media (max-width: 768px) {
    .post-layout {
      padding-left: 1.25rem;
      padding-right: 1.25rem;
    }

    .prose h1 {
      font-size: 2.2rem;
    }

    .prose h2 {
      font-size: 1.65rem;
    }
  }
</style>