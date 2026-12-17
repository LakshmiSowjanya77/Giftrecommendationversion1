# Giftrecommendationversion1
# WishApp: Gift Recommendations (early version)

A small gift recommendation website built with plain HTML, CSS and JavaScript. It was my first version of this idea, before I rebuilt it as a full-stack app with React and Spring Boot microservices (see [Giftly](LINK-TO-GIFTLY-REPO)).

## What it does

- Pick an occasion on the home page (Birthday, Marriage or Diwali). The page background changes to match.
- Enter age, gender, budget and interests (for example `tech`, `jewelry`, `chocolate lover`).
- See matching gifts as cards, filtered by occasion, interest and budget, and grouped by gender.
- Marriage recommendations check the age (male 21+, female 18+).
- Click **Order** on a gift to open a simple order form (name, address, 10-digit phone) with a confirmation message.

## Tech

HTML, CSS and vanilla JavaScript. No framework and no backend. The gift list is hard-coded in `script.js`, and the selections are passed between pages with `localStorage`.

## Run it

Open `index.html` in a browser. Gift images are loaded from the same folder, so keep them next to the HTML files.

## Files

| File | Purpose |
|---|---|
| `index.html` | Home page: choose the occasion |
| `gifts.html` | Questions form and gift results |
| `order.html` | Order form and confirmation |
| `script.js` | Gift data, filtering and gift cards |
| `style.css` | Styling and occasion themes |

## Limitations

This version has no login, no database, and orders are not saved anywhere. Those are what the Giftly rebuild adds.
