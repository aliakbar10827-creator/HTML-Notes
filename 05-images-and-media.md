# 05. HTML Images and Media

## 1. Images
Use `<img>` to display an image.

```html
<img src="images/nature.jpg" alt="Green trees beside a lake" width="600" height="400">
```

### Output
The browser displays the nature image at the specified dimensions if the file exists. The alternative text is available to screen readers and may appear if the image cannot load.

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
The browser displays the mountain image with the caption **A mountain during winter.** underneath it.

## 4. Audio
```html
<audio controls>
  <source src="audio.mp3" type="audio/mpeg">
  Your browser does not support audio.
</audio>
```

### Output
An audio player with playback controls appears. The audio plays when the user presses Play and the file is available.

## 5. Video
```html
<video controls width="640" poster="preview.jpg">
  <source src="video.mp4" type="video/mp4">
  Your browser does not support video.
</video>
```

### Output
A video player appears with controls and a preview image. The video plays when the user presses Play and the file is supported and available.

Add captions for spoken video content when appropriate.

## 6. Iframes
An iframe embeds another page or resource.

```html
<iframe src="https://example.com" title="Example website" width="600" height="400"></iframe>
```

### Output
A 600-by-400 area appears containing example.com, if the website allows itself to be embedded.

Use a descriptive title and embed only trusted content.

## Good coding habits
Compress images, use meaningful alt text, specify dimensions when known, and consider captions or transcripts for media.