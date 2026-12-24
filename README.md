# Ezsites Cab Booking Demo

Simple, mobile-first cab booking sample website by Ezsites. One static page that personalizes itself from URL parameters, so every cab business can be shown "their" sample:

- `?b=` business name
- `?c=` city
- `?p=` phone with country code (e.g. `919876543210`) — used for call, WhatsApp buttons and the booking form
- `?s=` comma-separated services (optional)

The booking form (pickup, drop, date, time, car type, name) opens WhatsApp with the booking details prefilled to the business number.

**Live site:** https://ezsites-cab-booking-demo.vercel.app/

Example personalized link:
https://ezsites-cab-booking-demo.vercel.app/?b=Radhe%20Radhe%20Taxi%20Service&c=Noida&p=917607305981

Concept sample — a real client site gets their own photos, fleet and prices.
