<p align="center">
  <a href="./README.tr.md">Türkçe</a> · <b>English</b>
</p>

<p align="center">
  <img src="./assets/readme/hero-en.png" width="100%" alt="The second contact card behind a car-window QR code">
</p>

# qrlink2

The single page behind the QR code on the second car's window, the second card. A separate copy of
the same page: a different number, a different card id, the same dashboard.

## What is on it

| Element | Behaviour |
| :--- | :--- |
| Phone button | `tel:` link, dials directly on mobile |
| WhatsApp button | `wa.me` link, the plate text comes pre-filled |
| Open ping | `dash.dogu.gen.tr/api/qr-scan?card=peri`, a silent Telegram notification |

## Structure

A single file: `index.html`, the same layout as `qrlink`. It is a separate repository because the
two cards change number and dashboard id independently.

## Notes

- The `card=peri` parameter makes the dashboard count this card on its own.
- Ping errors are swallowed; the page opens even when the dashboard is down.
