# Furnito

Browse furniture by category, inspect a product and review a shopping bag in a React Native storefront. Built with Expo Router, TypeScript and NativeWind.

**Türkçe** · Mobilya ürünlerini kategoriye göre incelemek, ürün ayrıntılarına ulaşmak ve sepeti görüntülemek için geliştirilmiş mobil arayüz.

## Explore the interface

- Start on **Home** and select a product to open its dynamic detail route.
- Compare the **Favorites** and **Shopping Bag** screens with the product list.
- For implementation details, see [routes](app/), [shared components](components/) and [sample data](data/).

Run `npm run check` after installation to check TypeScript without emitting files.

## Preview

| Home | Product Detail | Favorites |
| --- | --- | --- |
| ![Home](assets/screenshots/home.png) | ![Product Detail](assets/screenshots/detail.png) | ![Favorites](assets/screenshots/favorites.png) |

## Tech Stack

- React Native
- Expo / Expo Router
- TypeScript
- NativeWind
- React Native FlatList

## Features

- Tab-based mobile navigation
- Product listing and category filtering UI
- Dynamic product detail routes
- Favorites screen
- Shopping bag screen
- Reusable product, banner, category, and gallery components
- Responsive mobile-first interface

## Project Structure

```text
app/
  (tabs)/
  product/
components/
data/
assets/
```

## Getting Started

```bash
git clone https://github.com/Talha30-dot/furnito-mobile.git
cd furnito-mobile
npm install
npm start
```

Then open the project with Expo Go or run it on Android, iOS, or web using the available npm scripts.

## Purpose

Furnito was developed as a React Native practice project to strengthen mobile UI development, component architecture, navigation, and TypeScript skills.
