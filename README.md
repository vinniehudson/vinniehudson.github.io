# vinniehudson.github.io

My portfolio site. Hand-built, no framework and no build step — five static HTML pages, one `<style>` block each, a little vanilla JS for the theme toggle, the section rail and the hero animation.

I'm a product designer. I design in Figma, build in code, and ship to live traffic — this site is one of the smaller examples of that.

## Running it

No dependencies. Open `index.html`, or serve the folder so the root-relative links behave:

```
python3 -m http.server 8000
```

## Structure

```
index.html        home — work, about, experience, testimonials, contact
about.html        long-form about, education, full experience
contact.html      contact details and what I'm looking for
work/fy.html      Fy! — product page experimentation, AI tools, design system
work/shopify.html Shopify Collective — zero to launch
img/              project imagery
cv/               CV as PDF
```

## Notes

Dark by default, light theme on a toggle, stored in `localStorage`. Tokens are CSS custom properties on `:root`; nothing hardcodes a colour. Layout is CSS grid with `auto-fit`, so there are very few media queries.

## Use

The code is here to be read, copied and pulled apart — help yourself. The written content, the project imagery and the client work shown in it are not mine to license, so please don't reuse those.
