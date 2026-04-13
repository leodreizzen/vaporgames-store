# VaporGames Store

A full-stack video game e-commerce platform with online payments and an admin dashboard.

**[🔗 Live Demo](https://vaporstore.vercel.app/)**

## Overview
<div align="center">
  <img src="screenshots/home_desktop.png" alt="Home Desktop" width="49%">
  <img src="screenshots/pdp.png" alt="Product Detail Page" width="49%">
  <br>
  <img src="screenshots/dashboard_2.png" alt="Dashboard 2" width="49%">
  <img src="screenshots/dashboard.png" alt="Dashboard" width="49%">
</div>

## Table of Contents
- [About The Project](#about-the-project)
- [Key features](#key-features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Contact](#contact)

## About The Project

VaporGames Store is a full-stack e-commerce web application developed as a project for the "Web Application Engineering" course. It provides a complete shopping experience where users can browse an extensive catalog of games, manage their shopping carts, and securely complete purchases via Mercado Pago. The platform also includes a protected Admin Dashboard for managing games, featured content, and store discounts.

## Key features
- **Storefront:** Customizable home page highlighting featured content and top-selling games. Extensive filtering options are available.
- **Admin Dashboard:** Authenticated back-office for managing games, images, videos, and promotional discounts.
- **Fully Responsive Design**: Works on mobile, tablet and desktop.
- **Email Integration:** Email receipts using React Email and Resend.
- **Secure Online Payments:** Using Mercado Pago.
- **Media Integration:** Built-in video player and image gallery supporting both locally uploaded files and YouTube links. Uploaded files are stored in a CDN.
- **External API Integration:** Metadata fetching from RAWG API to streamline the process of adding new games to the catalog.
- **Public API:** Exposes endpoints to query games, active discounts, and top sellers.

## Tech Stack
- **Framework**: Next.js
- **UI & Styling:** NextUI (HeroUI), Shadcn UI, Tailwind CSS
- **Database**: PostgreSQL (main storage) and Redis (shopping cart)
- **Authentication**: NextAuth.js
- **Payments**: Mercado Pago (using Checkout Bricks)
- **Media Storage**: Cloudinary
- **Email services**: React Email, Resend
- **External APIs**: RAWG (game metadata), Groq (AI description summarization)
- **Forms**: React Hook Form, Zod

## Getting Started

1. Clone the repository:
    ```
    git clone https://github.com/leodreizzen/vaporgames-store.git
    ```
2. Copy the .env.example file to .env and fill in the required values:
    ```bash
    cp .env.example .env
    ```
    You wil need to set up the following:
    - KV
    - Redis
    - Cloudinary
    - Resend
    - Mercado Pago
    - PostgreSQL
    - RAWG
    - Groq (only for summarization scripts)
3. Install all dependencies:
    ```bash
    npm install
    ```
4. Seed the database:
    ```bash
    npx prisma db seed
    ```
5. Run the development server:
    ```bash
    npm run dev
    ```
6. Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

   To access the admin dashboard, open [http://localhost:3000/admin](http://localhost:3000/admin)

## Contact

Leonardo Dreizzen - [GitHub](https://github.com/leodreizzen) - [LinkedIn](https://www.linkedin.com/in/leonardo-dreizzen/)

Ian Sebalt - [GitHub](https://github.com/iansebalt) - [LinkedIn](https://www.linkedin.com/in/ian-sebalt/)
