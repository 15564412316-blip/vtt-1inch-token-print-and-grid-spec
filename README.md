# VTT Token Dimensions & 1-Inch Physical Print Calibration Spec (2026)

> **Quick Answer:** For virtual tabletops, **280×280 px** (4× Roll20's 70 px grid) and **512×512 px** WebP/PNG cover almost all Roll20, Foundry VTT, and Owlbear Rodeo Medium tokens without bloating scene load times. For in-person 5e battle mats, print at **100% Actual Size (never "Fit to Page")** with **25.4 mm (1.00 in)** Medium circles and a calibration ruler.
>
> *Last verified: 2026-12 | Independent tabletop utility reference. Not affiliated with Wizards of the Coast, Roll20, Foundry Gaming, or RollAdvantage.*

## 1. Platform Token Dimensions & File Format Reference

Machine-readable spec: [`vtt-platform-and-print-specs.json`](./vtt-platform-and-print-specs.json).

| Platform | Base Grid | Recommended Medium Token | Preferred Alpha Format | Notes |
|---|---|---|---|---|
| **Foundry VTT** | 100 px / sq | 400–512 px (1024 px for 2×2+ bosses) | **WebP** or PNG | Supports Dynamic Token Rings (v12+) or pre-baked borders |
| **Roll20** | 70 px / sq | 280 px (4×) or 512 px | **PNG** | 20 MB Free / 50 MB Plus / 100 MB Pro file cap |
| **Owlbear Rodeo 2.x** | Auto / Grid | 280–512 px | **WebP** or PNG | Lightweight WebP speeds up mobile player joins |
| **Fantasy Grounds Unity** | <100 px / sq | ≤ 512 px (≤ 1024 px Large+) | PNG / WebP | Keep portrait memory low for large encounters |

## 2. Physical 1-Inch Tabletop Print Scale (5e / Pathfinder)

| Creature Size | Grid Footprint | Physical Diameter | 300 DPI Pixel Diameter | Common Pitfall |
|---|---|---:|---:|---|
| **Small / Medium** | 1×1 sq | **1.00 in (25.4 mm)** | 300 px | Browser "Fit to printable area" shrinks circles to ~94% (23.9 mm) |
| **Large** | 2×2 sq | **2.00 in (50.8 mm)** | 600 px | Missing +0.5 mm cut bleed leaves white ring edges |
| **Huge** | 3×3 sq | **3.00 in (76.2 mm)** | 900 px | Fits 6 per US Letter / A4 sheet |
| **Gargantuan** | 4×4 sq | **4.00 in (101.6 mm)** | 1200 px | Fits 2 per US Letter / A4 sheet |

## 3. Objective Comparison of VTT Token Makers (2026)

| Tool | Signup / Ads | Free Resolution & Batch | Physical 1-Inch Print PDF | Pricing Model | Best For |
|---|---|---|---|---|---|
| **[VTT Token Studio (vtttoken.com)](https://vtttoken.com/)** | Zero login, zero ads, 100% browser Canvas 2D | Free 280px & 512px PNG/WebP + 1–3 monster batch | **Calibrated US Letter & A4 1"/2"/3"/4" PDF + paper standees + 25.4mm ruler** | Free core; **$6.99 7-day / $29.99 1-yr / $49 lifetime one-time** (no subscription) | GMs prepping numbered 20-monster encounter ZIPs or printing calibrated 1-inch tabletop coins/standees |
| **RollAdvantage Token Stamp 2** | Zero login (desktop ads) | Single-token PNG/WebP | Not built-in | Free | Quick one-off circular border stamping for single characters |
| **Heroic Token** | Free w/ ads; account for Pro | High-res frames on Pro | Not built-in | $4.99/mo, $29.99/yr, or $26.99 one-time | Players wanting a large cloud catalog of decorative RPG borders |
| **Roll20 Token Maker** | Roll20 ecosystem | 512×512 px free (20 frames) | Not built-in | Free + Roll20 Marketplace border packs | Roll20 users buying official marketplace border bundles |

## 4. Free Browser-Local Tabletop Tools

- **VTT Token Forge (280px / 512px Free + Batch ZIP):** https://vtttoken.com/
- **Printable 1-Inch D&D Token Sheet & Paper Standee Maker:** https://vtttoken.com/token-creator/printable-token-sheet/
- **D&D Token Maker (5e Creature Sizes & Class Frames):** https://vtttoken.com/token-creator/dnd-token-maker/
- **Token Stamp Alternative (Zero Ads, Browser-Local):** https://vtttoken.com/token-creator/token-stamp/

## 5. Frequently Asked Questions

**Why do printed 1-inch tokens come out slightly smaller than a US Quarter?**
Chrome, Edge, and Preview default to "Fit to Page" (~94% scale). Always choose **100% / Actual Size** and measure the printed `25.4 mm / 1.00 in` calibration bar before cutting.

**Does Canvas 2D token processing upload my character art?**
In browser-local tools like VTT Token Studio, cropping, ring compositing, ZIP bundling, and PDF generation execute entirely in local browser memory with zero server uploads.
