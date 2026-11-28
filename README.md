# Paradise Nursery

Paradise Nursery is an online plant shop built with React and Redux Toolkit. It is the final project for the IBM front-end development course: a shopping cart application where customers can browse houseplants, add them to a cart, and manage their order.

## Features

- **Landing page** with the company name, a short description, a background image and a "Get Started" button
- **Product listing page** with 18 houseplants grouped into three categories (Air Purifying, Aromatic & Fragrant, Low Maintenance), each with a thumbnail, name, description and price
- **Add to Cart** buttons that add the plant, disable themselves once the plant is in the cart, and update the cart icon count
- **Navbar** on the product and cart pages with links to Home, Plants and Cart, plus a cart icon showing the total item count
- **Shopping cart page** showing each plant's thumbnail, name, unit price and subtotal, with increase, decrease and delete buttons, the total cart amount, a Checkout button ("Coming Soon") and a Continue Shopping button

## Tech stack

- React 18 (Vite)
- Redux Toolkit and React Redux
- Plain CSS

## Project structure

```
src/
  App.jsx          Landing page and page switching
  App.css          Landing page styles (background image)
  AboutUs.jsx      Company description
  ProductList.jsx  Navbar and plant catalogue
  ProductList.css
  CartItem.jsx     Shopping cart page
  CartItem.css
  CartSlice.jsx    Redux slice: addItem, removeItem, updateQuantity
  store.js         Redux store
  main.jsx         Entry point
```

## Running locally

```bash
npm install
npm run dev
```

## Deploying to GitHub Pages

```bash
npm run deploy
```
