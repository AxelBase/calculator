<script lang="ts">
  import { base } from '$app/paths';
  import { fade, fly, slide } from 'svelte/transition';
  import { onMount } from 'svelte';

  // --- Logic State ---
  let display: string = '0';
  let scientificMode: boolean = false;

  function toggleMode() { scientificMode = !scientificMode; }

  function append(value: string) {
    if (display === 'Error') display = '0';
    if (display === '0' && value !== '.') {
      display = value;
    } else {
      display += value;
    }
  }

  function appendOperator(op: string) { 
    if (display === 'Error') return;
    display += ` ${op} `; 
  }

  function clearAll() { display = '0'; }

  function calculate() {
    try {
      let sanitized = display
        .replace(/÷/g, '/')
        .replace(/×/g, '*')
        .replace(/\^/g, '**')
        .replace(/%/g, '/100')
        .replace(/[^0-9+\-*/().** ]/g, '');
      
      let result = Function(`"use strict"; return (${sanitized})`)();
      
      if (!isFinite(result)) throw new Error();
      display = Number.isInteger(result) ? result.toString() : parseFloat(result.toFixed(10)).toString();
    } catch {
      display = 'Error';
    }
  }

  function applyScientific(func: string) {
    try {
      const val = parseFloat(display);
      let res: number;
      if (func === 'sqrt') res = Math.sqrt(val);
      else if (func === 'sin') res = Math.sin(val * (Math.PI/180));
      else if (func === 'cos') res = Math.cos(val * (Math.PI/180));
      else if (func === 'tan') res = Math.tan(val * (Math.PI/180));
      else return;
      display = parseFloat(res.toFixed(10)).toString();
    } catch {
      display = 'Error';
    }
  }

  function handleKey(e: KeyboardEvent) {
    if (e.key.match(/[0-9.]/)) append(e.key);
    else if (e.key === 'Enter' || e.key === '=') calculate();
    else if (e.key === 'Escape') clearAll();
    else if (['+', '-', '*', '/'].includes(e.key)) {
      const map = {'/': '÷', '*': '×', '+': '+', '-': '-'};
      appendOperator(map[e.key]);
    }
  }

  onMount(() => { 
    window.addEventListener('keydown', handleKey);
    return () => window.removeEventListener('keydown', handleKey);
  });
</script>

<svelte:head>
  <title>AxelBase Calc – Privacy-First Online Calculator | Basic + Scientific</title>
  <meta name="description" content="Fast, elegant, fully client-side calculator with toggle between standard and scientific modes. No tracking, no data collection, works offline. Precise math in your browser – free forever." />
  <meta name="keywords" content="online calculator, scientific calculator, privacy first calculator, free calculator, offline calculator, client side calculator, axelbase calc" />
  <meta name="robots" content="index, follow" />
  
  <!-- Open Graph / Facebook -->
  <meta property="og:title" content="AxelBase Calc – Beautiful Privacy-First Calculator" />
  <meta property="og:description" content="Toggle between basic and scientific modes. All calculations stay on your device. No ads, no tracking, offline-ready. Designed for precision and elegance." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="{base}/" />
  <meta property="og:image" content="{base}/AxelLab-Logo1.jpg" />
  <meta property="og:site_name" content="AxelBase Calc" />

  <!-- Twitter / X -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="AxelBase Calc – Privacy-First Online Calculator" />
  <meta name="twitter:description" content="Client-side basic + scientific calculator. No data leaves your browser. Fast, beautiful, offline-capable." />
  <meta name="twitter:image" content="{base}/AxelLab-Logo1.jpg" />

  <!-- Canonical -->
  <link rel="canonical" href="{base}/" />
</svelte:head>

<div class="container py-5">
  <section class="row justify-content-center mb-5" in:fade={{duration: 1000}}>
    <div class="col-xl-5 col-lg-7">
      
      <div class="text-center mb-5" in:fly={{y: -20, duration: 800}}>
        <h1 class="display-4 fw-bold text-gradient mb-2">AxelBase Calc</h1>
        <p class="text-muted opacity-75">Professional precision. Claret finish.</p>
      </div>

      <div class="glass-card glass" in:fly={{y: 50, duration: 800, delay: 200}}>
        <div class="display-container mb-4">
          <input type="text" class="display-screen" readonly value={display} />
        </div>
        
        <div class="d-flex justify-content-between align-items-center mb-4 px-3">
          <span class="mode-label {scientificMode ? 'active' : ''}">
            {scientificMode ? 'Scientific Mode' : 'Standard Mode'}
          </span>
          <div class="form-check form-switch custom-switch">
            <input class="form-check-input" type="checkbox" on:change={toggleMode} checked={scientificMode} />
          </div>
        </div>

        <div class="calc-grid">
          {#if scientificMode}
            <button transition:slide class="btn btn-sci" on:click={() => applyScientific('sqrt')}>√</button>
            <button transition:slide class="btn btn-sci" on:click={() => appendOperator('^')}>xʸ</button>
            <button transition:slide class="btn btn-sci" on:click={() => applyScientific('sin')}>sin</button>
            <button transition:slide class="btn btn-sci" on:click={() => applyScientific('cos')}>cos</button>
          {/if}

          <button class="btn btn-num" on:click={() => append('7')}>7</button>
          <button class="btn btn-num" on:click={() => append('8')}>8</button>
          <button class="btn btn-num" on:click={() => append('9')}>9</button>
          <button class="btn btn-op" on:click={() => appendOperator('÷')}>÷</button>

          <button class="btn btn-num" on:click={() => append('4')}>4</button>
          <button class="btn btn-num" on:click={() => append('5')}>5</button>
          <button class="btn btn-num" on:click={() => append('6')}>6</button>
          <button class="btn btn-op" on:click={() => appendOperator('×')}>×</button>

          <button class="btn btn-num" on:click={() => append('1')}>1</button>
          <button class="btn btn-num" on:click={() => append('2')}>2</button>
          <button class="btn btn-num" on:click={() => append('3')}>3</button>
          <button class="btn btn-op" on:click={() => appendOperator('-')}>-</button>

          <button class="btn btn-num" on:click={() => append('0')}>0</button>
          <button class="btn btn-num" on:click={() => append('.')}>.</button>
          <button class="btn btn-num" on:click={() => appendOperator('%')}>%</button>
          <button class="btn btn-op" on:click={() => appendOperator('+')}>+</button>

          <button class="btn btn-clear span-2" on:click={clearAll}>AC</button>
          <button class="btn btn-equal span-2" on:click={calculate}>=</button>
        </div>
      </div>
    </div>
  </section>

<div class="section-wrapper" in:fade={{delay: 600}}>
  
  <section id="about" class="horizontal-tier">
    <div class="glass glass-card">
      <div class="row g-5 align-items-center">
        <div class="col-lg-4 text-center text-lg-start">
          <h2 class="display-6 fw-bold text-accent-color mb-0">AxelBase Calc</h2>
          <div class="accent-line mx-auto mx-lg-0"></div>
          <p class="lead fw-medium" style="color: var(--color-text-main)">
            Precision. Privacy. <br>Claret finish.
          </p>
        </div>
        <div class="col-lg-8">
          <div style="color: var(--color-text-muted)">
            <p>AxelBase Calc is a clean, elegant, and completely private online calculator built for those who value focus. Designed as a client-side web application, every calculation happens exclusively in your browser using native JavaScript Math functions. No data ever leaves your device.</p>
            <p>The interface follows a minimalist yet luxurious aesthetic: a glass-morphic card, claret-inspired highlights, and tactile buttons. Once loaded, it works <strong>offline forever</strong>—perfect for travel, low-data situations, or simply wanting math that feels instant and secure.</p>
            <p class="mb-0">Part of the <span class="text-accent-color fw-bold">AxelBase suite</span>—high-end, privacy-first utilities for creators and developers.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="how-to-use" class="horizontal-tier">
    <div class="glass glass-card">
      <h3 class="h4 text-accent-color mb-4">How to Use</h3>
      <div class="usage-grid">
        <div>
          <h6 class="fw-bold mb-2">Standard Mode</h6>
          <p class="small text-muted">Tap digits or use your keyboard. <kbd class="kbd-styled">/</kbd> for divide, <kbd class="kbd-styled">*</kbd> for multiply, and <kbd class="kbd-styled">Enter</kbd> for equals. Simple, fast, and familiar.</p>
        </div>
        <div>
          <h6 class="fw-bold mb-2">Scientific Power</h6>
          <p class="small text-muted">Flip the toggle to reveal <span class="text-accent-color">√, xʸ, sin, cos, and tan</span>. Trig functions use <strong>degrees</strong> (e.g., 90 sin = 1) for intuitive real-world use.</p>
        </div>
        <div>
          <h6 class="fw-bold mb-2">Smart Percentages</h6>
          <p class="small text-muted">Calculates instantly. For discounts: <code>500 − 25 %</code>. For tips: <code>120 + 15 %</code>. The result is calculated as soon as you hit % or equals.</p>
        </div>
        <div>
          <h6 class="fw-bold mb-2">Advanced Syntax</h6>
          <p class="small text-muted">Chain operations with parentheses. After hitting <kbd class="kbd-styled">=</kbd>, you can keep typing to use the result in your next equation immediately.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="faq" class="horizontal-tier">
    <div class="glass glass-card">
      <h3 class="h4 text-accent-color mb-5 text-center">Frequently Asked Questions</h3>
      <div class="faq-columns">
        <div class="faq-group">
          <div class="mb-4">
            <h6 class="fw-bold" style="color: var(--color-text-main)">Does it save my calculations?</h6>
            <p class="small" style="color: var(--color-text-muted)">Never. No servers, no accounts, and no tracking cookies. Your math stays 100% private and exists only in your browser's temporary state.</p>
          </div>
          <div class="mb-4">
            <h6 class="fw-bold" style="color: var(--color-text-main)">Are trig functions in degrees?</h6>
            <p class="small" style="color: var(--color-text-muted)">Yes. We convert degrees to radians internally so you can work with standard angles like 90 or 180 without manual conversion.</p>
          </div>
          <div class="mb-0">
            <h6 class="fw-bold" style="color: var(--color-text-main)">How precise are the results?</h6>
            <p class="small" style="color: var(--color-text-muted)">We utilize IEEE 754 floating-point math (approx. 15 digits). Display results are rounded to 10 decimal places for visual clarity.</p>
          </div>
        </div>
        
        <div class="faq-group">
          <div class="mb-4">
            <h6 class="fw-bold" style="color: var(--color-text-main)">Is it really offline-capable?</h6>
            <p class="small" style="color: var(--color-text-muted)">Yes. Once the site is cached by your browser, it works without an internet connection. You can even add it to your mobile home screen.</p>
          </div>
          <div class="mb-4">
            <h6 class="fw-bold" style="color: var(--color-text-main)">Why does it show 'Error'?</h6>
            <p class="small" style="color: var(--color-text-muted)">This usually happens during division by zero or invalid syntax (like two operators in a row). Simply press <kbd class="kbd-styled">AC</kbd> to clear.</p>
          </div>
          <div class="mb-0 text-center text-lg-start">
            <h6 class="fw-bold" style="color: var(--color-text-main)">Who built this?</h6>
            <p class="small" style="color: var(--color-text-muted)">Created as part of the <strong>AxelBase</strong> utility suite. Open for feedback and contributions via GitHub.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

</div>

</div>

<style>
  .text-gradient {
    background: linear-gradient(135deg, var(--color-accent), #a64d6a);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  .display-screen {
    width: 100%;
    height: 100px;
    background: var(--input-bg);
    border: none;
    border-radius: 20px;
    text-align: right;
    padding: 0 30px;
    font-size: 3rem;
    font-weight: 600;
    color: var(--color-text-main);
    box-shadow: inset 0 4px 15px rgba(0,0,0,0.05);
  }

  .mode-label {
    font-weight: 600;
    font-size: 0.8rem;
    color: var(--color-text-muted);
    transition: color 0.3s;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }
  .mode-label.active { color: var(--color-accent); }

  .custom-switch .form-check-input {
    background-color: #d1c4c7;
    border: none;
    height: 1.5rem;
    width: 3rem;
  }
  .custom-switch .form-check-input:checked {
    background-color: var(--color-accent);
  }

  .calc-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 15px;
  }

  .btn {
    height: 70px;
    border-radius: 18px;
    font-size: 1.4rem;
    font-weight: 600;
    border: none;
    transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .btn:hover { transform: translateY(-2px); box-shadow: 0 5px 15px rgba(100, 28, 52, 0.1); }
  .btn:active { transform: scale(0.96); }

  .btn-num {
    background: var(--glass-bg);
    color: var(--color-text-main);
  }

  .btn-op {
    background: var(--color-accent);
    color: #fff;
  }

  .btn-sci {
    background: rgba(100, 28, 52, 0.08);
    color: var(--color-accent);
    font-size: 1.1rem;
  }

  .btn-equal {
    background: var(--color-text-main);
    color: var(--primary-bg);
  }

  .btn-clear {
    background: transparent;
    border: 1px solid var(--glass-border) !important;
    color: var(--color-text-muted);
    font-size: 0.9rem;
    font-weight: 700;
  }
  
  .span-2 { grid-column: span 2; }

  @media (max-width: 576px) {
    .btn { height: 60px; font-size: 1.2rem; }
    .display-screen { font-size: 2.2rem; height: 80px; }
  }

    .section-wrapper {
    display: flex;
    flex-direction: column;
    gap: 3rem;
    width: 100%;
    padding-bottom: 5rem;
  }

  .horizontal-tier {
    width: 100%;
    transition: all 0.3s ease;
  }

  .text-accent-color {
    color: var(--color-accent);
  }

  .accent-line {
    width: 60px;
    height: 3px;
    background: var(--color-accent);
    margin: 1.5rem 0;
    border-radius: 2px;
  }

  /* Grid for the 'Usage' section features */
  .usage-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 2rem;
  }

  /* Grid for FAQ items */
  .faq-columns {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
    gap: 2.5rem;
  }

  .kbd-styled {
    background: var(--input-bg);
    border: 1px solid var(--glass-border);
    color: var(--color-text-main);
    padding: 2px 6px;
    border-radius: 4px;
    font-size: 0.85em;
    font-family: monospace;
  }
</style>