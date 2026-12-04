# 08. Semantic HTML

## 1. What is semantic HTML?
Semantic HTML uses elements that describe the purpose of their content. It makes a page easier to understand for developers, browsers, search engines, and assistive technologies.

## 2. Common semantic elements

| Element | Purpose |
|---|---|
| `<header>` | Introductory content for a page or section |
| `<nav>` | Major navigation links |
| `<main>` | Primary content of the page |
| `<section>` | Thematic section, usually with a heading |
| `<article>` | Self-contained content |
| `<aside>` | Related or supporting content |
| `<footer>` | Footer information |
| `<address>` | Contact information |

## 3. Example layout
```html
<body>
  <header>
    <h1>My Website</h1>
    <nav aria-label="Main navigation">
      <a href="/">Home</a>
      <a href="/about">About</a>
    </nav>
  </header>

  <main>
    <article>
      <h2>Welcome</h2>
      <p>This is the main article.</p>
    </article>
    <aside>Related information</aside>
  </main>

  <footer>
    <p>Website information</p>
  </footer>
</body>
```

### Output

<header>
  <h1>My Website</h1>
  <nav aria-label="Main navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
  </nav>
</header>
<main>
  <article>
    <h2>Welcome</h2>
    <p>This is the main article.</p>
  </article>
  <aside>Related information</aside>
</main>
<footer>
  <p>Website information</p>
</footer>

## 4. Semantic and generic elements
- `<div>` is a generic block container.
- `<span>` is a generic inline container.
- Prefer semantic elements when they accurately describe the content.
- Use generic containers when no semantic element fits.

## 5. Why semantic HTML matters
It improves accessibility, helps assistive technology navigate content, makes code easier to maintain, and gives search engines useful structure.

Do not choose semantic elements only for their default appearance. Their meaning is what matters.
