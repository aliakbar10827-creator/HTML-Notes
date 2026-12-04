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
The browser displays a block containing the heading **Card title** and the paragraph **Card description.** Its visual card design depends on CSS.

## 4. The span element
Use `<span>` as a generic inline container.

```html
<p>This word is <span class="highlight">highlighted</span>.</p>
```

### Output
The sentence appears as one paragraph. The word **highlighted** can receive separate styling from CSS using the `highlight` class.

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
The browser displays the site header, navigation area, main section with its paragraph, related information, and site footer in document order. CSS can arrange them into columns or other layouts.

## Remember
HTML defines the content structure. CSS properties such as `display`, `flex`, `grid`, `margin`, and `padding` control the visual layout.