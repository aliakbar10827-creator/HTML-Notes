# 09. HTML Layout and Containers

## 1. Organizing page content
HTML elements group related content. CSS controls how those groups appear and are arranged on screen.

## 2. Block and inline behavior
Many elements have default display behavior:
- **Block:** commonly starts on a new line and takes available width. Examples: `<div>`, `<p>`, headings.
- **Inline:** flows within surrounding text. Examples: `<span>`, `<a>`, `<strong>`.

CSS can change an element's display behavior.

## 3. The div element
Use `<div>` as a generic block container when no semantic element fits.

```html
<div class="card">
  <h2>Card title</h2>
  <p>Card description.</p>
</div>
```

### Output

<div>
  <h2>Card title</h2>
  <p>Card description.</p>
</div>

## 4. The span element
Use `<span>` as a generic inline container.

```html
<p>This word is <span class="highlight">highlighted</span>.</p>
```

### Output

<p>This word is <span>highlighted</span>.</p>

## 5. Example page structure
```html
<header>Site header</header>
<nav aria-label="Main navigation">Navigation links</nav>
<main>
  <section>
    <h2>Main section</h2>
    <p>Section content.</p>
  </section>
  <aside>Related information</aside>
</main>
<footer>Site footer</footer>
```

### Output

<header>Site header</header>
<nav aria-label="Main navigation">Navigation links</nav>
<main>
  <section>
    <h2>Main section</h2>
    <p>Section content.</p>
  </section>
  <aside>Related information</aside>
</main>
<footer>Site footer</footer>

## Remember
HTML defines the content structure. CSS properties such as `display`, `flex`, `grid`, `margin`, and `padding` control the visual layout.
