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
Ubuntu Server je standardně dodáván bez grafického rozhraní, aby šetřil výkon a minimalizoval spotřebu zdrojů. V praxi však může být GUI užitečné:

- pohodlná správa systému
- práce s aplikacemi (prohlížeč, editor, správce souborů)
- administrace bez nutnosti čistě terminálového přístupu

V dokumentu jsou porovnána tři běžná GUI prostředí:

- **LXDE / Lubuntu (LXQt)** – nejlehčí
- **MATE** – vyvážené
- **GNOME** – plnohodnotné, nejnáročnější

---

## 2. Porovnání GUI prostředí

### 2.1 Přehledová tabulka

| Vlastnost | LXDE / Lubuntu | MATE | GNOME |
|---------|----------------|------|-------|
| Náročnost RAM | ~300–400 MB | ~500–600 MB | ~700–1000+ MB |
| Náročnost CPU | Velmi nízká | Nízká | Střední |
| Rychlost | ⚡ Nejrychlejší | Velmi rychlá | Pomalější |
| Modernost UI | Základní | Klasický desktop | Nejmodernější |
| Funkce | Minimální | Vyvážené | Velmi široké |
| Správce oken | OpenBox | Marco | Mutter / Wayland |
| Doporučená RAM | 1–2 GB | 4+ GB | 6–8+ GB |

---

## 3. Podrobné charakteristiky

### 3.1 LXDE / Lubuntu (LXQt)
**Výhody:**
- extrémně nízké nároky
- ideální pro VM a servery
- velmi rychlé reakce

**Nevýhody:**
- minimum funkcí
- jednoduchý vzhled

**Vhodné, pokud:**
- máš omezenou RAM
- chceš čistě administrační GUI

---

### 3.2 MATE
**Výhody:**
- dobrý kompromis výkon / funkce
- klasický desktop (GNOME 2 styl)
- stabilita

**Nevýhody:**
- konzervativní vzhled
- méně moderní než GNOME

**Vhodné, pokud:**
- chceš přehledné GUI pro každodenní administraci

---

### 3.3 GNOME
**Výhody:**
- nejmodernější prostředí
- silná integrace s Ubuntu
- Wayland, gesta, moderní aplikace

**Nevýhody:**
- vysoké nároky na výkon
- méně vhodné pro slabé VM

**Vhodné, pokud:**
- máš výkonný stroj
- chceš plnohodnotný desktop

---

## 4. Instalace GUI

### 4.1 Instalace LXDE / Lubuntu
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

### 4.3 Instalace GNOME
Plná verze:
```bash
sudo apt install ubuntu-desktop -y
```
Minimal verze:
```bash
sudo apt install ubuntu-desktop-minimal -y
```

---

## 5. Doporučení pro VirtualBox

| Scénář | Doporučené GUI |
|------|----------------|
| Nejnižší zátěž | LXDE |
| Klasický desktop | MATE |
| Moderní prostředí | GNOME |
| VM 2–4 GB RAM | LXDE / MATE |
| VM 8+ GB RAM | GNOME |

---

## 6. Shrnutí
- **LXDE** – nejrychlejší a nejlehčí, ideální pro administraci
- **MATE** – nejlepší kompromis
- **GNOME** – nejvíce funkcí, ale nejvyšší nároky

👉 Pro serverovou administraci se nejčastěji doporučuje **MATE** nebo **LXDE**.

