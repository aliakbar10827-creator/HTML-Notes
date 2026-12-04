# 10. HTML Attributes and Accessibility

## 1. Global attributes

**Global attributes** are attributes that can be used on most HTML elements.

| Attribute | Use | Example |
|---|---|---|
| `id` | Unique identifier | `id="header"` |
| `class` | Reusable group name | `class="card"` |
| `title` | Extra advisory information | `title="More information"` |
| `lang` | Language of content | `lang="en"` |
| `hidden` | Hides an element | `hidden` |
| `tabindex` | Controls keyboard focus order | `tabindex="0"` |
| `data-*` | Custom data for scripts | `data-product-id="42"` |

### Example of global attributes

```html
<html lang="en">
<body>
  <h1 id="page-title" class="main-heading" title="Welcome heading">
    My Website
  </h1>

  <p hidden>This text is hidden.</p>

  <button tabindex="0" data-product-id="42">
    View product
  </button>
</body>
</html>
```

### Output

<h1>My Website</h1>
<button>View product</button>

## 2. Custom data attributes

```html
<button data-product-id="42">View product</button>
```

### Output

<button>View product</button>

## 3. Accessibility basics

- Use semantic HTML elements.
- Add meaningful alternative text to informative images.
- Associate labels with form controls.
- Keep heading levels logical.
- Use descriptive link text.
- Make interactive controls keyboard accessible.
- Ensure sufficient text and background contrast.
- Give iframes descriptive titles.

## 4. ARIA attributes

ARIA can provide accessibility information when native HTML does not provide what is needed.

```html
<nav aria-label="Main navigation">
  <a href="/">Home</a>
</nav>

<button aria-expanded="false" aria-controls="menu">
  Menu
</button>
```

### Output

<nav aria-label="Main navigation">
  <a href="/">Home</a>
</nav>

<button>Menu</button>

## 5. Keyboard access

Use real links for navigation and real buttons for actions. Ensure interactive controls can be reached and operated using a keyboard.

## Extra Information

- The document language is set to English by `lang="en"`.
- The heading has an ID, a class, and a title. The hidden paragraph does not appear in the browser.
- The `View product` button stores the custom product ID `42`. The value is not displayed automatically.
- Use a different `id` for each element that needs an ID on the same page. The same `class` can be used on many elements.
- The `title` attribute can provide extra information, but it should not replace visible instructions or accessible labels.
- Use `tabindex="0"` to make a non-interactive element focusable only when there is a good reason. Prefer native buttons and links for interactive actions.
- JavaScript can read custom data through an element's `dataset` property.
- ARIA labels provide extra information to assistive technology. They do not create visible design or menu behavior by themselves.
- Prefer native HTML first. ARIA does not automatically add keyboard behavior or make an incorrectly built control accessible.
- Accessibility should be part of the page design from the beginning.
