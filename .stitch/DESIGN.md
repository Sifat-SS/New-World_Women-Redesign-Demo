# New World Women: Design System

This document defines the visual language for the New World Women (NWW) redesign. It prioritizes a "Spiritual Sanctuary" aesthetic that feels modern, premium, and trustworthy.

## 1. Color Palette

- **Deep Sanctuary (Primary)**: `#5B2245` (Maroon/Plum). Use for headers, primary backgrounds, and bold accents.
- **Eternal Wisdom (Accent)**: `#D4A017` (Gold/Ochre). Use for highlights, special callouts, and emphasis icons.
- **Radiant Rose (Secondary)**: `#A97A87` (Muted Rose). Use for subheaders, icons, and interactive elements.
- **Nurturing Cream (Background)**: `#FFF8F2` (Off-white). Primary background for content areas to ensure readability and warmth.
- **Pure Insight (Surface)**: `#FFFFFF`. Use for cards and elevated components within the Cream background.

## 2. Typography

- **Headings (Serif)**: `Playfair Display`. Use for hero titles and section headers. High-contrast, elegant, and sophisticated.
- **Headings (Sans-Serif)**: `Avenier Heavy`. Use for functional headers and bold emphasizes.
- **Body & Navigation**: `Alata` (fallback `Avenir Light`). Highly legible sans-serif for reading and navigation.

## 3. Visual Rules (Glassmorphism & Airy)

- **Gradients**: Use soft linear gradients combining `#5B2245` (60%) and `#A97A87` (40%) for hero backgrounds.
- **Transparency**: Implement glassmorphism using the Cream/White backgrounds with `0.7` opacity and `blur(12px)` for navigation bars and overlay cards.
- **Borders**: Subtle `1px` solid borders using the Maroon (#5B2245) or Gold (#D4A017) at low opacity (0.3).
- **Shadows**: Soft, multi-layered shadows (e.g., `0px 4px 12px rgba(91, 34, 69, 0.08)`) to create depth without harshness.

## 4. Components

- **Primary Button**: Cream background (#FFF8F2), Maroon border (1px solid #5B2245), 12px rounded corners.
- **High-Contrast CTA**: Gold background (#D4A017), White text, 12px rounded corners.
- **Modular Cards**: White background, subtle shadow, 16px corner radius.

---

## 5. Design System Notes for Stitch Generation (REQUIRED)

When generating screens for New World Women, adhere to these rules:
1. **Never use baked-in text** on images. Use semantic HTML/CSS overlays.
2. **Modernize the spiritual theme** with glassmorphism and airy spacing.
3. **Typography**: Use Playfair Display for headings and Alata for body.
4. **Primary CTA**: Deep Sanctuary (#5B2245) or Eternal Wisdom (#D4A017) buttons.
5. **Layout**: Responsive, full-width with a maximum container of 1200px.
