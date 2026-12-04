# 02. HTML Elements, Tags, Attributes and Nesting

## 1. Tags and elements
A **tag** is markup inside angle brackets. An **element** usually includes an opening tag, content, and a closing tag.

```html
<p>This is a paragraph.</p>
```

- `<p>` is the opening tag.
- `</p>` is the closing tag.
- The complete line is a paragraph element.

### Output
The browser displays: This is a paragraph.

## 2. Void elements
Void elements do not wrap content and do not have closing tags. Examples include `<img>`, `<br>`, `<hr>`, `<input>`, and `<meta>`.

## 3. Attributes
Attributes provide extra information and are written in an element's opening tag.

```html
<a href="https://example.com">Visit Example</a>
<img src="photo.jpg" alt="A mountain">
<p id="intro" class="highlight">Welcome!</p>
```

### Output
The browser displays a clickable **Visit Example** link and the paragraph **Welcome!**. The image appears if `photo.jpg` exists at that path; otherwise, its alternative text may be shown.

| Attribute | Purpose |
|---|---|
| `href` | Link destination |
| `src` | Resource location |
| `alt` | Text alternative for an image |
| `id` | Unique identifier in a page |
| `class` | Reusable name for CSS or JavaScript |
| `title` | Advisory information |

## 4. Nesting
Elements can contain other elements. Close them in the reverse order in which they were opened.

```html
<div>
  <h2>About me</h2>
  <p>I am learning <strong>HTML</strong>.</p>
</div>
```

### Output
The browser displays the heading **About me** and the sentence **I am learning HTML.** The word **HTML** appears in bold.

## 5. Parent, Child and Sibling

These terms describe the relationship between HTML elements.

### A. Parent
A **parent** is an element that directly contains another element.

```html
<div>
  <p>This is a paragraph.</p>
</div>
```

### Output
The `div` contains the paragraph. So, **div is the parent** of the `p` element.

### B. Child
A **child** is an element placed directly inside another element.

```html
<ul>
  <li>Apple</li>
  <li>Mango</li>
</ul>
```

### Output
The browser displays a bulleted list containing Apple and Mango. Both `li` elements are **children** of the `ul` element.

### C. Sibling
**Siblings** are elements that have the same parent.

```html
<div>
  <h2>My Skills</h2>
  <p>I know HTML and CSS.</p>
</div>
```

### Output
The browser displays the heading **My Skills** and the paragraph **I know HTML and CSS.** Both `h2` and `p` have the same `div` parent, so they are **siblings**.

### Easy way to remember

| Relationship | Meaning | Example |
|---|---|---|
| Parent | Contains another element directly | `div` is parent of `p` |
| Child | Is directly inside another element | `p` is child of `div` |
| Sibling | Has the same parent as another element | `h2` and `p` inside one `div` |

## 6. Global attributes
Common global attributes include `id`, `class`, `title`, `lang`, `hidden`, `tabindex`, and `data-*`.

## Good coding habits
Use lowercase tag names, quote attribute values, keep IDs unique, and nest elements correctly.