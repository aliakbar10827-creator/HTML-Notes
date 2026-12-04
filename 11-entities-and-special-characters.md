# 11. HTML Entities and Special Characters

## 1. What are HTML entities?
Some characters have special meaning in HTML. Character references allow those characters to be displayed as text.

## 2. Common named entities

| Entity | Display |
|---|---|
| `&lt;` | < |
| `&gt;` | > |
| `&amp;` | & |
| `&quot;` | " |
| `&apos;` | ' |
| `&nbsp;` | Non-breaking space |
| `&copy;` | © |
| `&reg;` | ® |
| `&trade;` | ™ |

## 3. Numeric character references
Characters can also be written using decimal or hexadecimal references.

```html
<p>&#169; 2026 Example</p>
<p>&#x1F600;</p>
```

### Output
The first paragraph displays **© 2026 Example**. The second displays the 😀 emoji when the browser supports that character.

## 4. Why use entities?
- To display reserved HTML characters.
- To represent characters that are difficult to type.
- To display symbols using character references.

## 5. UTF-8 encoding
For most modern webpages, include this in the document head:

```html
<meta charset="UTF-8">
```

### Output
The browser uses UTF-8 character encoding to display a wide range of letters and symbols correctly.

UTF-8 supports characters from many writing systems and is the recommended default for modern HTML documents.