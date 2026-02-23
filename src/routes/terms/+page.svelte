<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | Simple Online Calculator</title>
  <meta name="description" content="Terms of use for the Simple Online Calculator — a free, client-side, no-account-required math tool." />
  <meta property="og:title" content="Terms and Conditions | Simple Online Calculator" />
  <meta property="og:description" content="Terms of use for the Simple Online Calculator — a free, client-side, no-account-required math tool." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: February 23, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By accessing or using the <strong>Simple Online Calculator</strong> (the "Service"), you agree to be bound by these Terms and Conditions ("Terms"). If you do not agree, please do not use the Service. These Terms govern your use of this free, static, client-side web calculator.</p>

    <h2>2. Description of Service</h2>
    <p>The Service is a <strong>browser-based calculator</strong> providing basic arithmetic (addition, subtraction, multiplication, division, percentage) and — when toggled — scientific functions (square root, exponents, sine, cosine, tangent, logarithm). All processing occurs locally in your browser using standard JavaScript. No account, login, or personal data is required or collected.</p>

    <h2>3. License to Use</h2>
    <p>We grant you a limited, non-exclusive, non-transferable, revocable license to use the Service for personal, non-commercial purposes. You may not:</p>
    <ul>
      <li>Reproduce, modify, distribute, or create derivative works of the Service without permission</li>
      <li>Use the Service for any illegal, harmful, or fraudulent activity</li>
      <li>Attempt to reverse-engineer, decompile, or extract source code</li>
      <li>Interfere with or disrupt the Service or its accessibility</li>
    </ul>

    <h2>4. Accuracy & Limitations</h2>
    <p>The calculator uses browser-native math functions and provides results <strong>as-is</strong>. We do not guarantee absolute precision for extremely large or complex calculations due to floating-point limitations inherent to JavaScript. Results should not be solely relied upon for critical financial, medical, engineering, or safety-related decisions. Always verify important computations independently.</p>

    <h2>5. No Warranty</h2>
    <p>The Service is provided <strong>"as is" and "as available"</strong> without warranties of any kind, express or implied, including but not limited to accuracy, reliability, fitness for a particular purpose, or non-infringement. We are not liable for any errors, omissions, interruptions, or loss resulting from use of the Service.</p>

    <h2>6. Limitation of Liability</h2>
    <p>To the maximum extent permitted by law, we shall not be liable for any indirect, incidental, special, consequential, or punitive damages arising from your use of or inability to use the Service, even if advised of the possibility of such damages.</p>

    <h2>7. Changes & Termination</h2>
    <p>We may modify, suspend, or discontinue the Service at any time without notice or liability. We may also update these Terms; continued use after changes constitutes acceptance. You may stop using the Service at any time.</p>

    <h2>8. Governing Law</h2>
    <p>These Terms are governed by the laws of Norway, without regard to conflict of law principles. Any disputes shall be resolved in the courts of Oslo.</p>

    <h2>9. Contact</h2>
    <p>Questions about these Terms? Please use the GitHub repository contact method shown in the footer.</p>

    <p class="italic-note"><em>Thank you for using the Simple Online Calculator responsibly. Enjoy fast, private math — anytime, anywhere.</em></p>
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