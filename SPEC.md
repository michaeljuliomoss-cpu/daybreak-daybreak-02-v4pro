# Daybreak Books — Head-to-Head Build Spec

## Concept
A small used-bookshop in Brooklyn called **Daybreak Books**. Single-screen landing page. NOT a tool / SaaS / trendy coffee shop. Books. Quiet. Concrete floors, daylight, real people reading.

## Constraints
- Single file `index.html` at the project root (NOT in a `build/` subdir — Vercel expects it at root for static serving).
- Mobile-first. Single viewport, max 800–900px wide.
- Tailwind via `https://cdn.tailwindcss.com` OR pure inline `<style>` — your call.
- ONE Google Fonts preconnect + display=swap. Fraunces (display) + DM Sans (body) OR use system stack if simpler.
- Sticky header (~64px). Hero `min-h-[100svh]`.
- One CSS placeholder shape where a hero image would go — pick something NOT clip-art.
  - Recommended: a CSS gradient rectangle with an inset radial glow + a faint book-stack silhouette using nested `<div>`/CSS. Or a single rounded CSS blob. Tasteful.
- CSS tokens for color. 70-20-10:
  - 70% surface: `#F5EFE6` (warm paper white)
  - 20% accent: `#1B2A41` (chapter-blue ink)
  - 10% ink: `#1A1A1A` (true black)
- Sticky header wordmark "Daybreak Books". Anchor link "Visit Us" hidden <md.
- Hero: H1 (Fraunces, 56–72px desktop / 36–44px mobile, weight 600–700).
- Subhead (DM Sans, 18–20px, ink).
- Single CTA button (accent bg, paper text, hover lift).
- Tagline (italic, 14px, opacity 0.7).
- Micro-detail caption (12px uppercase tracking) under the placeholder hero shape.
- Footer (single line, 13px, opacity 0.6, centered).

## Copy (use EXACTLY from COPY.md)
- Decode the `(at)` → `@` and `(dot)` → `.` substitutions in the footer string ONLY.

## Hard rules
- NO real images.
- NO `<img>` tags.
- NO placeholder.com.
- NO emoji anywhere.
- NO "Welcome!" filler.
- NO testimonials.
- NO JavaScript beyond the Tailwind CDN `<script>` tag (if you use Tailwind).
- NO console errors.
- every tag must close properly.
- H1 fades up 300ms via CSS keyframes (only animation).
- Button has CSS hover lift, focus ring.
- file under 25KB.

## Headline flexibility (your call)
The COPY.md gives you a literal headline. Use it as-is. Edits to copy: only allowed to swap tagline or caption if you have a strong reason — otherwise verbatim.

## Validation
After writing, read it back. Confirm:
- Tag balance: html, body, style, head all paired
- Tailwind CDN URL exact: `https://cdn.tailwindcss.com`
- All Google Fonts URLs in the form: `https://fonts.googleapis.com/css2?...&display=swap`
- No emoji in source bytes
- File under 25KB
- H1 font-size in spec range
- CTA `mailto:` link correct with URL-encoded subject
