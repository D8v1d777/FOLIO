<script lang="ts">
  type Book = { title: string; author: string; tone: string; mark: string; format: string };
  const books: Book[] = [
    { title: "The Stranger", author: "Albert Camus", tone: "sand", mark: "L'ÉTRANGER", format: "EPUB" },
    { title: "The Trial", author: "Franz Kafka", tone: "blue", mark: "THE TRIAL", format: "PDF" },
    { title: "Notes from Underground", author: "Fyodor Dostoevsky", tone: "rose", mark: "NOTES FROM\nUNDERGROUND", format: "EPUB" },
    { title: "The Art of War", author: "Sun Tzu", tone: "green", mark: "孫子兵法", format: "PDF" },
    { title: "The 48 Laws of Power", author: "Robert Greene", tone: "plum", mark: "48", format: "EPUB" },
    { title: "Meditations", author: "Marcus Aurelius", tone: "stone", mark: "MEDITATIONS", format: "PDF" }
  ];
  let query = "";
  let visibleBooks = $derived(books.filter((book) => `${book.title} ${book.author}`.toLowerCase().includes(query.toLowerCase())));
</script>

<svelte:head>
  <title>Folio — Your bookshelf</title>
  <meta name="description" content="A quiet home for every book." />
</svelte:head>

<div class="app-shell">
  <aside class="sidebar">
    <div class="brand"><span class="brand-mark">f.</span><span>folio</span></div>
    <div class="nav-label">YOUR SPACE</div>
    <button class="nav-item active"><span>▦</span> Library <span class="count">06</span></button>
    <button class="nav-item"><span>◷</span> Recently added</button>
    <button class="nav-item"><span>♡</span> Favourites</button>
    <div class="nav-label collections-label">COLLECTIONS <span>＋</span></div>
    <button class="nav-item"><span class="dot dot-one"></span> Philosophy</button>
    <button class="nav-item"><span class="dot dot-two"></span> Psychology</button>
    <button class="nav-item"><span class="dot dot-three"></span> Fiction</button>
    <div class="sidebar-bottom"><span class="avatar">V</span><span><b>Your library</b><small>Stored on this device</small></span><span class="more">···</span></div>
  </aside>
  <main class="main">
    <header class="topbar"><div class="breadcrumb">YOUR SPACE <span>/</span> <b>LIBRARY</b></div><div class="top-actions"><button class="icon-button" aria-label="Theme">◐</button><button class="profile">V</button></div></header>
    <section class="intro"><div><div class="eyebrow">YOUR READING ROOM</div><h1>Your library<span class="period">.</span></h1><p>A little place for all the worlds you've collected.</p></div><button class="import-button"><span>＋</span> Add books</button></section>
    <section class="library-toolbar"><div class="book-count"><b>06</b> books <span>·</span> 2 formats</div><div class="toolbar-right"><label class="search"><span>⌕</span><input bind:value={query} placeholder="Find a book..." /></label><button class="sort-button">Recently added <span>⌄</span></button><button class="view-button" aria-label="Grid view">▦</button></div></section>
    <section class="book-grid" aria-label="Books">
      {#each visibleBooks as book, i}
        <article class="book-card">
          <div class="cover {book.tone}"><span class="cover-index">FOLIO EDITION <i>{String(i + 1).padStart(2, "0")}</i></span><div class="cover-art">{book.mark}</div><span class="cover-author">{book.author.toUpperCase()}</span><span class="format">{book.format}</span></div>
          <div class="book-meta"><div><h2>{book.title}</h2><p>{book.author}</p></div><button class="card-menu" aria-label="More options">···</button></div>
        </article>
      {/each}
      {#if visibleBooks.length === 0}<div class="empty-search"><span>⌕</span><h3>No books found</h3><p>Try another title or author.</p></div>{/if}
    </section>
    <footer class="footer"><span>MADE FOR THE LOVE OF READING</span><span>YOUR SHELF, YOUR RULES <i>✳</i></span></footer>
  </main>
</div>