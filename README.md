# GUI pro Ubuntu Server: Průvodce výběrem a instalací

[cite_start]Ubuntu Server je standardně dodáván bez grafického rozhraní, aby šetřil výkon a minimalizoval spotřebu zdrojů[cite: 8]. [cite_start]V mnoha případech však administrátorům vyhovuje mít k dispozici lehké desktopové prostředí pro pohodlnou správu systému a používání aplikací[cite: 9, 10, 11].

[cite_start]Tento dokument popisuje tři osvědčená řešení: **LXDE (Lubuntu)**, **MATE** a **GNOME**[cite: 13].

---

## 📊 1. Porovnání prostředí

[cite_start]Níže uvedená tabulka shrnuje nároky a vlastnosti jednotlivých prostředí[cite: 16].

| Vlastnost | LXDE / Lubuntu (LXQt) | MATE | GNOME (Ubuntu Desktop) |
| :--- | :--- | :--- | :--- |
| **Náročnost RAM** | ~300–400 MB | ~500–600 MB | ~700–1 000+ MB |
| **Náročnost CPU** | Velmi nízká | Nízká | Střední |
| **Rychlost** | ⚡ Nejrychlejší | Velmi rychlá | Pomalější |
| **Vzhled** | Základní, minimalistický | Klasický desktop (styl Win 7) | Moderní, dotykový styl |
| **Doporučeno pro** | VM, starší HW (1–2 GB RAM) | Admin stanice (4+ GB RAM) | Vývoj, plný desktop (6+ GB RAM) |

---

## 🛠 2. Instalace a charakteristiky

### 🟦 2.1 LXDE / Lubuntu (LXQt)
[cite_start]**Nejlehčí GUI pro servery a VM** [cite: 18]

* [cite_start]**Výhody:** Extrémně nízké nároky, velmi rychlé starty, minimum procesů na pozadí[cite: 20, 21, 23].
* [cite_start]**Nevýhody:** Málo funkcí, strohý design, žádné pokročilé efekty[cite: 26, 27].
* [cite_start]**Doporučení:** Zvolte, pokud potřebujete co nejnižší spotřebu RAM a maximální rychlost[cite: 31, 33].

**Instalace:**
```bash
# 1. Aktualizace systému
sudo apt update && sudo apt upgrade -y

# 2. Instalace Lubuntu desktopu
sudo apt install lubuntu-desktop -y

# 3. Restart
sudo reboot