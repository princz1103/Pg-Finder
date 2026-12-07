# StayNearby – An Online PG Finder for Students

StayNearby is a front-end PG (paying guest) finder website for college students, with PG listings, filters, a compare page, reviews, an owner dashboard, and login/signup pages. Built with HTML and CSS as a BCA college project.

**Live site:** [princz1103.github.io/Pg-Finder](https://princz1103.github.io/Pg-Finder/)

---

## How to use StayNearby

New here? Follow these steps. The first set is for students looking for a PG, and the second is for PG owners.

> **Note:** This is a front-end demo. The filters, forms, and login show the design and flow, but they don't filter or save any data yet.

### For students

#### Step 1 – Open the homepage

Open the live site. The top of the homepage has a search bar for your college or area, and a short "How it works" strip.

![Homepage](screenshots/01-home.png)

#### Step 2 – Browse and filter PGs

Click **Find a PG** or scroll down. Use the filters on the left (price, distance, room type, who it's for, and services). Each card shows the photo, rating, distance, services, owner, and monthly price.

![Filters and PG cards](screenshots/02-filters.png)

#### Step 3 – Open a PG's page

Click **View details** on a card to see the room type, food, deposit, services, house rules, and the owner's contact details. Cards with a **Call owner** button let you contact the owner directly.

![PG details page](screenshots/03-details.png)

#### Step 4 – Compare PGs

Click **Compare** in the menu to see all PGs side by side, with price, distance, rating, room type, and services in one table.

![Compare page](screenshots/04-compare.png)

#### Step 5 – Read reviews and nearby places

Open **Reviews** from the footer to read what students say and to send your own feedback. **Nearby** (also in the footer) lists food, medical stores, ATMs, and other useful places around the campus.

![Reviews page](screenshots/05-reviews.png)

#### Step 6 – Get help

Check the **FAQ** page for common questions. The yellow **Help** button at the bottom-right of every page opens an email to support.

![FAQ page](screenshots/06-faq.png)

### For PG owners

#### Step 1 – Sign up or log in

Click **Sign in** at the top right, or **Sign up** on the login page. Use an email ending in `@gmail.com` and a password with at least 8 characters, including an uppercase letter, a lowercase letter, a number, and a special character.

![Login page](screenshots/07-login.png)

#### Step 2 – List your PG

Open **List your PG** and fill in the form: PG name, address, distance, price, room type, who it's for, services, owner details, photo, and description. Submit it to see the confirmation page.

![List your PG form](screenshots/08-upload.png)

#### Step 3 – Manage your listings

From the confirmation page, go to your dashboard. It shows your listings with their status and Edit and Delete buttons, along with a summary of inquiries and profile views.

![Owner dashboard](screenshots/09-dashboard.png)

---

## About the project

Students moving to a new city for college often struggle to find an affordable PG near their campus. Listings are scattered across word of mouth, local brokers, and social media posts, with no single place to compare options. StayNearby brings students and PG owners together on one platform to make the search simple.

## Features

**For students**
- Search by college or area
- Filters for price, distance, room type, who the PG is for, and services, plus sorting
- PG cards with photo, rating, services, owner, and price
- Detailed PG pages with house rules and owner contact
- Side-by-side comparison table
- Student reviews and a feedback form
- Nearby essentials: food, medical stores, ATMs, and transport

**For PG owners**
- Sign up and login pages with form validation
- A listing form that matches the filters students use
- Owner dashboard showing listing status

**Across the site**
- Responsive layout that adjusts from laptop to mobile screens
- Sticky navigation bar that highlights the current page
- FAQ with expandable answers
- Floating Help button on every page
- About, Terms, Privacy, and 404 pages

## Pages

| Page | What it does |
|---|---|
| `index.html` | Homepage with search, "How it works", filters, and PG cards |
| `pg1.html` – `pg4.html` | Details pages for four PGs |
| `compare.html` | Side-by-side comparison of all PGs |
| `login.html`, `signup.html` | Login and signup |
| `upload.html` | Form for owners to list a PG |
| `listed.html` | Confirmation after listing a PG |
| `owner-dashboard.html` | Owner's view of their listings |
| `reviews.html`, `thanks.html` | Student reviews with a feedback form, and the thank-you page |
| `nearby.html` | Useful places near campus |
| `faq.html` | Questions and answers |
| `about.html` | About the project |
| `terms.html`, `privacy.html` | Terms of use and privacy policy |
| `404.html` | Page not found |

## Technologies used

- **HTML5:** semantic tags, forms, tables, and `<details>` for the FAQ
- **CSS3:** Flexbox, Grid, sticky navigation, media queries for responsive design, and hover effects
- **Form validation:** built-in HTML `pattern` attribute (no JavaScript)
- **VS Code** with Live Server for development
- **Git and GitHub** for version control
- **GitHub Pages** for hosting
- **Claude AI** for knowledge
## Project info

- **Project:** StayNearby – An Online PG Finder for Students
- **Built by:** Prince
- **Course:** BCA
- **College:** LJ University, Ahmedabad
- **Year:** 2026

## Credits

Room photos are placeholder images found online and used for demonstration only. They belong to their respective owners. All PG names, prices, ratings, reviews, owner names, and contact details on this site are dummy data.
