# 01. HTML Introduction and Document Structure

## 1. What is HTML?
**HTML** stands for **HyperText Markup Language**. It is the standard markup language used to define the structure and meaning of webpage content.

HTML describes headings, paragraphs, links, images, lists, tables, forms, and page sections. It is a markup language, not a programming language.

- **HTML:** structure and meaning
- **CSS:** design and layout
- **JavaScript:** behavior and interactivity

## 2. Basic HTML document
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Webpage</title>
</head>
<body>
  <h1>Hello, world!</h1>
  <p>Welcome to my first webpage.</p>
</body>
</html>
```

### Output
The browser tab shows **My First Webpage**. The page displays a large heading, **Hello, world!**, followed by the paragraph, **Welcome to my first webpage.**

## 3. Explanation of the structure

| Part | Purpose |
|---|---|
| `<!DOCTYPE html>` | Declares a modern HTML document. |
| `<html>` | Root element of the page. |
| `<head>` | Contains metadata and linked resources. |
| `<meta charset="UTF-8">` | Sets character encoding. |
| Viewport meta tag | Helps the page fit mobile screens. |
| `<title>` | Sets the browser-tab title. |
| `<body>` | Contains the page content. |

## 4. HTML comments
Comments are developer notes and are not displayed as normal page content.

```html
<!-- This is a comment -->
<h1>My Website</h1>
```

### Output
The browser displays **My Website** as a heading. The comment is not visible on the webpage.

## 5. What is the DOM?
The browser reads HTML and builds a tree-like representation called the **Document Object Model (DOM)**. JavaScript can use the DOM to access and change page elements.

## 6. Good habits
- Put the doctype at the beginning.
- Set the correct page language.
- Include character encoding and viewport metadata.
- Give every page a meaningful title.
- Indent nested elements consistently.

### Quick revision
HTML defines the page structure; the browser parses it and creates the DOM.