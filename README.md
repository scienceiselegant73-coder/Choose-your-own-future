# Choose-your-own-future
🛒 Mini grocery game: spend $100 on food and see what your diet could do to your health in the future.
# 🛒 Eat Smart Shop

A tiny grocery-store simulator. Every shopper starts with a **$100 balance**, picks products, fills a cart and checks out. After the purchase, the app shows **what health problems this diet could lead to in the future** and **what could get better** (for example, milk means stronger bones).

> MVP. Educational simulation only, not medical advice.

## Features

- 💵 $100 starting balance, which decreases as you add items
- 🥛 21 products: dairy, fruit, vegetables, fish, meat, plus soda, chips, fast food and sweets
- 🧺 Cart with quantity controls (+ / −), and items over budget are disabled
- 🩺 Health report after checkout:
  - Health score from 0 to 100
  - Possible future risks (diabetes, high blood pressure, high cholesterol, weak bones, anemia, weak immunity and more)
  - Possible benefits (stronger bones, better digestion, stronger immunity, muscle growth, heart and brain health, more energy)
- 🔄 "Shop again" button to restart

## How it works

Each product has points for nutrients (sugar, sodium, saturated fat, fiber, calcium, vitamin C, iron, omega-3, protein, processed food). When you buy, the app sums the points across your cart and applies simple rules to produce risks and benefits.

## Run locally

No installation or dependencies. Download `food-health-shop.html` and open it in any browser.

## Tech

Single-file app: plain HTML, CSS and vanilla JavaScript, with light and dark theme support.

## Roadmap

- Save balance and purchase history
- More products and nutrients
- Weekly budget across several shopping trips
- Leaderboard of the healthiest baskets

## Disclaimer

The health outcomes are a simplified model for learning purposes. They do not replace advice from a doctor or dietitian.
