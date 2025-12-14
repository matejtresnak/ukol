# GUI pro Ubuntu Server – přehled a instalace

## Aktivace VirtualBox funkcí (Guest Additions)
```bash
sudo apt update
sudo apt install -y build-essential linux-headers-$(uname -r)
sudo mount /dev/sr0 /mnt
cd /mnt
sudo ./VBoxLinuxAdditions.run
sudo reboot
```

---

## 1. Úvod

Ubuntu Server je standardně dodáván bez grafického rozhraní, aby šetřil výkon a minimalizoval spotřebu systémových prostředků. V mnoha případech však administrátorům vyhovuje mít k dispozici lehké desktopové prostředí, například:

- k pohodlné správě systému,
- k používání aplikací (webový prohlížeč, textový editor, správce souborů),
- k administraci bez nutnosti pracovat výhradně přes terminál.

Tento dokument popisuje tři osvědčená GUI řešení:

- **LXDE / Lubuntu (LXQt)** – nejlehčí prostředí,
- **MATE** – středně lehké, vyvážené,
- **GNOME (Ubuntu Desktop)** – plnohodnotné, ale nejnáročnější.

---

## 2. Porovnání GUI prostředí

### 2.1 Přehledová tabulka

| Vlastnost | LXDE / Lubuntu (LXQt) | MATE | GNOME (Ubuntu Desktop) |
|---------|----------------------|------|------------------------|
| Náročnost RAM | ~300–400 MB | ~500–600 MB | ~700–1 000+ MB |
| Náročnost CPU | Velmi nízká | Nízká | Střední |
| Rychlost | ⚡ Nejrychlejší | Velmi rychlá | Pomalější |
| Modernost UI | Základní | Klasický desktop | Nejmodernější |
| Funkce | Minimální | Vyvážené | Velmi široké |
| Vhodné pro | Starší HW, VM, servery | Administrace, běžná práce | Vývoj, uživatelská práce |
| Správce oken | OpenBox / LXQt WM | Marco | Mutter / Wayland |
| Doporučeno pro | 1–2 GB RAM | 4+ GB RAM | 6+ GB RAM |

---

## 3. Podrobné charakteristiky GUI

### 3.1 LXDE / Lubuntu (LXQt) – nejlehčí GUI pro servery a VM

**Výhody:**
- extrémně nízké nároky (ideální pro virtualizaci),
- velmi rychlé a svižné prostředí,
- jednoduché ovládání vhodné pro administraci,
- minimum procesů běžících na pozadí,
- rychlé starty i vypínání systému.

**Nevýhody:**
- málo funkcí,
- žádné pokročilé grafické efekty,
- jednoduchý design,
- menší množství předinstalovaných nástrojů.

**Doporučení:**
Zvolte LXDE, pokud chcete:
- co nejnižší spotřebu RAM,
- jednoduché prostředí pouze pro správu serveru,
- maximální rychlost a odezvu systému.

---

### 3.2 MATE – vyvážené rozhraní s klasickým vzhledem

**Výhody:**
- dobrý kompromis mezi výkonem a funkcemi,
- klasické menu, panely a pracovní plocha (styl GNOME 2),
- nízká spotřeba systémových prostředků,
- vysoká stabilita.

**Nevýhody:**
- o něco vyšší náročnost než LXDE,
- konzervativní vzhled,
- méně moderních funkcí než GNOME.

**Doporučení:**
Zvolte MATE, pokud chcete:
- klasické desktopové prostředí s nízkou zátěží,
- stabilní GUI pro každodenní administraci,
- nepřeplácané rozhraní bez zbytečných efektů.

---

### 3.3 GNOME (Ubuntu Desktop) – moderní, nejvíce funkcí, nejnáročnější

**Výhody:**
- nejmodernější uživatelské rozhraní,
- výborná integrace s Ubuntu,
- podpora Waylandu, gest a moderní správy oken,
- silné vestavěné aplikace (Files, Software Center aj.).

**Nevýhody:**
- nejvyšší nároky na RAM a CPU,
- pomalé na slabších strojích a virtuálních serverech,
- menší přizpůsobitelnost bez rozšíření.

**Doporučení:**
Zvolte GNOME, pokud chcete:
- plnohodnotný desktop jako Ubuntu Desktop,
- moderní UX,
- pracovat jako administrátor i běžný uživatel zároveň.

---

## 4. Instalace jednotlivých GUI

### 4.1 Instalace LXDE / Lubuntu (LXQt)
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install lubuntu-desktop -y
sudo reboot
```

### 4.2 Instalace MATE
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install ubuntu-mate-desktop -y
sudo reboot
```

### 4.3 Instalace GNOME (Ubuntu Desktop)

Plná verze:
```bash
sudo apt install ubuntu-desktop -y
```

Odlehčená verze:
```bash
sudo apt install ubuntu-desktop-minimal -y
```

---

## 5. Klíčové rozdíly mezi prostředími

### Proč zvolit LXDE?
- nepotřebujete moderní funkce,
- chcete maximální rychlost,
- VM má omezenou RAM,
- server slouží čistě k administraci.

### Proč zvolit MATE?
- chcete rozumný kompromis,
- klasické menu a panely,
- stabilní a přehledné GUI pro server.

### Proč zvolit GNOME?
- chcete stejné prostředí jako Ubuntu Desktop,
- vyžadujete moderní uživatelské rozhraní,
- VM/server má dostatek prostředků (8 GB RAM a více).

---

## 6. Doporučení pro virtualizované servery (VirtualBox)

| Požadavek | Doporučené GUI |
|----------|---------------|
| Nejnižší zátěž | LXDE / Lubuntu |
| Klasický desktop | MATE |
| Nejmodernější prostředí | GNOME |
| VM má 2–4 GB RAM | LXDE nebo MATE |
| VM má 8+ GB RAM | GNOME |

---

## 7. Funkcionalita GUI prostředí

### LXDE / Lubuntu
- minimalistické prostředí určené pro základní použití,
- jednoduchá správa oken,
- základní menu aplikací,
- jednoduchý panel a widgety.

**Neobsahuje:**
- pokročilé efekty,
- moderní systémové centrum,
- sandbox aplikací nebo hlubší integraci.

➡️ LXDE nabízí pouze nezbytné minimum.

---

### MATE
- plnohodnotné klasické desktopové prostředí,
- více panelů, modulární konfigurace,
- správce oken Marco,
- správce souborů Caja,
- vestavěné systémové nástroje (napájení, vzhled, disky, centrum řízení).

➡️ MATE připomíná Windows 7 / GNOME 2.

---

### GNOME
- nejkomplexnější a architektonicky nejmodernější prostředí,
- GTK4 aplikace,
- GNOME Shell, Extensions,
- sofistikovaný multitasking a práce s pracovními plochami,
- hluboká integrace s Waylandem.

➡️ GNOME je funkčně nejpokročilejší, ale nejnáročnější.

---

## 8. Aplikace dodávané v jednotlivých prostředích

### LXDE
| Kategorie | Aplikace |
|---------|----------|
| Správce souborů | PCManFM |
| Terminál | LXTerminal |
| Editor textu | Leafpad |
| Panel | LXPanel |
| Správce oken | OpenBox |

---

### MATE
| Kategorie | Aplikace |
|---------|----------|
| Správce souborů | Caja |
| Terminál | MATE Terminal |
| Editor textu | Pluma |
| Panel | Mate Panel |
| Centrum nastavení | Mate Control Center |

---

### GNOME
| Kategorie | Aplikace |
|---------|----------|
| Správce souborů | Nautilus (Files) |
| Software Store | GNOME Software |
| Editor textu | Gedit / Text Editor |
| Nastavení | GNOME Settings |
| Notifikace | Integrované centrum |

---

## 9. Přizpůsobitelnost

- **LXDE** – základní konfigurace, omezené možnosti.
- **MATE** – velmi dobré možnosti přizpůsobení panelů, témat a chování oken.
- **GNOME** – nízká přizpůsobitelnost bez rozšíření, vysoká s GNOME Extensions.

---

## 10. Správci oken – architektura

| Prostředí | Správce oken | Typ |
|---------|-------------|-----|
| LXDE | OpenBox | Velmi lehký |
| MATE | Marco | Tradiční, stabilní |
| GNOME | Mutter | Moderní compositor, Wayland |

---

## 11. Pracovní workflow

- **LXDE** – klasické menu, minimum pracovních ploch.
- **MATE** – tradiční práce s panely a okny.
- **GNOME** – Activities Overview, gesta, práce s více plochami.

---

## 12. Závěrečné shrnutí

- **LXDE / Lubuntu** – nejrychlejší a nejméně náročné prostředí, ideální pro administraci serverů.
- **MATE** – vyvážený desktop vhodný pro servery i běžné uživatele.
- **GNOME** – nejmodernější a nejfunkčnější, ale nejnáročnější.

Pokud je cílem čistě administrace serveru, doporučuje se:

👉 **MATE** – nejlepší kompromis

nebo

👉 **LXDE** – při extrémně nízkých nárocích na výkon.

