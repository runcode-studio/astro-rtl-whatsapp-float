# astro-rtl-whatsapp-float

A lightweight, zero-dependency, accessible floating WhatsApp contact button component for **Astro** websites with native **Arabic (RTL)** and **English (LTR)** support, `prefers-reduced-motion`, safe-area mobile spacing, and print hiding.

Maintained by [**RUN CODE**](https://runcodetech.com) — Software Engineering Studio for Saudi Arabia, the GCC & Yemen.

## Features

- Zero external dependencies & Zero CLS (`position: fixed`)
- Automatic RTL (bottom-left) and LTR (bottom-right) mirroring
- Mobile safe-area support (`env(safe-area-inset-bottom)`)
- Subtle GPU-composited pulse animation with `prefers-reduced-motion` support
- Hover/focus accessible tooltip and automatic `@media print` hiding
- URL-encoded prefilled WhatsApp inquiry message (`https://wa.me/<NUMBER>?text=...`)

## Quick Usage

Copy `WhatsAppFloat.astro` into your Astro `src/components/` directory and include it once in your global layout:

```astro
---
import WhatsAppFloat from "../components/WhatsAppFloat.astro";
---

<WhatsAppFloat
  locale="ar"
  phone="966500000000"
  message="السلام عليكم، أرغب في الاستفسار عن خدماتكم"
/>
```

## About RUN CODE

Need a high-speed bilingual corporate website, custom cloud dashboard, or technical SEO architecture? Visit [**runcodetech.com**](https://runcodetech.com).

## License

MIT
