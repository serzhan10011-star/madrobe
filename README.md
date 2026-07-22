# 🧥 Madrobe — AI Stylist & Virtual Try-On

**Live product → [madrobe.app](https://madrobe.app)** · with real paying users

Madrobe tries clothes on a user's photo, scans their wardrobe, and suggests outfits — powered by computer vision and LLMs.

## Features
- 👕 **Virtual try-on** from a single photo
- 🧠 **Wardrobe scanner** — recognizes clothing items via Claude Vision
- ✨ **Outfit suggestions** and recommendations
- 💳 Working monetization (subscription / payments)

## Stack
`React` · `TypeScript` · `Vite` · `Tailwind` · `shadcn/ui`
`Supabase` (Edge Functions, Auth, DB) · `fal.ai` (try-on) · `Claude Vision` (wardrobe analysis)
Testing: `Vitest` · `Playwright`

## Architecture (short)
React frontend with Supabase as the backend (Edge Functions `try-on`, `scan-wardrobe`). Image try-on runs through fal.ai; garment analysis through Claude Vision. Payments and users live in Supabase.

> Source is private (commercial product). This is an overview + live demo. Happy to walk through the architecture on request.

📫 serzhan10011@gmail.com · WhatsApp +7 747 722 85 45
