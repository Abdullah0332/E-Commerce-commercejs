# E-Commerce with Commerce.js

A React storefront that reads products from a Commerce.js (Chec) store, manages a cart, and runs a two-step checkout with Stripe card input.

## Features

- Product list loaded from the Commerce.js store
- Cart with quantity changes, item removal, emptying the cart and a subtotal
- Cart item count in the navigation bar
- Checkout step 1: shipping address form, with countries, subdivisions and shipping options loaded from Commerce.js
- Checkout step 2: order summary and Stripe card element
- Confirmation screen with the order reference, or the error message returned by Commerce.js

## Built with

- React (Create React App)
- React Router
- Commerce.js
- Stripe.js and React Stripe.js
- Material UI
- React Hook Form

## Project structure

```
src/App.js                    routes, cart and order state
src/lib/commerce.js           Commerce.js client
src/components/Products       product list and product card
src/components/Cart           cart page and cart items
src/components/CheckOutForm   address form, payment form, order review
src/components/Navbar         top bar with cart link
```

## Getting started

Requires Node.js, a Commerce.js store with products and shipping zones, and a Stripe account connected to that store.

```bash
npm install
npm start
```

The development server runs at http://localhost:3000. `npm run build` creates a production build.

## Environment variables

Set these in a `.env` file in the project root. `.env.example` lists the names.

| Name | Purpose |
| --- | --- |
| `REACT_APP_CHEC_PUBLICK_KEY` | Public API key of the Commerce.js store (the spelling matches the code) |
| `REACT_APP_STRIPE_PUBLIC_KEY` | Stripe publishable key |

## Status and limitations

- Learning project from 2021. It uses older library versions.
- The store depends on the hosted Commerce.js API and has no backend of its own.
- The checkout code logs order and shipping data to the browser console.
