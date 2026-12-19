<div align="center">

# ✨ Ultimate Icon Vault ✨

### 26,130 free SVG icons · 9 curated packs · one repo

<img src="https://img.shields.io/badge/icons-26%2C130-7c3aed?style=for-the-badge" alt="26,130 icons"/>
<img src="https://img.shields.io/badge/packs-9-06b6d4?style=for-the-badge" alt="9 packs"/>
<img src="https://img.shields.io/badge/format-SVG-f97316?style=for-the-badge" alt="SVG"/>
<img src="https://img.shields.io/badge/license-CC%20BY%204.0-22c55e?style=for-the-badge" alt="CC BY 4.0"/>

**Every icon you need for apps, websites and dashboards — outline, bold, duotone, solid and more, ready to drop into any project.**

[📦 Browse the packs](#-the-packs) · [🚀 Quick start](#-quick-start) · [⚖️ Licenses & attribution](#️-licenses--attribution)

</div>

---

## 📦 The Packs

| Pack | Icons | Styles | Author | License |
|---|---:|---|---|---|
| [**Solar Icons**](solar-icons/) | 7,477 | Bold · Bold Duotone · Broken · Line Duotone · Linear · Outline | 480 Design / R4IN80W | CC BY 4.0 |
| [**7000+ Free UI Icons**](7000-free-ui-icons/) | 6,300 | Mixed UI, flags, brands & more | Cristian Muñoz | CC BY 4.0 |
| [**Uicons by Flaticon**](uicons-flaticon/) | 2,988 | Regular · Bold · Solid × Rounded · Straight | Flaticon | CC BY 4.0 |
| [**Hicon**](hicon/) | 2,770 | Linear · Outline · Bold × dark · white | Hadi Sharifani | CC BY 4.0 |
| [**IconaMoon**](iconamoon/) | 2,432 | 8 styles × 304 icons | Dariush | CC BY 4.0 |
| [**Free Icon Pack 1800+**](free-icon-pack-1800/) | 1,938 | Filled · outline · duotone · light | Leonid Tsvetkov | Free — personal & commercial |
| [**COCO Icon Pack**](coco-icon-pack/) | 1,064 | Bold · Duotone · Line · Twocolors | Amirbaqian | CC BY 4.0 |
| [**Free UI Icons (Streamline)**](free-ui-icons-streamline/) | 1,001 | Interface essentials & more | Streamline | CC BY 4.0 ⚠️ see note |
| [**Icon Pack 1600+ (HI.icons)**](icon-pack-1600-hi/) | 160 | Outline · filled | HI.icons | CC BY 4.0 |
| **Total** | **26,130** | | | |

> [!NOTE]
> Counts above are the exact number of `.svg` files in each folder of this repo, verified at publish time.
> The HI.icons pack contains the 160 free icons from that set; the full 1,600+ version is a paid product from its author.

> [!WARNING]
> **Streamline restriction:** icons in `free-ui-icons-streamline/` are free for personal and commercial use **with attribution** ("Icons from Streamline"), but Streamline's license does **not** allow resale or redistribution of the icons as a standalone icon set, use in logos/trademarks, or claiming ownership. Keep that in mind before re-sharing that folder.

---

## 🚀 Quick Start

### Clone everything

```bash
git clone https://github.com/ryoaonetsuki/ultimate-icon-vault.git
```

### Use a single icon by URL (no clone)

```
https://raw.githubusercontent.com/ryoaonetsuki/ultimate-icon-vault/main/solar-icons/Linear/Essentional%2C%20UI/Home.svg
```

### HTML

```html
<img src="https://raw.githubusercontent.com/ryoaonetsuki/ultimate-icon-vault/main/hicon/linear/dark/Home%201.svg" width="24" height="24" alt="Home"/>
```

### React

```jsx
import HomeIcon from "./ultimate-icon-vault/solar-icons/Linear/Essentional%2C%20UI/Home.svg";

export default function Nav() {
  return <img src={HomeIcon} width={24} height={24} alt="Home" />;
}
```

### Flutter

```yaml
# pubspec.yaml
flutter:
  assets:
    - assets/icons/
```

```dart
import 'package:flutter_svg/flutter_svg.dart';

SvgPicture.asset('assets/icons/Home.svg', width: 24, height: 24)
```

---

## 🗂️ Folder Structure

```
ultimate-icon-vault/
├── solar-icons/               7,477 · 6 styles
├── 7000-free-ui-icons/        6,300
├── uicons-flaticon/           2,988 · fi-rr / fi-br / fi-sr …
├── hicon/                     2,770 · linear / outline / bold × dark / white
├── iconamoon/                 2,432 · by category
├── free-icon-pack-1800/       1,938
├── coco-icon-pack/            1,064 · Bold / Duotone / Line / Twocolors
├── free-ui-icons-streamline/  1,001 ⚠️ attribution + no standalone redistribution
└── icon-pack-1600-hi/           160 · free subset
```

---

## ⚖️ Licenses & Attribution

These icons were **not** drawn by the curator of this repo. Each pack belongs to its original author and was exported from its free Figma Community release. Most packs are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use, including commercially, **as long as you credit the author**.

| Pack | Credit | Source |
|---|---|---|
| Solar Icons | 480 Design / R4IN80W | [Figma Community](https://www.figma.com/community/file/1166831539721848736/solar-icons-set) |
| 7000+ Free UI Icons | Cristian Muñoz | [Figma Community](https://www.figma.com/community/file/1311159026125960259/7000-free-ui-icons) |
| Uicons | Flaticon | [Figma Community](https://www.figma.com/community/file/952131925958384905/uicons-by-flaticon-free-interface-icons) |
| Hicon | Hadi Sharifani | [Figma Community](https://www.figma.com/community/file/1023171235158207826/hicon-free-icon-pack-2700-editable-icons) |
| IconaMoon | Dariush | [Figma Community](https://www.figma.com/community/file/1014143897459418663/iconamoon-1-1-2400-icons-8-styles) |
| Free Icon Pack 1800+ | Leonid Tsvetkov | [Figma Community](https://www.figma.com/community/file/886554014393250663/free-icon-pack-1800-icons) |
| COCO Icon Pack | Amirbaqian | [Figma Community](https://www.figma.com/community/file/944228750903853832/coco-icon-pack-600-editable-icons) |
| Free UI Icons | Streamline — "Icons from Streamline" | [Figma Community](https://www.figma.com/community/file/1063138616574654762/free-ui-icons-open-source-vector-icon-set-svg) |
| Icon Pack 1600+ | HI.icons | [Figma Community](https://www.figma.com/community/file/1159604531253325245/icon-pack-1600-icons-160-free-icons) |

---

<div align="center">

Curated & assembled by **[Salman Biswas (Ryo Aonetsuki)](https://github.com/ryoaonetsuki)** — Indie Developer, Bangladesh 🇧🇩

⭐ Star this repo if it saved you time!

</div>
