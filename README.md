# Jain Chaat Bhandar — Website, Lucknow

A one-page website for Jain Chaat Bhandar, a much-loved pure-veg Jain chaat shop at Novelty Chauraha, Lalbagh, Lucknow, serving Jain Chaat, Aloo Tikki, Matar Tikki, Papdi Chaat and Dahi Vade — prepared without onion and garlic.

Address: Naval Kishore Road, Novelty Chauraha, Lalbagh, Lucknow. Phone: +91 96287 44871. Hours: Daily 4:00 PM – 10:00 PM.

## The Problem

A much-loved local chaat shop needs a simple online presence that shows what it serves, where it is and when it is open — including the Jain preparation that matters to its customers. Without a website, new customers learn about it only by word of mouth or by walking past, and regulars have no single place to check the details.

## Why I Built It

I built this one-page website for Jain Chaat Bhandar so the shop has a clean, professional home on the web: its signature chaat, its Jain preparation, its address, phone and hours in one place, in professional English.

## How It Works

The site is a single static page, `index.html`, built with Tailwind CSS via CDN. It introduces the chaat shop, shows its signature items — Jain Chaat, Aloo Tikki, Matar Tikki, Papdi Chaat and Dahi Vade — and gives the address, phone number and opening hours. Details are taken from public listings (Justdial, Google Places) and can be updated by the owner.

## Technologies Used

- HTML and Tailwind CSS via CDN in a single page
- Vanilla JavaScript
- No build step and no backend
- Vercel for hosting

## Architecture

The repository holds `index.html`, the complete one-page website, and this README. There is no build step, no server and no database: the files in the repository are exactly the files that are deployed.

## How to Run It

There is no build step. Open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
```

To deploy, import the repository into Vercel.

## Limitations

- The site is informational only: there is no online ordering or delivery.
- Menu, address and hours are written into the page, so any change needs an edit to `index.html`.
- Prices are not listed on the site.
- There is no content management system.

## What I'd Improve Next

- Add an online ordering or enquiry form for bulk orders.
- Add a photo gallery of the shop and its chaat.
- Add a map and directions to the shop.
- Add a way to update the menu and hours without editing the HTML by hand.

## Engineering Decisions

- **A single static page over a framework or CMS:** a chaat shop website needs to load fast and be easy to maintain, so plain HTML with Tailwind via CDN and no build step keeps hosting free and updates simple.
- **An informational site over an ordering system:** the shop needed a web presence first, so the site focuses on signature dishes, address and hours rather than a shop that would need payment and delivery handling.
- **Details from public listings over invented information:** the address, phone and hours come from public listings, so the site shows what can actually be verified.
