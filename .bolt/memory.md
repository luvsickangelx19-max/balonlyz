# Project memory

## Product intent & audience

- Shop/catalog app selling gift products (baby buckets, bed decorations, etc.), organized by category (e.g., "Bayi" = Baby).
- Ordering flows through WhatsApp; messages include the product's English original name so the owner can identify it.
- User communicates in casual Indonesian; UI uses Indonesian display names, English product names preserved internally.

## Brand personality & voice

- Warm, gift-shop feel; friendly, casual tone matching the user's style.
- Products get playful touches (pastel balloon imagery, "Baru"/new labels).

## Visual design & UX direction

- Product cards: photo, Indonesian display name, English original name, price in IDR (Rp), optional badges like "Baru".
- Products grouped by category menus; new items must be added to the relevant category menu.
- Product photos should accurately depict the actual product — e.g., "Dekorasi Ranjang Bayi" must show a hospital bed with railing, ceiling balloons, and "Welcome Baby" backdrop, not generic nursery/baby imagery.
- Soft pastel imagery fits the baby/gift aesthetic.

## Decisions, constraints & rationale

- Stack: Vite + React (JSX, Tailwind, lucide-react), `@/` path alias per `.bolt/prompt` instructions.
- Products stored with `displayName` (Indonesian) and English original name; English name sent in WhatsApp order messages.
- Known products: "Dekorasi Ranjang Bayi" (Hospital Bed Decoration For Baby) — Rp 385.000, Bayi category, "Baru" label; "Bucket Bayi Perempuan" also in Bayi category.
- Product images use closest-matching stock photos; user-attached example images are reference only and cannot be used directly as product assets unless provided as project image files.

## Open questions & assumptions

- Prices, colors, and product options may change on request — treat as easily editable data.
- Assumed categories beyond "Bayi" may exist or be added later.
- User may later supply exact product photos as project files to replace stock images.