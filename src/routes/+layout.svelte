<script lang="ts">
  import '../app.css';
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';
  import { onMount } from 'svelte';

  let isDarkMode = false;
  let isDropdownOpen = false;
  const currentYear = new Date().getFullYear();

  function toggleTheme() {
    isDarkMode = !isDarkMode;
    document.body.dataset.bsTheme = isDarkMode ? 'dark' : 'light';
  }

  function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
  function closeDropdown() { isDropdownOpen = false; }

  // Action for clicking outside dropdown
  function clickOutside(node: HTMLElement) {
    const handleClick = (event: MouseEvent) => {
      if (node && !node.contains(event.target as Node)) {
        node.dispatchEvent(new CustomEvent('click_outside'));
      }
    };
    document.addEventListener('click', handleClick, true);
    return {
      destroy() { document.removeEventListener('click', handleClick, true); }
    };
  }
</script>

<header class="fixed-top p-3 w-100" style="z-index: 1050;">
  <nav class="container glass rounded-pill px-4 py-2 d-flex justify-content-between align-items-center shadow-sm">
    
    <div class="d-flex align-items-center gap-2 gap-md-4">
      <a href="{base}/" class="d-flex align-items-center text-decoration-none">
        <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="nav-logo me-2" />
        <span class="fw-bold fs-5 text-main d-none d-sm-inline">AxelBase</span>
      </a>

      <button class="btn-theme" on:click={toggleTheme} aria-label="Toggle Theme">
        <i class="bi {isDarkMode ? 'bi-sun-fill' : 'bi-moon-stars-fill'}"></i>
      </button>

      <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
        <button 
          class="bmac-button d-flex align-items-center gap-2 text-white border-0 px-3 px-md-4 py-2 rounded-pill"
          on:click={toggleDropdown}
          aria-label="Support options"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
            <path d="M2,21V19H20V21H2M20,8V5H4V8H20M20,10H4V13C4,14.38 4.5,15.63 5.31,16.58L11.64,19H12.36L18.69,16.58C19.5,15.63 20,14.38 20,13V10M16,2H8V4H16V2Z" />
          </svg>
          <span class="d-none d-md-inline fw-semibold">Buy me a Coffee</span>
          <span class="d-md-none fw-semibold">Coffee</span>
        </button>

        {#if isDropdownOpen}
          <div class="bmac-dropdown glass mt-3" transition:fly={{ y: -10, duration: 250 }}>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
              <span class="amount">$3</span> One Coffee
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
              <span class="amount">$5</span> Two Coffees
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
              <span class="amount">$10</span> Three Coffees
            </a>

            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown} class="custom-amount">
              Custom Amount
            </a>

            <a
              href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee"
              on:click={closeDropdown}
              class="custom-amount crypto"
            >
              Buy via Crypto (BTC)
            </a>
          </div>
        {/if}
      </div>
    </div>

    <ul class="nav d-none d-lg-flex align-items-center gap-4 m-0 list-unstyled">
      <li><a href="{base}/" class="nav-link-custom">Home</a></li>
      <li><a href="{base}/#about" class="nav-link-custom">About</a></li>
      <li><a href="{base}/#faq" class="nav-link-custom">FAQ</a></li>
      <li><a href="{base}/blog" class="btn-blog">Blog</a></li>
    </ul>
  </nav>
</header>

<main transition:fade>
  <slot />
</main>

<footer class="glass border-top py-4 mt-5">
  <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center small text-muted">
    <p class="m-0">© {currentYear} AxelBase Calculator Suite</p>
    <div class="d-flex gap-4 mt-3 mt-md-0">
      <a href="{base}/privacy" class="text-decoration-none hover-accent">Privacy Policy</a>
      <a href="{base}/terms" class="text-decoration-none hover-accent">Terms & Conditions</a>
    </div>
  </div>
</footer>

<style>
  .text-main { color: var(--color-text-main); }
  .nav-logo { height: 32px; transition: transform 0.3s ease; }
  .nav-logo:hover { transform: scale(1.1) rotate(5deg); }

  /* Theme Button */
  .btn-theme {
    background: transparent;
    border: 1px solid var(--glass-border);
    color: var(--color-accent);
    width: 38px;
    height: 38px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s;
  }
  .btn-theme:hover { background: var(--color-accent); color: white; }

  /* BMAC Button (Sample Logic) */
  .bmac-button {
    background: var(--color-accent);
    font-size: 0.85rem;
    transition: all 0.3s ease;
    box-shadow: 0 4px 15px rgba(100, 28, 52, 0.2);
  }
  .bmac-button:hover {
    background: var(--color-accent-hover);
    transform: translateY(-1px);
    box-shadow: 0 6px 20px rgba(100, 28, 52, 0.3);
  }

  /* BMAC Dropdown (Sample Style) */
  .bmac-dropdown {
    position: absolute;
    top: 100%;
    left: 50%;
    transform: translateX(-50%);
    width: 240px;
    border-radius: 18px;
    overflow: hidden;
    z-index: 1000;
    padding: 8px 0;
  }
  
  .bmac-dropdown a {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 20px;
    color: var(--color-text-main);
    text-decoration: none;
    font-size: 0.9rem;
    transition: all 0.2s ease;
  }

  .bmac-dropdown a:hover {
    background: rgba(100, 28, 52, 0.1);
    color: var(--color-accent);
    padding-left: 25px;
  }

  .bmac-dropdown .amount {
    font-weight: 700;
    color: var(--color-accent);
    font-size: 1rem;
  }

  .bmac-dropdown .custom-amount {
    font-weight: 600;
    border-top: 1px solid var(--glass-border);
    justify-content: center !important;
    font-size: 0.85rem;
  }

  .bmac-dropdown .crypto {
    color: var(--color-text-muted);
  }

  /* Nav Links */
  .nav-link-custom {
    color: var(--color-text-main);
    text-decoration: none;
    font-weight: 600;
    font-size: 0.95rem;
    transition: color 0.3s;
  }
  .nav-link-custom:hover { color: var(--color-accent); }

  .btn-blog {
    background: var(--color-accent);
    color: white;
    padding: 8px 25px;
    border-radius: 50px;
    text-decoration: none;
    font-weight: 600;
    font-size: 0.9rem;
    transition: background 0.3s;
  }

  .hover-accent:hover { color: var(--color-accent) !important; }

  @media (max-width: 576px) {
    .bmac-dropdown { left: 0; transform: none; width: 200px; }
  }
</style>