# Sex and Gender: What Is the Difference?

An illustrated one-page website on two words: **sex**, which belongs to nature, and **gender**, which belongs to grammar.

Everything is in a single `index.html`: plain HTML, CSS and JavaScript, with no build step and no dependencies to install. The illustrations are SVG, and the seed and egg scene is drawn on a canvas.

## Sections

- **Nature:** plates of the organs, an animated seed and egg drawn to one scale, and nine months in the womb
- **Bones:** one slider changes the pelvis, skull and thigh from man to woman
- **Custom:** dress, manners and station, with three acted scenes
- **Grammar:** eight nouns that change shape by gender in English, French, German, Spanish and Latin
- **Difference:** a side-by-side comparison and a six-question test

Squares and blue stand for man, circles and pink for woman, and triangles and gold for words.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publish with GitHub Pages

1. Go to **Settings > Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Pick `main` and `/ (root)`, then save.

Once the site has its final address, add a `<link rel="canonical">` tag and an `og:image` tag to the `<head>`.

## Notes

- Fonts are Source Serif 4 and Figtree, loaded from Google Fonts. Without a connection, the page falls back to system fonts.
- Animations stop for visitors who have reduced motion turned on.
- The drawings are illustrations, not medical plates.

## References for the drawings

- [Uterus, Radiopaedia](https://radiopaedia.org/articles/4570)
- [Sperm cell dimensions, Taylor & Francis](https://www.taylorfrancis.com/books/9780429257094/chapters/10.4324/9781482274103-20)
- [Human oocyte measurements, Zygote](https://resolve.cambridge.org/core/journals/zygote/article/human-oocyte-cytometry-and-fertilisation-rate-after-subzonal-insemination/1A02AF9E73520A3F2472DA2C88D4A24C)
