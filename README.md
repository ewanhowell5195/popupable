# popupable

A lightweight, zero-dependency lightbox library using modern JavaScript and CSS.
Just add `data-popupable` to any image!

[![npm version](https://badge.fury.io/js/popupable.svg)](https://www.npmjs.com/package/popupable)
[![jsDelivr](https://data.jsdelivr.com/v1/package/npm/popupable/badge)](https://www.jsdelivr.com/package/npm/popupable)
[![License: MPL 2.0](https://img.shields.io/badge/License-MPL_2.0-brightgreen.svg)](https://opensource.org/licenses/MPL-2.0)

[**Live Demo**](https://popupable.ewanhowell.com/)

## Features

* No dependencies
* Animates open from the element's original position
* Multiple built-in animation styles, with support for custom ones
* Works with mouse, touch, and keyboard
* Gallery groups with swipe, scroll, keyboard, and button navigation
* Supports images, videos, and live-mirrored canvases
* Thumbnail strip and image counter
* Compare two images with a draggable slider
* Pinch-to-zoom on touch, with optional click/tap-to-zoom support
* Checkerboard background for transparent images
* Attribute inheritance - set options on a parent to apply to all children
* Customizable via CSS variables
* Works in Vue, React, Svelte, and more

## Quick Start

### Install via npm
```bash
npm install popupable
```

```js
import "popupable/styles.css"
import "popupable"
```

### Or use via CDN
https://www.jsdelivr.com/package/npm/popupable

### Add popups to your images

```html
<img src="photo.jpg" data-popupable>
<img src="thumbnail.jpg" data-popupable data-popupable-src="full-res.jpg">
<img src="photo.jpg" data-popupable data-popupable-title="Sunset" data-popupable-description="Taken in July 2024">
```

Close by clicking again, or pressing Escape, Backspace, or Delete.

## Settings

| Attribute | Description |
|---|---|
| `data-popupable` | Required. Marks an image as openable. Optionally set a value to give the popup a CSS `id`. |
| `data-popupable-src="url"` | A different image to display when the popup is open, e.g. a higher resolution version. |
| `data-popupable-compare="url"` | An image to compare this one with, using a draggable slider. See [Image comparison](#image-comparison). |
| `data-popupable-title="text"` | Title text shown alongside the image. |
| `data-popupable-description="text"` | Description text shown alongside the image. |
| `data-popupable-content="selector"` | Element whose markup is shown as the popup content: an id (with or without `#`), a CSS selector, or the keywords `next`/`prev` for the next/previous sibling element. Replaces `data-popupable-title` and `data-popupable-description` when present. |
| `data-popupable-fixed-content-height` | Sizes the content area to the tallest content in the group so it doesn't resize while navigating. Content is vertically centered within it. |
| `data-popupable-transparent` | Shows a checkerboard background behind transparent images. |
| `data-popupable-maintain-aspect` | Uses the element's rendered aspect ratio instead of the image's natural dimensions. |
| `data-popupable-no-upscale` | Prevents the popup from scaling the image beyond its native resolution. |
| `data-popupable-zoomable` | Enables click/tap-to-zoom and scroll wheel zoom. |
| `data-popupable-anim="name"` | Sets the open/close animation style. |
| `data-popupable-group="name"` | Groups images into a navigable gallery. Can be placed on a container element to group all `data-popupable` children. |
| `data-popupable-looping` | Makes a group loop: next from the last item goes back to the first, and prev from the first goes to the last. |
| `data-popupable-counter` | Shows a "1 / N" counter when in a group. |
| `data-popupable-thumbnails` | Shows a thumbnail strip when in a group. |
| `data-popupable-thumb="url"` | Image to use for this element in the thumbnail strip. Falls back to `data-popupable-src` and then `src`. Useful for serving a small thumbnail image instead of letting the strip render the full popup source, which keeps the strip lightweight even with many large images. |
| `data-popupable-order="..."` | Controls the order of UI elements. |
| `data-popupable-type="image\|video"` | Forces popupable to treat the source as an image or video regardless of its tag name or file extension. |
| `data-popupable-poster="url"` | Poster image to show before a video has loaded. Also used as the placeholder for video thumbnails. |
| `data-popupable-attr="..."` | Comma-separated list of properties to set on the `<video>` element. See [Videos](#videos). |

### Inheritance

All `data-popupable-*` attributes except `data-popupable` itself are **inherited**. If an attribute isn't on the element, popupable walks up the DOM tree to find it on a parent. This lets you set options once on a container instead of repeating them on every child.

Set an attribute to `"false"` to explicitly unset an inherited value:

```html
<div data-popupable-anim="pop" data-popupable-counter data-popupable-thumbnails>
  <img src="photo1.jpg" data-popupable>
  <img src="photo2.jpg" data-popupable data-popupable-counter="false">
</div>
```

Attributes on `<body>` or `<html>` act as site-wide defaults:

```html
<body data-popupable-looping data-popupable-order="content,image,counter,thumbnails">
```

## Advanced Usage

### Non-image elements

Any element can be made popupable. Use `src` or `data-popupable-src` to specify the image to display:

```html
<div src="photo.jpg" style="background-image: url(photo.jpg)" data-popupable></div>
<div style="background-image: url(photo.jpg)" data-popupable data-popupable-src="photo.jpg"></div>
```

### Hi-res source

Use `data-popupable-src` to display a different (e.g. higher resolution) image when the popup is open:

```html
<img src="thumbnail.jpg" data-popupable data-popupable-src="full-res.jpg">
```

### Image comparison

Use `data-popupable-compare` to compare the image with another one. The image is shown on the right of the handle, and the one it is compared with on the left:

```html
<img src="after.jpg" data-popupable data-popupable-compare="before.jpg">
```

Drag the handle to move it, or focus it and use `←`, `→`, `Home`, and `End`. It works with zoom and in galleries. The compared image fills the same area, and is cropped if its shape is different. It has no effect on videos.

### Transparent images

Add `data-popupable-transparent` to show a checkerboard background behind transparent images:

```html
<img src="icon.png" data-popupable data-popupable-transparent>
```

### Maintain aspect ratio

By default, the popup size is calculated from the image's natural dimensions. Add `data-popupable-maintain-aspect` to use the element's rendered aspect ratio instead, which is useful when the image is cropped or stretched via CSS:

```html
<img src="photo.jpg" data-popupable data-popupable-maintain-aspect>
```

### Prevent upscaling

Add `data-popupable-no-upscale` to prevent the popup from scaling the image beyond its native resolution:

```html
<img src="pixel-art.png" data-popupable data-popupable-no-upscale>
```

### Videos

popupable supports videos in the same gallery flow as images. A source is treated as a video if any of these are true:

* The element is a `<video>` tag.
* The URL ends in one of: `.mp4`, `.m4v`, `.webm`, `.ogv`, `.mov`, `.3gp`, `.m3u8`, `.flv`.
* `data-popupable-type="video"` is set on the element (or inherited from a parent).

Use `data-popupable-type` explicitly when the tag/extension doesn't match what you actually want — for example, when the URL doesn't reveal the underlying format (a proxied URL, a query-string-only URL), or when you want to force a `<video>` element or a `.mp4`-extensioned URL to be rendered as an image:

```html
<!-- Force video on a URL that doesn't end with a video extension -->
<div data-popupable data-popupable-type="video" src="/video/clip"></div>

<!-- Force image on a URL or tag that would otherwise be detected as video -->
<div data-popupable data-popupable-type="image" src="/render/clip.mp4"></div>
```

#### Poster images

Add `data-popupable-poster` to provide a still image to show before the video has loaded:

```html
<video src="clip.mp4" poster="clip.jpg" data-popupable></video>
<div data-popupable data-popupable-type="video" src="/video/clip" data-popupable-poster="/preview/clip.jpg"></div>
```

If the source is a `<video>` element, its `poster` attribute is also used automatically.

> **Recommended for large galleries.** When a video has a poster, popupable uses an `<img>` for its thumbnail strip entry instead of a `<video>`. Posters load much faster than a video's metadata range request, especially across many thumbnails at once, so the strip fills in quickly even with hundreds of items.

#### Passing attributes to the `<video>` element

Use `data-popupable-attr` to set properties on the underlying `<video>` element. The value is a comma-separated list of `name` or `name=value` pairs. Values are parsed as `true`/`false`, numbers, or strings.

Names are JavaScript property names (e.g. `playbackRate`, `playsInline`, `disablePictureInPicture`). They are matched case-insensitively, so both the camelCase property style and the lowercase HTML-attribute style (`playsinline`, `disablepictureinpicture`) are supported.

```html
<!-- Hide the controls bar -->
<div data-popupable data-popupable-type="video" data-popupable-attr="controls=false" src="/video/clip"></div>

<!-- Autoplay muted, looping, at 1.5x speed -->
<div data-popupable data-popupable-type="video" data-popupable-attr="muted,loop,autoplay,playbackRate=1.5" src="/video/clip"></div>
```

`data-popupable-attr` is inherited, so you can set defaults on a group container.

Notes on `controls`:

* By default, videos get `controls=true` when opened.
* If `controls` is mentioned in `data-popupable-attr` (e.g. `controls`, `controls=true`, `controls=false`), that explicit value is respected.
* `data-popupable-zoomable` always forces `controls=false`, regardless of `data-popupable-attr`, because zoomable mode uses click and scroll for zoom/pan.

Videos are always rendered with `playsInline`.

### Custom HTML content

`data-popupable-title` and `data-popupable-description` render as plain text. For styled captions (bold text, links, custom markup), point `data-popupable-content` at an element. The element is cloned into the popup's content area, replacing the title and description.

The value is matched by id first, then as a CSS selector, so `photo-caption` and `#photo-caption` both work:

```html
<img src="photo.jpg" data-popupable data-popupable-content="photo-caption">

<template id="photo-caption">
  <div class="popupable-title">Sunset over <em>Santorini</em></div>
  <div class="popupable-description">Shot on a <strong>Canon R5</strong> - <a href="/gallery">more photos</a></div>
</template>
```

Or use the keyword `next` to pull content from the next DOM element, or `prev` for the previous one. The source element is automatically hidden on the page:

```html
<img src="photo.jpg" data-popupable data-popupable-content="next">
<div>
  <div class="popupable-title">Sunset over <em>Santorini</em></div>
  <div class="popupable-description">With <strong>bold</strong> and <a href="/gallery">links</a></div>
</div>
```

Notes:

* A `<template>` is the cleanest source since it never renders on the page. Any other element also works: hide it with the `hidden` attribute or an inline `display: none`; both are stripped from the clone so it shows inside the popup.
* **Frameworks that compile templates (e.g. Vue) treat `<template>` as their own construct** and strip its children, leaving an empty element in the DOM. Inside a Vue component, use a hidden element (`<div hidden>`) instead, or declare the `<template>` in `index.html` outside the app's render tree.
* Reusing the `popupable-title` and `popupable-description` classes inside your markup gives it the same styling as the plain-text attributes, but any markup works.
* The element is cloned, so event listeners attached to the source with `addEventListener` do not carry over.
* Like all attributes it inherits, so a group container can set shared content, and individual items can override it or opt out with `data-popupable-content="false"`.

### Fixed content height

By default the content area resizes (with a transition) to fit each item's title/description/content as you navigate a gallery. Add `data-popupable-fixed-content-height` to size it once to the tallest content in the group instead, so the image area stays put while browsing. Content is vertically centered in the fixed area:

```html
<div data-popupable-group="holiday" data-popupable-fixed-content-height>
  <img src="photo1.jpg" data-popupable data-popupable-description="Short caption">
  <img src="photo2.jpg" data-popupable data-popupable-description="A much longer caption that wraps onto multiple lines">
</div>
```

### Canvases

`<canvas>` elements are supported directly, no attributes needed beyond `data-popupable`:

```html
<canvas width="800" height="450" data-popupable></canvas>
```

The popup shows a **live mirror** of the canvas: anything drawn to it while the popup is open (animations, games, charts) is reflected in the popup in real time. Gallery thumbnails for canvases are live mirrors too.

Mirrors only redraw while actually visible: off-screen gallery slides pause until they slide into view, and thumbnails update at a reduced rate and pause entirely when scrolled out of the strip.

`data-popupable-src` works the same as on images: the canvas mirror is used for the seamless expand animation, and the alternate source loads in on top:

```html
<canvas width="320" height="180" data-popupable data-popupable-src="full-res.png"></canvas>
```

Canvases can be grouped and mixed freely with images and videos in galleries.

### Zoom

All images support pinch-to-zoom. Add `data-popupable-zoomable` to also enable tap/click-to-zoom and scroll wheel zoom:

```html
<img src="map.jpg" data-popupable data-popupable-zoomable>
```

When zoomed in, pan by dragging and zoom in/out with the scroll wheel. Click the image or background, or pinch back to scale 1, to unzoom. A close button also appears in the corner when `data-popupable-zoomable` is set.

### Groups / Galleries

Group multiple images together with `data-popupable-group`. Users can navigate with arrow buttons, swipe gestures, scroll wheel, or keyboard shortcuts.

Place `data-popupable-group` directly on elements or on a container to group all `data-popupable` children:

```html
<!-- On each element -->
<img src="photo1.jpg" data-popupable data-popupable-group="holiday">
<img src="photo2.jpg" data-popupable data-popupable-group="holiday">
<img src="photo3.jpg" data-popupable data-popupable-group="holiday">

<!-- Or on a container (inherited) -->
<div data-popupable-group="holiday">
  <img src="photo1.jpg" data-popupable>
  <img src="photo2.jpg" data-popupable>
  <img src="photo3.jpg" data-popupable>
</div>
```

#### Looping

Add `data-popupable-looping` to make a gallery wrap around: navigating next from the last item flies back to the first, and prev from the first flies to the last. The arrow buttons never disable. Like other attributes it can go on the group container:

```html
<div data-popupable-group="holiday" data-popupable-looping>
  <img src="photo1.jpg" data-popupable>
  <img src="photo2.jpg" data-popupable>
  <img src="photo3.jpg" data-popupable>
</div>
```

### Counter and thumbnails

Add `data-popupable-counter` and/or `data-popupable-thumbnails` to show those UI elements in a gallery. These inherit, so placing them on the group container applies them to all members:

```html
<div data-popupable-group="holiday" data-popupable-counter data-popupable-thumbnails>
  <img src="photo1.jpg" data-popupable>
  <img src="photo2.jpg" data-popupable>
  <img src="photo3.jpg" data-popupable>
</div>
```

### Custom UI order

Control the order of UI elements around the image with `data-popupable-order`. The `image` token marks where the image sits; everything before it goes in the header, everything after goes in the footer.

```html
<!-- Counter above image, thumbnails and content below -->
<img data-popupable data-popupable-order="counter,image,thumbnails,content">
```

Default order: `counter,image,content,thumbnails`

### Keyboard navigation

| Keys | Action |
|---|---|
| `→` `↓` `Page Down` `D` `S` | Next image |
| `←` `↑` `Page Up` `A` `W` | Previous image |
| `Home` | First image |
| `End` | Last image |
| `1`–`9` | Jump to image by number |

### Large galleries

popupable is designed to handle galleries with many items. Only the slides near the active one are kept loaded; the rest are unloaded automatically and shown as a blurred-gradient placeholder until you scroll back to them. Prefetching adjusts as you drag, so slides you scroll onto are loaded by the time they reach view.

### Custom IDs

Set the value of `data-popupable` to give the popup a CSS `id`, useful for per-popup styling. In a gallery, the `id` updates as you navigate, so each image can have its own style:

```html
<img src="red.jpg"   data-popupable="theme-red"   data-popupable-group="themed">
<img src="green.jpg" data-popupable="theme-green" data-popupable-group="themed">
<img src="blue.jpg"  data-popupable="theme-blue"  data-popupable-group="themed">
```

```css
#theme-red   { --popupable-background: #3a0000cc; }
#theme-green { --popupable-background: #003a00cc; }
#theme-blue  { --popupable-background: #00003acc; }
```

### Animation styles

Use `data-popupable-anim` to choose an open/close animation style. The default is `expand`.

| Value | Description |
|---|---|
| `expand` | Expands from the image's original position (default) |
| `pop` | Scales up from a slightly smaller version at the final position |
| `line` | Expands vertically from a thin horizontal line at the center, like a CRT TV powering on |
| `float` | Fades in while rising upward into position |

```html
<img src="photo.jpg" data-popupable data-popupable-anim="line">
```

The popup container receives a `popupable-anim-{name}` class (e.g. `popupable-anim-float`), which can be used to apply custom CSS for that animation style.

#### Styling the source while its popup is open

While a popup is open, popupable marks the source element it was opened from so you can style it:

| Class | Applied when | Effect |
|---|---|---|
| `popupable-hide` | The animation has `hideSource` (built-in: `expand`) | Hides the source with `visibility: hidden` so it doesn't show behind the popup |
| `popupable-source-open` | The animation does **not** have `hideSource` (built-in: `pop`, `line`, `float`) | No built-in styling. A hook for you to style the still-visible source however you like |

The two are mutually exclusive: a source gets exactly one of them depending on the animation. They are added when the popup starts opening and removed when it finishes closing. In a gallery the class stays on the element the popup was opened from; it does not move as you navigate.

`popupable-source-open` lets you react to the still-visible source. For example, dim it while its `line` popup is open:

```css
.popupable-source-open { opacity: 0.4; transition: opacity 0.2s; }
```

#### What's inherited from the source element

Animations with `styles: true` (built-in: `expand`) copy the following from the source element to the popup clone at open, then transition them away as it grows:

* `border-radius`
* `border`
* `outline`
* `box-shadow`
* Effective `opacity` (cumulative through ancestors, so a thumbnail inside a half-transparent wrapper inherits the combined opacity). If the animation also has `fade: true`, opacity inheritance is skipped so the fade goes from `0`.

Only `opacity` is copied when `object-fit` leaves empty space around the image.

This is what makes the open animation feel continuous with the page. Animations without `styles: true` (built-ins: `pop`, `line`, `float`) skip this so they don't carry decorations they don't need.

#### Custom animation styles

Register your own animation style by adding an object to `window.popupableAnimTypes`. The object must have a `position` method that receives the original element and the final expanded rect, and returns the starting rect for the open animation (which is also the ending rect for close). Additional static flags control the animation behaviour.

| Property | Type | Description |
|---|---|---|
| `position(el, rect)` | function | Returns `{ top, left, width, height }` for the start of the open animation |
| `styles` | boolean | Copies border-radius, border, outline, box-shadow, and effective opacity from the element to the popup clone, then transitions them out |
| `fade` | boolean | Fades opacity in/out alongside the geometry. Overrides the opacity inheritance from `styles` so the animation always fades from `0`. |
| `crossfade` | boolean | Crossfades between the thumbnail and alternate source image as it opens |
| `hideSource` | boolean | Hides the original element while the popup is open |
| `close` | object | Optional close-time fallback, see below |

If your `position` reads from the original element, the close animation can break when the element is no longer where the popup opened from:

* It became `display: none`
* It was removed from the DOM
* It scrolled out of view
* It got clipped by an `overflow` container

Provide a `close` rule to fall back to a source-independent animation in that case:

| `close` property | Type | Description |
|---|---|---|
| `condition(original)` | function | Return `true` if this animation is still valid for the close. If it returns `false`, the `fallback` animation is used to close instead. |
| `fallback` | string | Name of the animation to close with when `condition` returns `false`. Should be a source-independent style (`pop`, `line`, `float`). The fallback runs directly; its own `close.condition` is not evaluated. |

The built-in `expand` style uses this to fall back to `pop` when the source element isn't visible at close time.

```js
window.popupableAnimTypes.myAnim = {
  fade: true,
  position(original, rect) {
    return {
      top: rect.top + rect.height / 2,
      left: rect.left,
      width: rect.width,
      height: 0
    }
  }
}
```

### Opening from code

Use `popupable.open(items, options)` to open images without any markup. Pass an array to open a gallery, or a single item to open it on its own:

```js
popupable.open({ src: "photo.jpg", title: "Sunset" })

popupable.open([
  { src: "photo1.jpg", thumb: "photo1-small.jpg" },
  { src: "photo2.jpg", title: "Sunset", description: "Taken in July 2024" },
  { src: "after.jpg", compare: "before.jpg" },
  document.querySelector("#photo")
], { index: 1, from: thumbnail, counter: true, thumbnails: true })
```

An item is an object with a `src`, or an element. Call it from a `click` listener rather than `pointerdown` or `mousedown`, or releasing the button will land on the popup.

Any [setting](#settings) can be set on an item, or in the options to apply to every item. Names are the attribute without `data-popupable-`, in camelCase: `data-popupable-no-upscale` is `noUpscale`. Use `true` and `false` for settings without a value. `id` sets the [custom ID](#custom-ids). `content` also takes an element.

| Option | Description |
|---|---|
| `index` | Which item to open first. Defaults to `0`. |
| `from` | Element to animate from, usually the clicked thumbnail. It also receives the [events](#events). Without one, `expand` becomes `pop`, and events fire on `document`. |
| `root` | An open shadow root to put the popup in. See [Isolating from the page](#isolating-from-the-page). |
| `captureKeys` | Stops the page from seeing key presses while the popup is open. Load popupable before the page's own scripts (`document_start` in a browser extension), or listeners they add to `window` still run first. |

It returns an object for controlling the popup:

| Member | Description |
|---|---|
| `append(items)` | Adds an item, or an array of them, to the end of the gallery. |
| `goTo(index)` | Switches to an item in the gallery. |
| `close()` | Closes the popup. |
| `index` | Index of the current item. |
| `length` | Number of items. |
| `element` | The popup container element. |
| `closed` | Whether the popup has closed. |

`append()` can be used to load more as the end gets close:

```js
const popup = popupable.open(images, { counter: true })

document.addEventListener("popupable:switch", async () => {
  if (!popup.closed && popup.index === popup.length - 1) popup.append(await loadMore())
})
```

#### Isolating from the page

On a page whose CSS you don't control, such as from a browser extension, put the popup in a shadow root with its own copy of the stylesheet:

```js
const host = document.createElement("div")
host.style.all = "initial"
const root = host.attachShadow({ mode: "open" })
const link = document.createElement("link")
link.rel = "stylesheet"
link.href = "popupable.min.css"
root.append(link)
document.documentElement.append(host)

popupable.open(images, { root, captureKeys: true })
```

Set [CSS variables](#customization) and the font on the host element.

### Events

popupable dispatches CustomEvents on the source element a popup was opened from:

| Event | Fired when |
|---|---|
| `popupable:open` | The element's popup starts opening. Also fires again if a closing popup is reopened before its close animation finishes. |
| `popupable:switch` | A gallery navigates to another item. Fires on the element switched **to**; `detail.previous` is the element switched from and `detail.index` is the new index. |
| `popupable:close` | The popup has fully closed and been removed from the DOM. |

All events bubble and cross shadow DOM boundaries, so they can also be listened for on `document`. `event.target` is the relevant source element and `event.detail.popup` is the popup container element.

```js
document.addEventListener("popupable:open", e => {
  console.log("popup opened from", e.target)
})

document.addEventListener("popupable:switch", e => {
  console.log("switched to", e.target, "from", e.detail.previous)
})

document.addEventListener("popupable:close", e => {
  console.log("popup closed", e.detail.popup)
})
```

`popupable:open` and `popupable:close` always fire on the element the popup was opened from, even after navigating a gallery. `popupable:switch` fires once per navigation action: a fling that skips multiple items fires a single event for the item landed on, with `detail.previous` being the item the fling started from.

### Shadow DOM

popupable works inside open shadow roots out of the box. Clicks, attribute inheritance, and gallery grouping all cross shadow boundaries. Place `data-popupable-*` attributes on any ancestor and they will inherit into images inside shadow DOM.

What can't be auto-injected before a popup first opens is document-level CSS, because it doesn't reach into shadow roots: the hover cursor, and the auto-hiding of `next`/`prev` content sources. Add this to any shadow root that hosts popupable elements:

```css
[data-popupable], [data-popupable] * { cursor: pointer }
[data-popupable-content="next"] + *, *:has(+ [data-popupable-content="prev"]) { display: none }
```

Closed shadow roots (`mode: "closed"`) are not supported from the outside. To use popupable inside a closed shadow root, load it from within that root yourself so it has direct access to the contents.

## Customization

Popups can be styled using CSS variables:

```css
:root {
  /* Overlay */
  --popupable-background: #000B;        /* Backdrop color */
  --popupable-blur: 6px;                /* Backdrop blur amount */

  /* UI elements (header, footer, buttons) */
  --popupable-ui-background: #0008;     /* Header/footer/button background */
  --popupable-text-color: #fff;         /* Text and icon color */

  /* Spacing */
  --popupable-screen-padding: 40px;     /* Minimum gap between image and viewport edge */

  /* Animation */
  --popupable-open-duration: .25s;      /* Open/close transition duration */
  --popupable-open-easing: ease;        /* Open/close transition easing */
  --popupable-switch-duration: .25s;    /* Gallery navigation transition duration */
  --popupable-switch-easing: ease;      /* Gallery navigation transition easing */
  --popupable-zoom-duration: .25s;      /* Zoom in/out transition duration */
  --popupable-zoom-easing: ease;        /* Zoom in/out transition easing */
}
```

## How it works

popupable uses a clone-and-expand technique:

1. **Clones the image** at its exact on-screen position and size
2. **Hides the original** and appends the clone as a fixed overlay
3. **Animates the clone** to fill the viewport, respecting aspect ratio and padding
4. **On close**, reverses the animation back to the original position, then removes the overlay

This gives a seamless visual transition with no layout shifts.

## License

[MPL-2.0](LICENSE) © [Ewan Howell](https://ewanhowell.com/)