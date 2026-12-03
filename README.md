# Mount Kailash Ice – Company Website

Website for Mount Kailash Beverages Pvt. Ltd., an ice supplier in Kathmandu (tube ice and block ice, same-day delivery for restaurants and events).

**Live:** https://www.mountkailashice.com

> Client project (Nov – Dec 2024). The source code is private; this repository describes how the site is hosted.

## Hosting and DNS
```mermaid
flowchart LR
    V[Visitor] --> CF["Cloudflare DNS<br/>mountkailashice.com"]
    CF -- "web records" --> VC[Vercel hosting]
    CF -- "MX records" --> CP[cPanel email]
```
- The website is hosted on Vercel
- The domain's DNS is managed on Cloudflare
- Business email stays on cPanel hosting through MX records, so moving the website did not affect email

## Features
- Responsive layout for mobile customers
- SEO metadata: Open Graph and Twitter cards for link previews, and local geo tags for Kathmandu

## My part
- Built and deployed the website on Vercel
- Worked on the Cloudflare DNS setup for the domain
- Added the responsive layout and SEO metadata

## Screenshot
![Mount Kailash Ice website](screenshots/home.png)
