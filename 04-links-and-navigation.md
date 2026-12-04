# 04. HTML Links and Navigation

## 1. Anchor element
The `<a>` element creates a hyperlink. Its `href` attribute specifies the destination.

```html
<a href="https://example.com">Visit Example</a>
```

### Output

<a href="https://example.com">Visit Example</a>

## 2. Different link destinations
```html
<a href="about.html">About</a>

<a href="#contact">Go to Contact</a>
<section id="contact"><h2>Contact</h2></section>

<a href="mailto:hello@example.com">Send email</a>
<a href="tel:+1234567890">Call us</a>
```

### Output

<a href="about.html">About</a>

<a href="#contact">Go to Contact</a>
<section id="contact"><h2>Contact</h2></section>

<a href="mailto:hello@example.com">Send email</a>

<a href="tel:+1234567890">Call us</a>

## 3. Open in a new tab
```html
<a href="https://example.com" target="_blank" rel="noopener noreferrer">
  Open Example in a new tab
</a>
```

### Output

<a href="https://example.com" target="_blank" rel="noopener noreferrer">Open Example in a new tab</a>

Use `rel="noopener noreferrer"` with `target="_blank"` as a safe default.

## 4. Navigation menu
Use `<nav>` to group major navigation links.

```html
<nav aria-label="Main navigation">
  <a href="index.html">Home</a>
  <a href="about.html">About</a>
  <a href="contact.html">Contact</a>
</nav>
```

### Output

<nav aria-label="Main navigation">
  <a href="index.html">Home</a>
  <a href="about.html">About</a>
  <a href="contact.html">Contact</a>
</nav>

## 5. Useful attributes
- `href`: destination.
- `target`: where to open the destination.
- `rel`: relationship and security hints.
- `download`: suggests downloading a linked resource.

## Good coding habits
Write descriptive link text, check that destinations work, and use a button for an action rather than pretending an action is navigation.
