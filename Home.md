# 🚲 Bicycle Marketplace App — Project Wiki

Welcome to the project documentation wiki for the **Bicycle Marketplace** mobile application. This guide outlines the architecture, design system, component hierarchy, and structure of the app.

---

## 1. Project Overview

The Bicycle Marketplace application is a modern, dark-themed mobile app built with **React Native**. It is designed for cycling enthusiasts to browse premium road bikes, safety equipment, and accessories with a sleek, high-end e-commerce user experience.

---

## 2. Tech Stack & Dependencies

* **Framework:** React Native (Class-based component architecture)
* **Styling:** React Native `StyleSheet` with custom dark-mode glassmorphism aesthetics
* **Gradients:** `react-native-linear-gradient` for frosted glass banners and cards
* **Icons & Assets:** Local PNG assets and Unicode/emoji visual placeholders

---

## 3. UI/UX Design System

The application follows a custom **Dark Glassmorphism** design language inspired by high-end automotive and sports branding:

* **Color Palette:**
* Primary Background: Deep charcoal / dark navy (`rgba(30, 35, 48, ... )`)
* Accents: Vibrant blue (`#0072ff`), clean crisp white typography (`#ffffff`), and muted slate gray for secondary labels (`#8f9bb3`).


* **Surfaces & Borders:** Semi-transparent linear gradients combined with frosted borders (`borderColor: 'rgba(54, 62, 81, 0.4)'`) to create depth.
* **Shadows:** Custom iOS and Android shadow offsets (`shadowOffset`, `shadowOpacity`, `boxShadow`) for a floating card effect.

---

## 4. Component Architecture

### A. Home Screen (`src/screens/Home.js`)

The primary landing dashboard containing:

* **Promo Banner:** A prominent featured banner with a 30% discount callout and linear gradient overlay.
* **Category Filter Row:** A horizontal scrollable list of category quick-filters (e.g., Electric, Road, Mountain, Helmets) highlighted by an active selection state.
* **Product Grid:** A responsive 2-column flex-wrap grid container rendering the list of product cards.

### B. Product Card Component (`src/components/card/index.js`)

A reusable card component representing individual items:

* **Interactive Favorite Toggle:** A heart icon button (`♡`) styled with a subtle circular glass background.
* **Product Preview Area:** Centered image display container with explicit height constraints.
* **Metadata Section:** Displays product category ("Road Bike"), title ("PEUGEOT - LR01"), and formatted price ($1,999.99).

---

## 5. Directory Structure

```text
src/
├── assets/
│   └── image/
│       ├── b2.png          # Product item fallback images
│       └── b3.png          # Promotional banner hero images
├── components/
│   └── card/
│       └── index.js        # Reusable ProductCard component
└── screens/
    └── Home.js             # Main dashboard view containing promo, categories, and grid

```