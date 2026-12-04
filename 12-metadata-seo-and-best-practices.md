# 12. Metadata, SEO and HTML Best Practices

## 1. What is metadata?
Metadata is information about a webpage. It is placed inside the `<head>` element and is generally not shown as the main page content.

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Beginner-friendly HTML learning notes.">
  <title>HTML Notes for Beginners</title>
  <link rel="stylesheet" href="style.css">
</head>
```

### Output

<text>HTML Notes for Beginners</text>

## 2. Important metadata
- Character encoding helps display text correctly.
- Viewport metadata helps pages adapt to mobile screens.
- The title describes the page in the browser tab.
- A description can provide a short summary for search engines.

## 3. Linking CSS and JavaScript
```html
<link rel="stylesheet" href="style.css">
<script src="script.js" defer></script>
```

### Output

<text>No visible page content is created by these two tags.</text>

## 4. Basic SEO practices
- Give each page a unique, descriptive title.
- Write useful headings and page content.
- Use descriptive link text.
- Add appropriate image alternative text.
- Use semantic elements.
- Make pages mobile-friendly and fast.
- Avoid duplicate or misleading content.

## 5. HTML best-practice checklist
- [ ] Start with `<!DOCTYPE html>`.
- [ ] Set the correct document language.
- [ ] Include UTF-8 and viewport metadata.
- [ ] Use a clear page title.
- [ ] Use headings in a logical order.
- [ ] Prefer semantic elements.
- [ ] Add labels to form fields.
- [ ] Provide useful alt text for informative images.
- [ ] Keep IDs unique.
- [ ] Format code consistently.
- [ ] Test the page in a browser.

## Extra Information
SEO is not guaranteed by one tag. Helpful content, accessibility, performance, and clear structure all matter.

The `defer` attribute lets an external classic script run after HTML parsing is complete.

**Final reminder:** Write meaningful HTML first. Use CSS for design and JavaScript for behavior.
