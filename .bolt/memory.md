# Project memory

## Product intent & audience

- Shop/catalog app selling gift products (e.g., baby buckets, decorations), organized by category (e.g., "Bayi" = Baby).
- Ordering flows through WhatsApp; messages include the product's original English name so the owner can identify it.
- User communicates in casual Indonesian; UI uses Indonesian display names with English product names preserved internally.

## Brand personality & voice

- Warm, gift-shop feel; friendly and personal tone (user writes casually with "nya… yaaaa").
- Products get playful touches (e.g., pastel balloon imagery, "Baru"/new labels).

## Visual design & UX direction

- Product cards include photo, Indonesian display name, English original name, price in IDR (Rp), and optional badges like "Baru".
- Products grouped by category menus; new items must be added to the relevant category menu.
- Soft pastel imagery fits the baby/gift aesthetic.

## Decisions, constraints & rationale

- Stack: Vite + React (JSX, Tailwind, lucide-react), `@/` path alias per `.bolt/prompt` instructions.
- Products stored with both `displayName` (Indonesian) and English original name; English name is sent in WhatsApp order messages.
- Known products: "Dekorasi Ranjang Bayi" (Hospital Bed Decoration For Baby) — Rp 385.000, Bayi category, "Baru" label; "Bucket Bayi Perempuan" also in Bayi category.

## Open questions & assumptions

- Prices, colors, and product options may change on request — treat as easily editable data.
- Assumed categories beyond "Bayi" may exist or be added later.