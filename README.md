# EMEWE: Economics Made Easy With Elizabeth

A booking website for an economics project coaching service. Students choose the chapters they need help with, see a live total, and send their booking to the coach on WhatsApp.

**Live site:** https://emewe.netlify.app

## What it does

- **Terms and conditions pop-up:** shown first on every visit. The site stays hidden until the visitor ticks the box and accepts.
- **Chapter picker:** students tick the chapters they want (topic and proposal, Chapters 1 to 5, full project review). The total updates as they choose.
- **Booking form:** collects name, university, project topic, deadline and notes, with simple validation.
- **WhatsApp booking:** builds a pre-filled message from the form and opens a chat with the coach.
- **About and how it works:** coach introduction and a four-step process.
- **Testimonials section:** hidden until real testimonials are added.
- **Responsive and accessible:** works on phones, supports light and dark mode, and has visible keyboard focus.

## Built with

- HTML, CSS and vanilla JavaScript (a single `index.html` file, no build step)
- Google Fonts (Source Serif 4 and Work Sans)
- Hosted on Netlify

## Run it locally

1. Download or clone this repository.
2. Open `index.html` in a browser.

## Customise

Near the top of the `<script>` section in `index.html`:

- `WHATSAPP`: the number that receives bookings (country code first, no `+`).
- `SERVICES`: the list of services, descriptions and prices.
- `TESTIMONIALS`: add real student testimonials here, with permission.

## Roadmap

- Backend to store bookings automatically
- Online payments
- Privacy policy and data handling for the company version
- Custom domain

## About

Built for Economics Made Easy With Elizabeth (EMEWE), an academic coaching service for economics students. The service is coaching and feedback: students write their own work.
