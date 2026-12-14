# Reklamní kampaň: Tři sestry – Open Air Tour 2026

Školní projekt do předmětu **Webové technologie / Online marketing (MKT 1)** – tvorba dvou designově sladěných reklamních bannerů a jejich nasazení na ukázkovou webovou stránku hudebního magazínu.

## 1. Návrh reklamní kampaně
* **Propagovaná událost:** Koncert kapely **Tři sestry – Open Air Tour 2026** (15. 8. 2026, Ledárny Braník, Praha).
* **Cílová skupina:** Muži a ženy ve věku 20–55 let z Prahy a okolí, fanoušci českého punk rocku, rocku a hospodského rocku, návštěvníci letních open-air koncertů a hudebních festivalů.
* **Vizuální identita a prvky obou variant:**
  * **Barvy:** Tmavě černé pozadí (`#141414`), karmínově červená (`#B71C1C`), výrazná hořčicově žlutá/zlatá (`#FFB300`) pro CTA tlačítko a akcenty, bílá (`#FFFFFF`) pro čitelnou typografii.
  * **Značka:** Tři sestry (Punk rock legenda).
  * **Hlavní sdělení:** *Open Air Tour 2026 – 15. 8. 2026, Ledárny Braník, Praha*.
  * **Výzva k akci (CTA):** *„Koupit lístky →“*.

## 2. Struktura projektu a velikost souborů
```text
tri-sestry-kampan/
├── index.html                  # Ukázková webová stránka (hudební magazín)
├── banner-300x250.html         # Varianta B – Animovaný HTML5 banner (300×250 px)
├── assets/
│   └── banner-728x90.png       # Varianta A – Statický PNG banner (728×90 px)
└── README.md                   # Dokumentace projektu
```

### Datová velikost reklamních bannerů
* **Varianta A – Statický banner (`assets/banner-728x90.png`):** `10452 B` (10.21 KB)
* **Varianta B – Animovaný HTML5 banner (`banner-300x250.html`):** `3470 B` (3.39 KB) *(veškeré CSS styly a animace jsou obsaženy přímo v souboru, externí soubory nemá, takže celkový součet souborů této varianty je `3470 B`)*

## 3. Odkazy a UTM parametry
Obě varianty jsou klikatelné a vedou na stejnou cílovou stránku (`https://www.trisestry.cz/koncerty`), přičemž se odlišují parametrem `utm_content`:
* **Statický banner (728×90):** `?utm_source=hudebni_magazin&utm_medium=display_banner&utm_campaign=open_air_tour_2026&utm_content=staticky_728x90`
* **HTML5 banner (300×250):** `?utm_source=hudebni_magazin&utm_medium=display_banner&utm_campaign=open_air_tour_2026&utm_content=html5_300x250`

## 4. Porovnání: Kdy zvolit statický a kdy animovaný banner?
* **Statický banner (JPG/PNG)** je vhodný tehdy, když potřebujeme **maximální kompatibilitu** napříč reklamními sítěmi, minimální datovou velikost a rychlé načítání i na pomalejším připojení. Skvěle funguje u jednoduchých a okamžitě čitelných sdělení (např. sleva, termín akce), kde uživatel pochopí nabídku během zlomku sekundy bez nutnosti čekat na průběh animace.
* **Animovaný banner (HTML5)** se vyplatí v momentě, kdy chceme **více upoutat pozornost** v konkurenci okolního obsahu na stránce, zdůraznit výzvu k akci (např. pulzujícím tlačítkem) nebo postupně odkrýt více informací v omezeném prostoru (např. název kapely, termín a následně CTA). Vyžaduje však více práce při tvorbě a testování zobrazení v různých prohlížečích.
