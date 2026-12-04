# 10. HTML Attributes and Accessibility

## 1. Global attributes

| Attribute | Use |
|---|---|
| `id` | Unique identifier |
| `class` | Reusable group name |
| `title` | Advisory information |
| `lang` | Language of content |
| `hidden` | Hides content from normal rendering |
| `tabindex` | Controls keyboard focus behavior |
| `data-*` | Custom data for scripts |

## 2. Custom data attributes
```html
<button data-product-id="42">View product</button>
```
JavaScript can read custom data through an element's `dataset` property.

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

Prefer native HTML first. ARIA does not automatically add keyboard behavior or make an incorrectly built control accessible.

## 5. Keyboard access
Use real links for navigation and real buttons for actions. Ensure interactive controls can be reached and operated using a keyboard.

### Remember
Accessibility should be part of the page design from the beginning.