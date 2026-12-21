# ysy2000.github.io

Source of my personal homepage: **<https://ysy2000.github.io/>** (English: <https://ysy2000.github.io/en/>)

I'm Suyeon Yoon (윤수연), an AI researcher. My work covers generative AI and multimodal models, speech and audio,
and time-series forecasting. I entered the AX department at KAIST's M.S. program in 2026, and previously worked as an AI engineer.

The site is plain HTML and CSS. There is no framework, no build step, and no Jekyll theme. GitHub Pages serves the
files as they are.

## Structure

```text
.
├── index.html               # Korean homepage (default)
├── en/
│   └── index.html           # English homepage
├── style.css                # all styles, with light/dark tokens at the top
├── LICENSE                  # MIT License (code)
├── assets/
│   └── img/
│       └── profile.jpg      # profile photo
└── README.md
```

## Preview locally

```powershell
python -m http.server 8000 --bind 127.0.0.1
```

Then open <http://127.0.0.1:8000/>.

## Updating content

Each section is marked by its `<section id="...">` tag. The Korean page and the English page have the same structure,
so **change both** when you edit content.

| To change | Where |
| --- | --- |
| Research interests | `<section id="research">` (three cards) |
| Education | `<section id="education">` |
| Selected publications | `<section id="publications">`; the full list is in the collapsible `<details>` block |
| Patents | `<section id="patents">` |
| Experience | `<section id="experience">` |
| Awards | `<section id="awards">` |
| Skills / Languages | `<section id="skills">` and `<section id="languages">` |
| Contact details | the hero line and `<section id="contact">` |
| Colors and layout | `style.css` (light palette in `:root`, dark palette in `:root[data-theme="dark"]`) |
| Profile photo | replace `assets/img/profile.jpg` (about 3:4, portrait) |

The dark/light toggle saves the choice in the browser. If the visitor has not chosen one, the page follows the
operating system setting.

When you change `style.css`, update the version number in the stylesheet link (`style.css?v=2`) so browsers do not
keep the old file.

## Deployment

GitHub Pages publishes the root of the `main` branch. A push to `main` goes live in a minute or two.

```powershell
git add -A
git commit -m "Describe the change"
git push
```

## Notes

- Personal information on this page is limited to what I chose to publish. Phone numbers are intentionally left out.
- **Code** (HTML, CSS, and the README) is under the [MIT License](LICENSE).
- **Content** (text, photo, publication and patent details) is © Suyeon Yoon. It is not covered by the MIT License.
  Please ask before reusing it.
