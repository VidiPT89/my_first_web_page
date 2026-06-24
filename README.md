# ⚽ My First Web Page — Estoril Praia FC Themed Website

> A multi-section single-page website dedicated to Estoril Praia football club, built with pure HTML and CSS.

This is my first real attempt at building a complete, structured website from scratch. The page features a full layout with header, navigation bar, six content sections, and a footer — all themed around Estoril Praia FC with their signature yellow and blue colors. It uses semantic HTML5 elements, Flexbox for layout, Google Fonts (Orbitron), CSS hover animations with smooth transitions, and external SVG icons from CDN for social media links. The content is placeholder Lorem Ipsum text, but the structure and styling represent a solid first website with real visual identity.

## 📦 What's Inside

- 🏠 Semantic HTML5 structure: `<header>`, `<nav>`, `<section>`, `<footer>`
- 🧭 Internal anchor navigation with 6 section links (Inicio, Sobre, Produtos, Galeria, Blog, Contato)
- 🖼️ Full-width hero/slider image section with `width: 100%` and `line-height: 0` trick
- 📐 Flexbox-based two-column layout (image + text) for each content section
- 🎨 CSS hover animations with `transform: scale(1.4) rotate(5deg)` and `transition: 1s`
- 🔤 Google Fonts integration (Orbitron for section headings, `font-size: 2rem`)
- 🌐 External SVG icons via Simple Icons CDN for Facebook, Instagram, X, TikTok, LinkedIn
- 📱 Responsive viewport meta tag (`width=device-width, initial-scale=1.0`)
- 🎯 CSS background image on header banner with `background-size: cover` and `background-position: center`
- 🔵 Custom color palette: yellow `rgb(252, 219, 87)` body, blue `rgb(44, 96, 255)` footer and accents
- ✨ Section title hover effect that slides `padding-right: 5rem` and swaps colors
- 📏 Max-width container (`992px`) with `margin: 0 auto` for consistent centered layout
- 🔲 `filter: drop-shadow(5px 5px 5px black)` on banner heading for depth effect
- 🖱️ Nav link hover with semi-transparent background (`rgba(250, 235, 215, 0.545)`)

## 🛠️ Tech Stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Google Fonts](https://img.shields.io/badge/Google_Fonts-4285F4?style=flat&logo=googlefonts&logoColor=white)

## 🏗️ Project Structure

```
my_first_web_page/
├── index.html          # Main single-page site with all 6 sections (263 lines)
├── styles.css          # Complete stylesheet (209 lines) — Flexbox layout, animations
└── images/
    ├── estorilpraia.png    # Club logo (used in header + Sobre section)
    ├── EPbandeira.jpg      # Banner background image (CSS background-image)
    ├── EPgolo2.jpg         # Hero/slider full-width image
    ├── EPgolo.jpg          # Galeria section image
    ├── EPequipamento.png   # Blog section image (club kit)
    ├── EPrelva.jpg         # Stadium grass photo
    ├── EstadioEP.jpeg      # Stadium exterior photo
    └── chuteira.jpg        # Produtos section image (football boot)
```

## 📱 Sections Breakdown

| Section | Description |
|---------|------------|
| **Header** | Club logo (left, 10rem width) + banner with CSS `background-image` and animated `<h4>` title |
| **Navigation** | Horizontal Flexbox nav bar (`display: flex`, `height: 2.5rem`) with 6 internal anchor links |
| **Slider** | Full-width hero image (`EPgolo2.jpg`) with `line-height: 0` to remove default inline gap |
| **Sobre** | Two-column Flexbox: club logo (max 250px) + Lorem Ipsum text on antiquewhite background |
| **Produtos** | Two-column Flexbox: football boot image + placeholder text |
| **Galeria** | Two-column Flexbox: goal photo + placeholder text |
| **Blog** | Two-column Flexbox: club kit image + placeholder text |
| **Contato** | Two-column Flexbox: flag image + placeholder text |
| **Footer** | Copyright text (left, `flex-grow: 1`) + 5 social media SVG icons (right, 20x20px each) |

## 🔄 How It Works

```
Header (Flexbox row)
├── .logo div (width: 10rem, centered image via margin: 0 auto)
└── .banner div (flex-grow: 1, CSS background-image, centered h4)
    └── h4:hover → scale(1.4) rotate(5deg) + drop-shadow (transition: 1s)

Navigation (Flexbox row, height: 2.5rem)
└── ul > li > a (list-style: none, horizontal flex, hover bg transition 0.5s)

Sections (repeated pattern × 6)
├── .titulo > h4 (Orbitron font, bg: rgb(130,163,255))
│   └── section:hover .titulo h4 → bg change + color swap + padding-right: 5rem
└── .conteudo (Flexbox row, gap: 1rem)
    ├── .imagem (max-width: 250px, flex: 1)
    └── .texto (bg: antiquewhite, flex: 1, text-align: justify)

Footer (Flexbox row, bg: rgb(44,96,255))
├── .copy (flex-grow: 1, white text)
└── .redes > ul > li > a > img (SVG icons, 20x20px, horizontal list)
```

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/VidiPT89/my_first_web_page.git

# 2. Open index.html in your browser
cd my_first_web_page
open index.html    # macOS
# or: start index.html (Windows) / xdg-open index.html (Linux)
```

## 📝 Notes

- The page title is still "Meu site" (Portuguese for "My site") — a leftover from initial setup that was never updated to match the Estoril Praia theme
- All six section contents are identical Lorem Ipsum placeholder text — the layout structure is fully functional, but the content was never replaced with real information
- The CSS has a syntax error on line 34: `background-color: yellow)` — the extra closing parenthesis makes the entire property invalid, so the logo div gets no background color (browsers silently ignore it)
- Social media icons use Simple Icons CDN (`cdn.jsdelivr.net/gh/simple-icons/simple-icons`) rather than Font Awesome — this avoids loading a full icon library but the SVG icons have no color styling applied
- The `filter: drop-shadow()` on the banner heading creates a nice depth effect that works well with the `transform` hover animation, giving the title a floating feel
- The hover effect on section headings (`padding-right: 5rem` slide + color swap from blue-bg/black-text to dark-blue-bg/white-text) creates a distinctive left-to-right animation that is consistent across all six sections

---

Developed by **David Arsenio Martins** — *"Vidi"*
