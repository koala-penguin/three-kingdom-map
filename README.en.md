English | [한국어](README.md)

# Three Kingdoms 200-Location Historical Atlas v4.0 (3D RTK8-Style) · 三國志 歷史地理 大圖鑑

> A single-file, museum-grade interactive historical atlas mapping the **200 key locations** of *Records of the Three Kingdoms* (正史) and *Romance of the Three Kingdoms* (演義).
> Opens directly in desktop and mobile browsers (including iPhone Safari) with zero installation.

**🔗 Live Site:** https://koala-penguin.github.io/three-kingdom-map/

---

## What's New in v4.0 (3D RTK8-Style)

- **Map-First Editorial Atlas UI**: Floating single-row command bar (`⌘K` / `/` instant spotlight search), collapsible inspector drawer, full-screen gallery view, and Obsidian Ink ↔ Antique Parchment theme switcher.
- **Zero-Blur DPR Canvas Engine & Collision Solver**: Priority-sorted spatial-hash label collision avoidance eliminates overlapping markers at every zoom level; ultra-close pairs (e.g., Xiangyang/Fancheng, Hulao/Sishui) fan out cleanly on click.
- **Chronicle Timeline & Era Territorial Overlays (184–280 CE)**: Scrub across 7 eras (184 Yellow Turban, 190 Anti-Dong Zhuo, 200 Guandu, 208 Red Cliffs, 220 Tripartite, 234 Northern Expeditions, 263 Fall of Shu) with dynamic faction territory polygons.
- **8 Iconic Hero Footprints**: Trace chronological life journeys of Cao Cao, Liu Bei, Sun Quan, Zhuge Liang, Guan Yu, Lü Bu, Zhou Yu, and Sima Yi with animated Bézier march arrows.
- **7 Historical Campaign Tours**: Animated step-by-step march routes with smooth camera fly-to transitions.
- **March Distance & Logistics Calculator**: Computes true Haversine `km`, Eastern Han *li* (`漢里`, ~415.8 m), terrain-adjusted infantry/cavalry/fleet travel days, and estimated grain rations for a 10,000-troop army.
- **Historical Cartography Corrections**: Added the ancient Ji River (濟水), Juyeze, Yunmengze, and Qilian Mountains; removed the anachronistic Hongze Lake; fixed 16 unreachable category items and 10 misnamed entries; added toggleable Han 13 Provinces borders.
- **13-Province Exploration Codex & 3-Mode Geography Quiz**: Track exploration across all 13 Han provinces (200/200), unlock achievement badges, export JSON backups, and play Event/Modern-Location/Figures quizzes.
- **URL Hash Deep-Linking**: Share direct links to any city, era, campaign, or hero (`#loc=7`, `#era=208`, `#tour=CHIBI`, `#hero=ZHUGELIANG`).

## Quick Region Jumps (7 Regions)
All China · Central Plains · Hebei/Liaodong · Guanzhong/Liang · Bashu/Nanzhong · Jingzhou · Jiangdong/Huainan

## Sources & Methodology
- Historical geography follows Tan Qixiang's *The Historical Atlas of China*, Vol. 3 (Three Kingdoms & Western Jin).
- Distances use true great-circle Haversine calculations on modern coordinates converted to Eastern Han *li* (`1 km ≈ 2.405 li`).
