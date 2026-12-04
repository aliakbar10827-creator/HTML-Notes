# 03. Headings, Paragraphs and Text Formatting

## 1. Headings
HTML has six heading levels: `<h1>` through `<h6>`.

```html
<h1>Website Title</h1>
<h2>About</h2>
<h3>My Background</h3>
```

### Output
The browser displays three headings. **Website Title** is the largest, **About** is smaller, and **My Background** is smaller again.

Use headings to create a logical content hierarchy. Do not choose a heading only because of its default font size; CSS controls appearance.

## 2. Paragraphs
Use `<p>` for a paragraph.

```html
<p>HTML gives content a meaningful structure.</p>
<p>This is another paragraph.</p>
```

### Output
Two separate paragraphs appear on the webpage, with normal spacing between them.

## 3. Line and thematic breaks
```html
<p>First line<br>Second line</p>
<hr>
```

### Output
**First line** and **Second line** appear on separate lines. A horizontal thematic line appears below the paragraph.

- `<br>` inserts a line break within text.
- `<hr>` represents a thematic break between sections.

Use CSS margins for spacing instead of adding many `<br>` tags.

## 4. Text meaning and emphasis
```html
<strong>Important text</strong>
<em>Emphasized text</em>
<mark>Highlighted text</mark>
<small>Small print</small>
<del>Removed text</del>
<ins>Inserted text</ins>
<sub>Subscript</sub>
<sup>Superscript</sup>
```

### Output
The browser shows important text in bold, emphasized text in italics, highlighted text with a mark, small print in smaller text, removed text with a strike-through, inserted text underlined, and subscript/superscript text in lowered/raised positions.

## 5. Code and quotations
```html
<p>Use <code>console.log()</code> to print a value.</p>
<pre><code>const greeting = "Hello";</code></pre>
<blockquote>
  <p>A longer quotation goes here.</p>
</blockquote>
```

### Output
The browser displays the `console.log()` text in code styling, the code line in a preformatted block, and the quotation as an indented block.

## Quick revision
Use headings for structure, paragraphs for text blocks, and semantic formatting elements to communicate meaning.