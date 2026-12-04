# 05. HTML Images and Media

## 1. Images
Use `<img>` to display an image.

```html
<img src="images/nature.jpg" alt="Green trees beside a lake" width="600" height="400">
```

### Output

<img src="images/nature.jpg" alt="Green trees beside a lake" width="600" height="400">

- `src`: image path or URL.
- `alt`: text alternative.
- `width` and `height`: image dimensions.
- `loading="lazy"`: lets off-screen images load later.

The `img` element is a void element and has no closing tag.

## 2. Alternative text
Write useful `alt` text when an image communicates information. For a purely decorative image, use `alt=""` so assistive technology can skip it.

## 3. Figure and caption
```html
<figure>
  <img src="mountain.jpg" alt="Snow-covered mountain">
  <figcaption>A mountain during winter.</figcaption>
</figure>
```

### Output

<figure>
  <img src="mountain.jpg" alt="Snow-covered mountain">
  <figcaption>A mountain during winter.</figcaption>
</figure>

## 4. Audio
```html
<audio controls>
  <source src="audio.mp3" type="audio/mpeg">
  Your browser does not support audio.
</audio>
```

### Output

<audio controls>
  <source src="audio.mp3" type="audio/mpeg">
  Your browser does not support audio.
</audio>

## 5. Video
```html
<video controls width="640" poster="preview.jpg">
  <source src="video.mp4" type="video/mp4">
  Your browser does not support video.
</video>
```

### Output

<video controls width="640" poster="preview.jpg">
  <source src="video.mp4" type="video/mp4">
  Your browser does not support video.
</video>

Add captions for spoken video content when appropriate.

## 6. Iframes
An iframe embeds another page or resource.

```html
<iframe src="https://example.com" title="Example website" width="600" height="400"></iframe>
```

### Output

<iframe src="https://example.com" title="Example website" width="600" height="400"></iframe>

Use a descriptive title and embed only trusted content.

## Good coding habits
Compress images, use meaningful alt text, specify dimensions when known, and consider captions or transcripts for media.
