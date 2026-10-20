# 🌸 Lili and Rose Flower Shop

[![HTML5](https://img.shields.io/badge/HTML5-E34F26.svg?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6.svg?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Bootstrap Icons](https://img.shields.io/badge/Icons-Bootstrap_Icons_1.11.3-7952B3.svg?logo=bootstrap&logoColor=white)](https://icons.getbootstrap.com/)
[![Google Fonts](https://img.shields.io/badge/Typography-Montserrat_%7C_Leckerli_One-4285F4.svg?logo=googlefonts&logoColor=white)](https://fonts.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An elegant, fully responsive boutique florist website for **Lili and Rose Flower Shop**, based in Colombo, Sri Lanka. Crafted with semantic HTML5, modern CSS3, and curated typography, the platform showcases handcrafted bouquets, educational floriography (*The Language of Flowers*), customer testimonials, and visit information.

---

## 📌 Table of Contents

- [Live Demo & Overview](#-live-demo--overview)
- [Key Features](#-key-features)
- [Website Sections](#-website-sections)
- [Design System & Typography](#-design-system--typography)
- [Directory Structure](#-directory-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Running Locally](#running-locally)
- [Hosting on GitHub Pages](#-hosting-on-github-pages)
- [Customization Guide](#-customization-guide)
- [Contributing](#-contributing)
- [License](#-license)

---

## 💐 Live Demo & Overview

> *"Give a bouquet with unique meaning, and let every petal speak to your loved ones."*

**Lili and Rose Flower Shop** combines floral aesthetics with intuitive e-commerce presentation. Visitors can explore fresh floral arrangements, discover the symbolic meanings of different blooms, check pricing in Sri Lankan Rupees (LKR), and connect with the store.

---

## ✨ Key Features

- **Responsive Multi-Device Layout**: Fluid experience optimized across desktop monitors, tablets, and smartphones.
- **Floriography Guide (*The Language of Flowers*)**: Curated interactive showcase highlighting the sentimental symbolism of classic flowers (Baby’s Breath, Lilies, Red Roses, etc.).
- **Bouquet Showcase & Catalog**: Grid display divided into *New Arrival Items* and *Customer Favorites*, complete with pricing cards in LKR.
- **Social Proof / Customer Reviews**: Clean testimonial section featuring client reviews and ratings.
- **Smooth Navigation**: Sticky header with smooth scroll transitions to designated anchors (`#home`, `#about`, `#flowers`, `#contact`).
- **Zero Dependencies / No Build Step**: Runs natively on standard web browsers with no complex build pipelines or Node modules required.

---

## 📑 Website Sections

1. **Header & Navigation Bar**:
   - Transparent, sticky navbar with brand logo (`newlogo.png`) and smooth-scroll anchors.
2. **Hero Section (`#home`)**:
   - Full-bleed floral background (`BG!.jpg`), captivating greeting, and a high-contrast *"Pick a Bouquet"* call-to-action button.
3. **The Language of Flowers**:
   - Meaning and symbolism breakdown for **Baby's Breath**, **Daffodils**, **Lilies**, **Red Roses**, **Pink Roses**, and **White Roses**.
4. **About Us (`#about`)**:
   - The brand story and values behind Lili and Rose Flower Shop, emphasizing fresh daily sourcing and artisanal bouquet crafting.
5. **Customer Reviews (`#reviews`)**:
   - Client ratings with verified feedback cards.
6. **Floral Catalog (`#flowers`)**:
   - **New Arrivals**: White Calla Lily Bouquet, Blue Calla Lily Bouquet, Black Rose Bouquet.
   - **Customer Favorites**: White Lily & Rose Bouquet, Red Rose Bouquet, White Daisy Bouquet.
7. **Contact Us (`#contact`)**:
   - Store address (*123, Flower Lane, Colombo 05*), phone support, and email inquiries powered by Bootstrap Icons.

---

## 🎨 Design System & Typography

### Color Palette
- **Primary / Accent Color**: `#E55472` (Rose Blush)
- **Secondary Accent**: `#434343` (Deep Charcoal)
- **Background Tones**: `#FFFFFF` (Pure White) & `#F5F0E5` (Warm Cream Linen)
- **Text Color**: `#010101` / `#666666` (High-contrast slate)

### Typography
- **Headings & Accents**: `Leckerli One` (Google Fonts script typeface for artisan floral warmth)
- **Body & Navigation**: `Montserrat` (Clean, modern sans-serif for readability)
- **Iconography**: [Bootstrap Icons v1.11.3](https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.css)

---

## 📂 Directory Structure

```text
Flower-Shop/
├── flower.html          # Main HTML document and page layout
├── style.css            # Custom CSS3 styling, design variables, and media queries
├── newlogo.png          # Lili and Rose brand emblem
│
├── Assets / Imagery
│   ├── BG!.jpg          # Hero section background banner
│   ├── about us.jpg     # Florist workshop & about section image
│   ├── baby breath.jpg  # Baby's Breath flower showcase
│   ├── daffodil.jpg     # Daffodil flower showcase
│   ├── lily.jpg         # Lily flower showcase
│   ├── Red Rose.jpg     # Red Rose flower showcase
│   ├── pink rose.jpg    # Pink Rose flower showcase
│   ├── white rose.jpg   # White Rose flower showcase
│   ├── bouquet1.jpg - bouquet6.jpg # Product collection cards
│   ├── bouquet19.jpg    # Catalog asset
│   └── profile1.jpg - profile4.jpg # Customer review avatars
│
└── README.md            # Project documentation
