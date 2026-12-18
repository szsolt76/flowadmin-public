# Változások

## 2.0 – 2026-12-18
Az első végleges 2.0-s kiadás: a Zsen Admin új neve FlowAdmin. A 2.0 előzetes kiadásainak (alpha, beta1–beta16)
minden újdonságát tartalmazza, köztük:
- **FlowAdmin név és Flow Frame ablakstílus**: saját fejléc a verzióval, mintákból választható ablakgombok,
  animációk, ablakárnyék és lekerekített sarkok, a párbeszédablakokban is.
- **Licenc és önfrissítés** (beta16): ingyenes mód legfeljebb 20 mentett kapcsolattal, támogatói kulccsal
  korlátlan; a program magától frissül a nyilvános flowadmin-public tárolóból.
- **SSH beépített terminállal, Azure Virtual Desktop / Windows 365, billentyűkombinációk küldése**, új
  megjelenési beállítások.
- **Leírás**: a README, a telepítő tájékoztatója és a képernyőképek a FlowAdmin nevével és új felületével.

## 2.0-beta16 – 2026-12-18 (előzetes kiadás)
- **Licenc (ingyenes és támogatói mód).** A FlowAdmin továbbra is ingyenes, és kulcs nélkül is minden
  funkciója működik. Az egyetlen korlát ingyenes módban: legfeljebb **20 mentett kapcsolat** (RDP / VNC / SSH)
  lehet az adatbázisban. Támogatói kulccsal a mentett kapcsolatok száma korlátlan.
  - Az Azure Virtual Desktop munkaterületről érkező asztalok és alkalmazások nem számítanak bele.
  - A korlát fölötti, már meglévő kapcsolatok megmaradnak és használhatók (pl. közös adatbázisból vagy a kulcs
    eltávolítása után), csak újat nem lehet menteni, amíg a szám a korlát fölött van.
  - A korlát az új kapcsolatnál, a másolásnál, a gyors kapcsolódás „mentés a listába” lehetőségénél és az
    importálásnál (mRemoteNG, JSON) érvényes; importáláskor a beférő kapcsolatok bekerülnek, a program jelzi,
    hány maradt ki.
  - Új **Támogatás** ablak (az oldalsáv alján a szív gomb, vagy Beállítások → Adatok → Támogatás és licenc):
    a jelenlegi mód és a mentett kapcsolatok száma, támogatás Revoluton QR-kóddal, a kapott támogatói kulcs
    beillesztése vagy .lic fájlból betöltése, gépazonosító, a kulcs eltávolítása. Támogatói módban a szív
    kiemelőszínnel telik ki.
  - A kulcsot a Licence Manager adja ki (FLADM termék); a program offline, a nyilvános kulccsal ellenőrzi.
- **Önfrissítés** (mint a FlowMailben). A FlowAdmin induláskor és naponta megnézi, van-e újabb kiadás a
  nyilvános [flowadmin-public](https://github.com/szsolt76/flowadmin-public) tárolóban. Ha van, a munkaterület
  tetején sáv jelzi, a telepítő a háttérben letöltődik, és egy gombbal telepíthető:
  - Windowson az MSI a FlowAdmin bezárása után települ (folyamatjelzővel, a rendszer rendszergazdai
    jóváhagyást kér), majd a program újraindul. Ha futó munkamenet miatt nem lépsz ki, a frissítés a
    következő kilépéskor települ.
  - Debianon a .deb a rendszer jelszókérőjével (pkexec) települ, utána a program újraindul.
  - Forrásból futtatva a letöltés a böngészőben nyílik meg.
  - Előzetes (beta) verziót futtatók az újabb előzetes kiadásokat is megkapják; a végleges verzió csak
    végleges kiadásról szól. Az „×” gombbal az adott verzió elhessegethető.
  - Beállítások → Adatok → Támogatás és frissítés: az automatikus keresés kikapcsolható, és van „Frissítés
    keresése most” gomb.
- A kiadások (Windows .msi, Debian .deb), a latest.json és ez a változásnapló a flowadmin-public repóba is
  felkerülnek; a forráskód a privát repóban marad.

## 2.0-beta15 – 2026-12-18 (előzetes kiadás)
- Flow Frame ablakstílus: a fejlécben Flow**Admin** felirat és a verzió kiemelőszínű kapszulában; az ablakgombok
  stílusa mintákból választható (Beállítások → Megjelenés → Ablakgombok, azonnali előnézettel); a
  párbeszédablakok is saját fejlécet, árnyékot és lekerekített sarkokat kaptak, és az üres részüknél fogva
  húzhatók.

## 2.0-beta14 – 2026-12-18 (előzetes kiadás)
- Ablakgombok, animációk és ablakárnyék a FlowConnectből: választható ablakgomb-stílusok, animációk és azok
  időtartama, saját ablakárnyék kész beállításokkal, lekerekített ablaksarkok.

## 2.0-beta13 – 2026-12-18 (előzetes kiadás)
- Saját fejléc a rendszer címsora helyett (ikon, név, a munkamenetek állapota, saját ablakgombok); a
  Beállítások → Megjelenés → „Saját fejléc” kapcsolóval visszaállítható a rendszer címsora.

## 2.0-alpha1 … 2.0-beta12 – 2026-11-21 … 2026-12-15 (előzetes kiadások)
- A 2.0 fő újdonságai: SSH beépített terminállal, Azure Virtual Desktop / Windows 365, billentyűkombinációk
  küldése, új megjelenés (sémaválasztó, „Rendszer” séma, üveghatás), több gépen közös adatbázis
  összefésüléssel. A részletek a README-ben.

## 1.7.1 és korábbi – 2026-11-10 … 2026-11-16
- A FlowAdmin (korábban Zsen Admin) első kiadásai: RDP (FreeRDP) és VNC kapcsolatok, kártyás kezdőlap,
  kedvenc-csoportok, jegyzetek, mRemoteNG import, titkosított jelszótár.
