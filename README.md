# Marmelade

One-page website for the Marmelade studio: map with parking, the 2nd floor plan, photos of the hall and the base, and the price list for services and studio rental with a price calculator.

Source: Sami's InDesign design (PDF, 1920 × 8000 px).

## Structure

- `index.html`: the whole page (HTML, CSS and a short script that calculates the price list)
- `img/`: WebP images, each in two widths (1200 and 2400 px). `mapa` and `pudorys` come from the PDF; `photo-01` to `photo-09` are the December 2026 photos (source files `E_MARMELADE_01` to `E2_MARMELADE_09`, converted from Adobe RGB to sRGB)
- `fonts/Vabedo.ttf`: price list typeface (wepfont.com)

The logo is a vector path inlined in `index.html`.

## Preview

No build step and no dependencies. Run a local server:

```bash
python3 -m http.server 8000
```

and open http://localhost:8000.

## Open questions

- The Unit column in the price list is empty. Add units, or remove the column?
- Contact: the page has the email and Instagram. Add the address or a phone number?
- Vabedo licence for web use.
- Hosting and domain.
