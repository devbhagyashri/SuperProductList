# Super Product List

A React product catalogue where you can expand product details, add products to a wishlist, and see a
running total price. I built it as a frontend coding assignment.

**[Live demo](https://devbhagyashri.github.io/SuperProductList/)**

> The source code is on the [`master`](https://github.com/devbhagyashri/SuperProductList/tree/master) branch.

## Features

- Responsive product grid (two columns on small screens, three on medium and up)
- "See information" toggle on each card to show or hide extra details
- "Add to list" puts a product on the wishlist; its button then switches to a disabled **Added** state, so a product can't be added twice
- Wishlist panel with the selected products and their total price

## Tech stack

- React 18 (Create React App) with class components
- Bootstrap 5 for the grid and buttons
- Product data loaded from a local JSON file
- Deployed to GitHub Pages with `gh-pages`

## Project structure

```
src/
├── App.js                   # page shell and header
├── productData.json         # product catalogue
└── components/
    ├── ProductList.js       # layout wrapper
    ├── ProductView.js       # product grid, toggles, wishlist and total state
    └── WishlistView.js      # wishlist and total price
```

## Getting started

Requires Node.js 16 or later.

```bash
git clone -b master https://github.com/devbhagyashri/SuperProductList.git
cd SuperProductList
npm install
npm start        # http://localhost:3000
```

Deploy to GitHub Pages:

```bash
npm run deploy
```
