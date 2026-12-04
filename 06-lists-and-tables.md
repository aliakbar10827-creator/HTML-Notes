# 06. HTML Lists and Tables

## 1. Unordered lists
Use `<ul>` when item order does not matter.

```html
<ul>
  <li>Apple</li>
  <li>Mango</li>
  <li>Banana</li>
</ul>
```

### Output
A bulleted list appears with Apple, Mango, and Banana.

## 2. Ordered lists
Use `<ol>` when sequence matters.

```html
<ol>
  <li>Open your editor</li>
  <li>Write HTML</li>
  <li>Save the file</li>
</ol>
```

### Output
A numbered list appears in this order: 1. Open your editor, 2. Write HTML, 3. Save the file.

## 3. Description lists
```html
<dl>
  <dt>HTML</dt>
  <dd>Structures webpage content.</dd>
  <dt>CSS</dt>
  <dd>Styles webpage content.</dd>
</dl>
```

### Output
The browser displays HTML and CSS as terms, with their descriptions underneath.

## 4. Tables
Use tables for tabular data, not for page layout.

```html
<table>
  <caption>Student marks</caption>
  <thead>
    <tr><th scope="col">Name</th><th scope="col">Marks</th></tr>
  </thead>
  <tbody>
    <tr><td>Ali</td><td>90</td></tr>
    <tr><td>Sara</td><td>95</td></tr>
  </tbody>
</table>
```

### Output
A table titled **Student marks** appears with two columns, Name and Marks. It shows Ali — 90 and Sara — 95.

## 5. Table elements
- `<table>`: table container.
- `<caption>`: table title or description.
- `<thead>`: header rows.
- `<tbody>`: main data rows.
- `<tfoot>`: summary rows.
- `<tr>`: row.
- `<th>`: header cell.
- `<td>`: data cell.

Use `scope="col"` or `scope="row"` to clarify header relationships.

## Good coding habits
Add captions, use proper header cells, and keep tables simple and readable on small screens.