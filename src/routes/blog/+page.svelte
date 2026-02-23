<!-- src/routes/blog/+page.svelte -->
<script lang="ts">
  import { base } from '$app/paths';

  const posts = [
    { 
      href: '/blog/posts/post1', 
      title: 'Meet Your New Everyday Online Calculator', 
      description: 'A clean, fast, fully browser-based calculator with basic arithmetic and a one-click toggle to scientific mode — no sign-up, no tracking, just instant calculations.' 
    },
    { 
      href: '/blog/posts/post2', 
      title: 'How the Basic & Scientific Modes Work Together', 
      description: 'Understand the seamless toggle: basic mode keeps the interface simple for quick math, while scientific mode instantly reveals trig functions, logs, roots, and exponents — all processed locally in your browser.' 
    },
    { 
      href: '/blog/posts/post3', 
      title: 'Mastering Input: Buttons, Keyboard, and Real-Time Feedback', 
      description: 'Learn the fastest ways to enter expressions — click buttons or type directly (numbers, operators, parentheses), see live updates, and use Backspace or Clear to correct mistakes effortlessly.' 
    },
    { 
      href: '/blog/posts/post4', 
      title: 'Understanding Results, Errors, and Precision', 
      description: 'See how the calculator handles division by zero, invalid expressions, very large/small numbers, and decimal precision — plus what “Error” really means and how to recover instantly.' 
    },
    { 
      href: '/blog/posts/post5', 
      title: 'Using Scientific Functions Effectively', 
      description: 'Practical guide to sin, cos, tan (in degrees/radians), logarithms (base-10 and natural), square roots, and exponentiation — with examples for school, engineering, and everyday problems.' 
    },
    { 
      href: '/blog/posts/post6', 
      title: 'Percentage Calculations Made Simple', 
      description: 'Discover how the % button works for discounts, markups, tips, and growth rates — including chaining operations and combining with scientific functions when needed.' 
    },
    { 
      href: '/blog/posts/post7', 
      title: 'Tips for Mobile, Desktop, and Offline Use', 
      description: 'Best practices for using the calculator on any device: responsive layout, touch-friendly buttons, full keyboard support, and why it keeps working perfectly even without internet after the first load.' 
    }
  ];
</script>

<svelte:head>
  <title>Blog | Simple Online Calculator Tips & Guides</title>
  <meta name="description" content="Practical articles to help you get the most out of this lightweight, privacy-first online calculator — basic arithmetic, scientific functions, keyboard shortcuts, and more." />
</svelte:head>

<div class="container fade-in blog-index">
  <header class="blog-header">
    <h1><i class="bi bi-calculator"></i> Blog: Simple Online Calculator Insights</h1>
    <p class="subtitle">
      Helpful guides, usage tips, and feature deep-dives for this fully client-side calculator. 
      Perform everyday math or advanced calculations in your browser — fast, private, and completely free. 
      Bookmark and use offline after the first visit.
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post}
      <a href="{base}{post.href}" class="card post-card">
        <div class="card-body">
          <h2 class="post-title">{post.title}</h2>
          <p class="post-description">{post.description}</p>
          <span class="read-more">Read Guide →</span>
        </div>
      </a>
    {/each}
  </div>
</div>

<style>
  .blog-index {
    padding-top: 2rem;
    padding-bottom: 6rem;
  }

  .blog-header {
    text-align: center;
    margin-bottom: 3.5rem;
    border-bottom: 1px solid var(--glass-border);
    padding-bottom: 2.5rem;
  }

  .blog-header h1 {
    font-size: 2.8rem;
    margin-bottom: 1.25rem;
    color: var(--color-accent);
    font-weight: 700;
    letter-spacing: -0.5px;
  }

  .subtitle {
    font-size: 1.1rem;
    color: var(--color-text-muted);
    max-width: 720px;
    margin: 0 auto;
    line-height: 1.7;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 1.75rem;
  }

  .post-card {
    text-decoration: none;
    display: flex;
    flex-direction: column;
    height: 100%;
    background: var(--glass-bg);
    border: 1px solid var(--glass-border);
    border-radius: var(--radius-lg);
    overflow: hidden;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    box-shadow: var(--glass-shadow);
  }

  .post-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 20px 50px rgba(100, 28, 52, 0.15);
  }

  .post-card .card-body {
    padding: 1.75rem 1.5rem;
    display: flex;
    flex-direction: column;
    height: 100%;
  }

  .post-title {
    font-size: 1.35rem;
    color: var(--color-accent);
    margin-bottom: 0.85rem;
    font-weight: 600;
    line-height: 1.35;
  }

  .post-description {
    color: var(--color-text-main);
    flex-grow: 1;
    margin-bottom: 1.25rem;
    font-size: 0.97rem;
    line-height: 1.65;
  }

  .read-more {
    color: var(--color-accent);
    font-weight: 600;
    font-size: 0.95rem;
    align-self: flex-start;
    transition: color 0.25s ease, transform 0.25s ease;
  }

  .post-card:hover .read-more {
    color: var(--color-accent-hover);
    transform: translateX(6px);
  }

  @media (max-width: 768px) {
    .blog-header h1 {
      font-size: 2.4rem;
    }

    .posts-grid {
      grid-template-columns: 1fr;
      gap: 1.5rem;
    }
  }
</style>