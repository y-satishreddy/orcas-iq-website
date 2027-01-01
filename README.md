# Orcas-IQ — Learning Simplified

A responsive single-page institute website for **Orcas-IQ**, showcasing Data Analytics, Data Science, and Digital Marketing training programs, corporate/college training services, interactive course registration modals, and EmailJS-powered enrollment forms.

## Live Demo

🔗 **[https://y-satishreddy.github.io/orcas-iq-website/](https://y-satishreddy.github.io/orcas-iq-website/)**

## Screenshots

### Desktop Hero
![Desktop Hero](screenshots/desktop-hero.png)

### Desktop Overview
![Desktop Overview](screenshots/desktop-overview.png)

### Mobile View
![Mobile View](screenshots/mobile-view.png)

## Pages & Key Features

- **Single-Page Application (`index.html`):**
  - **Responsive Navbar & Mobile Menu (`index.js`):** Smooth-scrolling navigation (`Home`, `About Us`, `Courses`, `Contact Now`) with mobile hamburger toggle.
  - **Hero Banner:** Full-width motivational hero with direct *Enroll Now* scroll trigger.
  - **About Us ("WHY US"):** Institute mission, leadership intro (Co-Founder & CEO Rahul Singam), and direct email/phone contact links.
  - **Offered Courses & Modal Overlays:** Cards for **Data Analytics**, **Data Science**, and **Digital Marketing (Upcoming)**, with interactive popup overlays for Self-Paced vs. Live Sessions course registration.
  - **Training Services:** Highlighted service cards for *01 Corporate Training*, *02 College Training*, and *03 CRT (Campus Recruitment) Training*.
  - **Contact & Enrollment Form (`form.js`):** Integrated with **EmailJS** (`@emailjs/browser@3`) for instant inquiry submission alongside WhatsApp, LinkedIn, Instagram, and email links.

## Tech Stack & Libraries

- **Frontend:** HTML5, CSS3 (`index.css`), Vanilla JavaScript (`index.js`, `form.js`)
- **Form Delivery:** [EmailJS Browser SDK v3](https://www.emailjs.com/) (`https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js`)

## Project Structure

```text
orcas-iq-website/
├── Assets/                     # Brand logo, course cards, hero banner & social icons
├── screenshots/                # Desktop & mobile screenshots
├── index.html                  # Main single-page website & course modals
├── index.css                   # Layout, responsive & modal styles
├── index.js                    # Mobile menu, smooth scroll & course overlay toggles
├── form.js                     # EmailJS registration form handler
└── README.md
```

## Local Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/y-satishreddy/orcas-iq-website.git
   cd orcas-iq-website
   ```
2. Serve locally using any static web server:
   ```bash
   python -m http.server 8000
   ```
3. Open `http://localhost:8000/` in your browser.
