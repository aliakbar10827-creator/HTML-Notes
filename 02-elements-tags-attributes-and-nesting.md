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
. Apple
. Mango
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

**Global attributes** are attributes that can be used on most HTML elements.

| Attribute | Use |
|---|---|
| `id` | Gives an element a unique identifier |
| `class` | Gives elements a reusable group name |
| `title` | Provides extra advisory information |
| `lang` | Specifies the language of content |
| `hidden` | Hides an element |
| `tabindex` | Controls keyboard focus order |
| `data-*` | Stores custom data for scripts |

### Example of global attributes

```html
<html lang="en">
<body>
  <h1 id="main-title" class="heading" title="Main page heading">
    Welcome
  </h1>

  <p hidden>This paragraph is hidden.</p>

  <button tabindex="0" data-user-id="25">
    View user
  </button>
</body>
</html>
```

### Output
- The page language is set to English using `lang="en"`.
- The heading displays **Welcome**. It has an ID, a class, and extra title information.
- The paragraph is hidden and does not appear on the page.
- The **View user** button can receive keyboard focus. It also stores the custom value `25` in `data-user-id`.

### Remember
- An `id` should be unique on a page.
- A `class` can be used on many elements.
- `data-*` values are not displayed automatically; JavaScript can read them.
- Use `tabindex` carefully so keyboard navigation stays logical.

## Good coding habits
Use lowercase tag names, quote attribute values, keep IDs unique, and nest elements correctly.
