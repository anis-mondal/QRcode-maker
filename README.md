# M3 QR Studio

A free, open-source, **Material 3 Expressive** QR code generator that runs 100% in the browser—no backend, no paywalls, and no watermarks. Built for both mobile and desktop with buttery spring-physics animations and full visual customization.

**Live Demo:** [anis-mondal.github.io/QRcode-maker](https://anis-mondal.github.io/QRcode-maker/)

---

## Features

- **35 Material 3 Expressive Shapes:** Use all 35 official expressive shapes (Circle, Squircle, Clover, Cookies, Burst, Flower, Puffy, Pixel, Heart, etc.) for QR dots, corner outer box outlines, corner inner eyes, and center logo/photo masks.
- **6 QR Pattern Layouts:** Switch between **Expressive (35 Shapes)**, **Classic (Connected)**, **Fluid (Organic Liquid)**, **H-Pills**, **V-Pills**, and **Classy (Leaf Diagonals)** with adjustable roundness, scale, and rotation angle sliders.
- **Custom Corners & Outer Borders:** Style the 3 finder patterns with either a smooth corner-radius slider or any of the 35 expressive outline frames. Add Solid, Dashed, Dotted, Double, or Gradient outer card borders.
- **Material You Dynamic Color Wheel:** Pick any seed color from an interactive color wheel to dynamically theme the entire app and sync your QR palette—or tap any individual QR element (Dots, Gradient, Corners, Border, Background, Logo, Badge) to customize its color.
- **Dual Light & Dark QR Mode:** Design and preview both **Light QR** and **Dark QR** variants side by side, and export either one or download both in a single tap.
- **Center Logo & Masked Photo:**
  - Upload any photo or logo from your device and crop it into any of the 35 funky shapes (**Funky Mask**) or place it cleanly (**Simple Logo**).
  - Browse 120+ categorized icons (**Social Media**, **Tech & Brands**, **Payments**, **Rounded UI**) or live-search 3,000+ icons via Iconify (`Simple Icons` & `Material Symbols Rounded`).
  - Adjustable **Safe Clear Margin** ensures QR dots never touch your center logo or badge.
- **High-Resolution Exports:** Save as crisp **SVG** or **PNG** (`512px`, `1024px HD`, `2048px 4K`), with transparent background support and native mobile sharing.
- **Expressive UI & Animations:** Features a shape-morphing Sun ↔ Moon theme toggle, soft radial view-transition, sub-stepped spring-physics press animations, haptic sliders, and a responsive 2-column desktop studio layout.

---

## Tech Stack

- **Core:** Vanilla HTML5, CSS3, JavaScript (Single-file static app)
- **QR Engine:** [`qrcode-generator`](https://github.com/kazuhikoarase/qrcode-generator)
- **Icons:** [Iconify](https://iconify.design/) (`@iconify-json/simple-icons`, `@iconify-json/material-symbols`)
- **Typography:** Google Sans Flex
- **Deployment:** GitHub Actions + GitHub Pages / Vercel

---

## Quick Setup & Deployment

### GitHub Pages
1. Fork or clone this repository.
2. Go to **Settings → Pages → Source** and select **GitHub Actions**.
3. Run the workflow in the **Actions** tab (or push to `main`) to build and deploy automatically.

### Vercel
1. Import the repository into [Vercel](https://vercel.com).
2. Click **Deploy**—no build command or extra configuration required.

---

## License

This project is open-source and free to use and customize.
