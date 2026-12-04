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

<p>This is a paragraph.</p>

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

<a href="https://example.com">Visit Example</a>

<p id="intro" class="highlight">Welcome!</p>

## 4. Nesting
Elements can contain other elements. Close them in the reverse order in which they were opened.

```html
<div>
  <h2>About me</h2>
  <p>I am learning <strong>HTML</strong>.</p>
</div>
```

### Output

<div>
  <h2>About me</h2>
  <p>I am learning <strong>HTML</strong>.</p>
</div>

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

<div>
  <p>This is a paragraph.</p>
</div>

### B. Child
A **child** is an element placed directly inside another element.

```html
<ul>
  <li>Apple</li>
  <li>Mango</li>
</ul>
```

### Output

<ul>
  <li>Apple</li>
  <li>Mango</li>
</ul>

### C. Sibling
**Siblings** are elements that have the same parent.

```html
<div>
  <h2>My Skills</h2>
  <p>I know HTML and CSS.</p>
</div>
```

### Output

<div>
  <h2>My Skills</h2>
  <p>I know HTML and CSS.</p>
</div>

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

<h1>Welcome</h1>

<button>View user</button>

## Extra Information
- The page language is set to English using `lang="en"`.
- The hidden paragraph does not appear on the page.
- The button can receive keyboard focus. Its custom data value is not displayed automatically.
- An `id` should be unique on a page. A `class` can be used on many elements.
- JavaScript can read custom values through an element's `dataset` property.
- Use `tabindex` carefully so keyboard navigation stays logical.

## Good coding habits
Use lowercase tag names, quote attribute values, keep IDs unique, and nest elements correctly.
