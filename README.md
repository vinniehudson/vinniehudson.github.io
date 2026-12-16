# vinniehudson.github.io

My portfolio site. Hand-built, with no framework and no build step: static HTML pages, each with its own styles, and a little plain JavaScript for the theme switch, the phone menu and the A/B on the homepage.

I'm a product designer. I design in Figma, build in code, and ship to live traffic. This site is one of the smaller examples of that.

## Running it

No dependencies. Serve the folder and open it:

```
python3 -m http.server 8000
```

## Structure

```
index.html          home: selected work, more work, testimonials, about, experience, contact
about.html          about, education, full experience
contact.html        contact details
work/index.html     all work
work/fy.html        Fy!: product page experimentation, AI tools, design system
work/shopify.html   Shopify Collective: zero to launch
work/eporta.html    eporta: quoting inside the conversation
work/zava.html      Zava: weekly patient interviews
work/waitrose.html  Waitrose: testing and personalisation
work/weswap.html    WeSwap: brand rollout
img/                project imagery
cv/                 CV as PDF
```

## Notes

Dark by default, with a light theme on a switch that is remembered in the browser. Colours are CSS custom properties.

## Use

The code is here to be read and copied. The written content, the project imagery and the client work shown in it are not mine to license, so please don't reuse those.
