# Basketball Lines

A display font that draws each letter using only the outline and seams of a basketball. Try it on team names, jersey graphics, and game-day posters.

[Download TTF](./BasketballLines-Regular.ttf) · [Download WOFF2](./BasketballLines-Regular.woff2)

![Basketball Lines in mixed case, showing España, Ññ, Niño, Basketball, and all 27 uppercase and lowercase pairs](./BasketballLines-preview.png)

## Letterforms

The font includes **A–Z, a–z, Ñ, and ñ**, plus a space. Lowercase letters use the same patterns at 80% of the uppercase diameter and share the same baseline. A short arc along the top of the ball distinguishes Ñ from N.

The preview uses cyan on a dark background. The font takes its color from your text settings.

## Desktop

Download the [TTF file](./BasketballLines-Regular.ttf), open it, and select **Install**. Choose **Basketball Lines** in your app’s font menu.

## Web

Place the [WOFF2 file](./BasketballLines-Regular.woff2) beside your stylesheet and add the following CSS.

```css
@font-face {
  font-family: "Basketball Lines";
  src: url("./BasketballLines-Regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

.team-name {
  font-family: "Basketball Lines", sans-serif;
  font-weight: 400;
  font-size: clamp(3rem, 8vw, 7rem);
}
```

```html
<h1 class="team-name">España</h1>
```

## Inspiration

The lettering is based on the [basketball alphabet shown on Bilibili](https://www.bilibili.com/video/BV18XUQzBE4B/). See the [original reference image](https://www.bilibili.com/video/BV18XUQzBE4B?comment_on=1&comment_root_id=324469115025&share_tag=s_i#reply324469115025) for the seam pattern behind each letter.
