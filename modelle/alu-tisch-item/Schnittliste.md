# Alu-Profiltisch 1200 × 1000 mm – Filament-Trockenkammer mit Förderung, Lagerschublade, verschraubte Wände

Modell: `alu-tisch-item.sc` (SolidCraft, parametrisch, 509 Körper inkl. 80 Referenz-Filamentrollen) · Export: `exporte/step/alu-tisch-item.step`
Profilsystem: **item Profil 8** (Nut 8), Reihe **L**. Alle Maße in mm.

## Eckdaten

| | |
|---|---|
| Breite × Tiefe | Gestell 1200 × 1000, Tischplatte und Wände 1224 × 1012 |
| Höhe Tischoberkante | 800 (40 Stellfuß + 730 Bein + 30 Platte) |
| Schublade oben | Öffnung 1040 × 240, Blende 1034 × 234, Korpus 934 × 800 × 230, innen 910 × 776 × **218** hoch, Vollauszug 800 |
| Schublade unten | Öffnung 1040 × 251, Blende 1034 × 245, Korpus 934 × 800 × 235, innen 910 × 776 × **223** hoch, Vollauszug 800 |
| Filamentrollen | **hochkant**, Ø 200 × 70 (Standard 1 kg): **40 Stück pro Schublade, 80 insgesamt** (je 4 nebeneinander × 10 hintereinander), Rollen bis ca. Ø 215 passen. Oben steht die rechte Reihe (10 Rollen) auf einer Rollenbahn zum Fördern |
| Seitenwände / Rückwand | 12 mm Multiplex, außen auf die Profile geschraubt (Schubfeld). Außenmaß über die Wände 1224 × 1012 |
| Schublade oben | **aktive Trockenkammer** bis 85 °C (auch ABS/ASA), gedämmt, mit Förderung von 10 Rollen (rechte Reihe) direkt zum Drucker |
| Schublade unten | **passive Lagerkammer** (Silica), für PLA und alles, was nicht mitgeheizt werden soll |

### Parameter im Modell

| Name | Wert | Bedeutung |
|---|---|---|
| `B`, `T`, `H` | 1200 / 1000 / 800 | Breite, Tiefe, Höhe Tischoberkante |
| `tp` | 30 | Stärke Tischplatte |
| `hf` | 40 | Höhe Stellfuß |
| `zu` | 60 | Unterrahmen über Beinunterkante |
| `tb` | 19 | Stärke Bodenplatte |
| `hs` | 240 | lichte Höhe der Schubladenöffnung (Filamentrollen hochkant) |
| `ls` | 800 | Länge Schubladenauszug / Korpustiefe |
| `pw` | 6 | Stärke der alten Nut-Füllungen (unterdrückt, ohne Wirkung) |
| `spz` | 3 | Spalt um die Schubladenblenden |
| `zd`, `hd` | 162 / 245 | Unterkante und Höhe der unteren Blende (abgeleitet) |
| `ao`, `au` | 0 | Auszugsweg obere / untere Schublade (0 = zu, `ls` = ganz offen). Inhalt, Griff, Schienen und Energiekette fahren mit |

Wenn du `B` oder `H` änderst, passen sich alle Teile mit an: Profile, Nuten, Winkel, Wände, Dämmung,
Schrauben und Nutensteine. Getestet mit 1400 × 1000 × 900: Alles baut ohne Fehler neu auf, ohne Kollisionen.
Mit `H` = 900 wird die untere Schublade 100 mm höher (die obere bleibt bei `hs`).
Bei kleinerem `T` wird der Platz hinter der Schublade für Heizlüfter und Schläuche knapp. Dann `ls` mit verkleinern
(Rollenraster und Förderteile prüfen).
Die Längen unten gelten für die Standardmaße.

**Zeitleisten-Ordner der Erweiterung:** „Waende verschraubt (Aussteifung)“, „Trockenkammer oben (Daemmung, Heizung, Dichtung)“,
„Filamentfoerderung rechts (10 Rollen, Energiekette, PTFE)“ und „Lagerkammer unten (Silica)“. Die früheren 6-mm-Nutfüllungen
(Ordner „… (optional)“) sind unterdrückt. Für Trocknen und Steifigkeit braucht es die verschraubten Wände.

**Tür-Variante:** Die frühere Plexiglas-Doppeltür ist noch im Modell, aber unterdrückt (Türrahmen, Plexiglas,
Nuten, Stirnschrauben, Türgriffe). Schublade unten und Türen schließen sich gegenseitig aus. Es ist immer nur eine von beiden aktiv.

## Konstruktion – Stabilität und Vibration

- **Beine 80×80**, **Oberzarge 80×40 hochkant** mit Mittelträger: ein sehr steifer oberer Rahmen.
- **Unterrahmen 40×40** und **Trennriegel** zwischen den Schubladen: zwei weitere Rahmenebenen in der Front.
- **32 Winkel** an den Stößen, dazu eine durchgeschraubte Stirnverbindung am Trennriegel. Oben sind es breite Winkel mit 2 Schrauben je Schenkel, damit die Ecken
  nicht nachgeben. Durch die Winkel wackelt der Tisch deutlich weniger als nur mit Stirnverbindern.
- **Tischplatte 30 mm Multiplex**, verschraubt: Sie steift das Gestell zusätzlich aus (Schubfeld) und dämpft durch ihr Gewicht.
- **Seiten- und Rückwand 12 mm Multiplex, fest verschraubt** (56 × M6 in Nutensteinen, Abstand ca. 120–160 mm,
  an Beinen, Oberzarge und Unterrahmen): Sie wirken als Schubfelder und verhindern, dass sich das Gestell zum
  Parallelogramm verschiebt, in beiden Richtungen. Das ist die wichtigste Maßnahme gegen Schwingungen.
  Platten vollflächig auflegen, Schrauben erst nach dem Ausrichten fest anziehen.
- **Stellfüße mit Gummiteller**: zum Nivellieren und zum Entkoppeln vom Boden.

## Schnittliste Aluprofile

| Pos | Profil | Länge | Stk | Bauteil im Modell |
|---|---|---:|---:|---|
| 1 | Profil 8 80×80 L | **730** | 4 | Bein VL / VR / HL / HR |
| 2 | Profil 8 80×40 L | **1040** | 2 | Oberzarge vorne / hinten |
| 3 | Profil 8 80×40 L | **840** | 2 | Oberzarge links / rechts |
| 4 | Profil 8 80×40 L | **920** | 1 | Oberzarge Mitte |
| 5 | Profil 8 40×40 L | **1040** | 2 | Unterrahmen vorne / hinten |
| 6 | Profil 8 40×40 L | **840** | 2 | Unterrahmen links / rechts |
| 7 | Profil 8 40×40 L | **920** | 3 | Bodenträger links / Mitte / rechts |
| 8 | Profil 8 40×40 L | **1040** | 1 | Trennriegel vorne (unter der Schublade) |
| 9 | Profil 8 40×40 L | **920** | 2 | Schubladenträger oben links / rechts (für die Auszüge) |
| 10 | Profil 8 40×40 L | **920** | 2 | Schubladenträger unten links / rechts, liegen auf der Bodenplatte |

Alle Schnitte sind gerade 90°-Schnitte, Toleranz ±0,5 mm.

| Profil | Gesamtlänge | Aufteilung auf 6-m-Stangen (3 mm Sägeschnitt) |
|---|---:|---|
| 80×80 L | 2 920 | 1 Stange ≥ 3 m |
| 80×40 L | 4 680 | 1 Stange: 1040+1040+920+840+840 |
| 40×40 L | 11 240 | ① 3×1040 + 3×920 · ② 4×920 + 2×840 |

### Bearbeitung

| Wo | Bearbeitung | Anzahl |
|---|---|---:|
| Trennriegel, beide Enden | M8-Gewinde in die Kernbohrung schneiden (Ø 6,8 ist vorgebohrt) | 2 |
| Beine vorne (VL, VR), 340 mm unter Beinoberkante, mittig auf der vorderen Nut der Außenseite (20 mm von vorne) | Querbohrung Ø 8,4 durch das Bein (80 mm), außen Senkung Ø 14 × 9 tief | 2 |
| alle anderen Profile | **keine**: Alles wird über Winkel und Nutensteine verschraubt | – |

Da sonst nur gerade gesägt wird, kannst du alles selbst zuschneiden (Kappsäge mit Alu-Sägeblatt)
oder auf Maß gesägt bestellen.

## Platten und Füllungen

| Pos | Material | Maß | Stk | Hinweis |
|---|---|---|---:|---|
| 12 | Multiplex Birke 30 mm | **1224 × 1012** | 1 | Tischplatte, steht links, rechts und hinten 12 mm über und deckt die Wände ab (vorne bündig) |
| 13 | Multiplex/MDF 19 mm | **1040 × 954** | 1 | Bodenplatte, liegt auf den Bodenträgern |
| 15 | Multiplex Birke 12 mm | **1000 × 670** | 2 | Seitenwand links / rechts, außen verschraubt, 18 Bohrungen Ø 6,4 |
| 16 | Multiplex Birke 12 mm | **1224 × 670** | 1 | Rückwand, außen verschraubt (deckt die Kanten der Seitenwände), 20 Bohrungen Ø 6,4, 2 × Ø 38 für Zu-/Abluft |
| 25 | Steinwolle-Platte alukaschiert, ≥ 100 kg/m³, 80 mm | **840 × 280** | 2 | Dämmung Trockenkammer seitlich, zwischen den Beinen. Alu-Seite nach innen, Stöße mit Alu-Klebeband |
| 26 | Steinwolle-Platte alukaschiert, 40 mm | **1040 × 280** | 1 | Dämmung Trockenkammer hinten, Ø 38 für Zu-/Abluft |
| 27 | Multiplex 12 mm | **1040 × 920**, 4 Ecken 40 × 40 ausgeklinkt | 1 | Zwischenboden, von unten an die oberen Schubladenträger geschraubt |
| 28 | Steinwolle-Platte alukaschiert, 28–30 mm | **1040 × 920**, Ecken ausgeklinkt | 1 | unter den Zwischenboden (verschraubt mit Tellerdübeln/Blechstreifen) |
| 31 | Steinwolle-Platte alukaschiert, 40 mm | **460 × 840** | 2 | unter der Tischplatte zwischen Oberzarge-Mitte und Seiten (größter Wärmeverlust ohne sie) |
| 29 | Alu-Blech 2–3 mm, gekantet | **28 × 204** | 1 | Halteblech für den Festpunkt der Energiekette, unter die Tischplatte geschraubt |
| 30 | Alu-Platte 6 mm | **50 × 40** | 1 | Durchführungsplatte auf der Tischplatte, 10 Bohrungen Ø 4,5 (2 × 5, Raster 5,5 / 12) |
| 17 | Multiplex 19 mm | **1034 × 234** | 1 | Blende oben (überdeckt die Trägerenden), 2 Bohrungen Ø 5,5 für den Griff |
| 18 | Multiplex 12 mm | **800 × 230** | 2 | Schublade oben Seiten |
| 19 | Multiplex 12 mm | **910 × 230** | 2 | Schublade oben Front/Rückwand (zwischen den Seiten) |
| 20 | Multiplex 12 mm | **910 × 776** | 1 | Schublade oben Boden (eingesetzt) |
| 21 | Multiplex 19 mm | **1034 × 245** | 1 | Blende unten, 2 Bohrungen Ø 5,5 für den Griff |
| 22 | Multiplex 12 mm | **800 × 235** | 2 | Schublade unten Seiten |
| 23 | Multiplex 12 mm | **910 × 235** | 2 | Schublade unten Front/Rückwand |
| 24 | Multiplex 12 mm | **910 × 776** | 1 | Schublade unten Boden (eingesetzt) |

**Zusätzliche Bearbeitung an Holzteilen:**
- Schublade oben, Rückwand: 8 Lüftungsschlitze 140 × 15 (zwei Reihen, 40 und 200 mm über Unterkante Zwischenboden)
- Schublade oben, rechte Seite: 10 Bohrungen Ø 10 für die Kupplungen PC4-M10, je mittig auf einer Rolle (Raster 72, erste 75 mm hinter der Korpus-Vorderkante).
  Höhe über dem Zwischenboden: vordere 5 Rollen 45 mm, hintere 5 Rollen 56 mm (die zwei Lagen der Energiekette)
- Tischplatte: Langloch 28 × 24 für die 10 Schläuche, Mitte 109 mm von der rechten Kante und 630 mm von der Hinterkante der Tischplatte
  (über dem Festpunkt der Energiekette)

## Verbindungsteile (alle im Modell)

| Teil | Stk | Wo |
|---|---:|---|
| Winkel für 80er Profil (40 × 40 Schenkel, 80 breit, 2 Bohrungen je Schenkel) | 10 | Oberzarge ↔ Bein (8), Mittelträger ↔ Oberzarge (2) |
| Winkel 8 40×40 (1 Bohrung je Schenkel) | 22 | Unterrahmen ↔ Bein (8, von unten), Bodenträger (6), Schubladenträger oben (4), Schubladenträger unten ↔ Bein (4, von oben) |
| Linsenkopfschraube **ISO 7380 M8×16** | 84 | in den Winkeln |
| **Nutenstein 8 St M8** | 84 | in den Winkeln, je einer pro Schraube |
| Zylinderschraube **ISO 4762 M8×100** | 2 | Trennriegel, durch das Bein von außen |
| Zylinderschraube **M5×45** (Möbelgriffschraube) | 4 | Schubladengriffe, von innen durch Korpus und Blende |
| Linsenkopfschraube **ISO 7380 M6×20** | 56 | Seiten- und Rückwand, durch die Platte in den Nutenstein |
| **Nutenstein 8 St M6** | 56 | in der Außennut von Beinen, Oberzarge und Unterrahmen |

## Griffe (im Modell)

Beide Schubladen haben denselben Griff: ein Bügel Ø 14 mit gerundeten Enden auf zwei Stegen Ø 14. Der Griff steht
44 mm vor der Front. Fertigung: Alu-Rundstab, schwarz eloxiert, oder aus PETG/ASA auf dem eigenen Drucker.

| Griff | Stk | Länge | Lochabstand | Befestigung |
|---|---:|---:|---:|---|
| Schubladengriff, waagerecht mittig auf der Blende | 2 | 300 | 256 | M5 von innen, Gewinde M5 im Steg, 16 tief |

Der Lochabstand 256 entspricht dem Möbelgriff-Standard. Als Griff passt also auch ein Kaufteil.
(Die Türgriffe der Tür-Variante, 140 lang mit Lochabstand 100 und M6 in die Profilnut, sind mit der Tür unterdrückt.)

Bei item-Winkelsätzen sind Schrauben und Nutensteine meist schon dabei. Prüfe den Lieferumfang,
bevor du extra bestellst.

## Zubehör (nicht modelliert)

| Teil | Stk | Zweck |
|---|---:|---|
| Stellfuß mit Gummiteller + Grundplatte 80×80 (Gewinde z. B. M16) | 4 | Nivellieren und Entkoppeln, im Modell als Zylinder angedeutet |
| **Schwerlast**-Vollauszug seitlich, Länge 800, Einbaubreite 12,7, **≥ 80 kg** (40 Rollen ≈ 50 kg + Korpus), oben mit Hochtemperaturfett | 2 Paar | je Schublade an den Schubladenträgern, mit Nutensteinen M5/M6 |
| Befestigungswinkel + Nutenstein 8 M6 + Holzschrauben | ca. 12 | Tischplatte auf der Oberzarge |
| optional Möbelschloss / Zentralverschluss | 1–2 | Schubladen abschließbar |

## Trockenkammer oben (im Modell vereinfacht)

**Aufbau:** Die Kammer reicht vom Zwischenboden bis unter die Tischplatte. Wände, Zwischenboden und Deckel sind mit
**Steinwolle (alukaschiert)** gedämmt. Die Front schließt die Blende mit umlaufender **Silikon**-Dichtung. Der Heizlüfter steht
fest hinter der Schublade auf dem Zwischenboden und bläst durch die Schlitze in der Schubladen-Rückwand. So hängt kein
Netzkabel an der beweglichen Schublade. Ausgelegt für **85 °C Kammertemperatur**, damit auch ABS und ASA trocknen.

| Teil | Stk | Hinweis |
|---|---:|---|
| PTC-Heizlüfter 230 V, **500–600 W**, mit Lüfter, Lüfter für ≥ 100 °C Umgebung (z. B. Bauraumheizung für 3D-Drucker) | 1 | selbstbegrenzender PTC. Im Modell als Block |
| Thermosicherung **102 °C**, in Reihe zur Heizung | 1 | Schutz unabhängig von der Steuerung, Pflicht |
| ESP32 + SHT31 (Temperatur/Feuchte, bis 125 °C) + Halbleiterrelais (SSR) + Netzteil 5/12 V | 1 Satz | Steuerkasten außen an der Rückwand, Sensor in der Kammer. Sollwert-Grenze in der Software 85 °C |
| Zuluftlüfter 40 mm, 12 V, **außen** an der Rückwand | 1 | drückt kalte Frischluft hinein, sitzt nicht in der Heißluft |
| Abluft-Rückschlagklappe Ø 40 | 1 | oben hinten links, öffnet durch den Überdruck |
| Silikon-Hohlkammerdichtung / Silikon-Lippendichtung für Nut 8 | ca. 5,5 m | umlaufend um beide Blenden (EPDM geht auch, bis ca. 120 °C). Unten bei der unteren Schublade eine Leiste 22 hoch |
| Hygrometer (oder Anzeige über ESP32) | 2 | je Kammer |

**Temperaturen (Richtwerte, Herstellerangaben haben Vorrang):**

| Filament | Kammer | Dauer |
|---|---:|---:|
| PLA | 45–50 °C | 4–6 h |
| TPU | 50–55 °C | 4–6 h |
| PETG | 65 °C | 4–6 h |
| **ABS** | **80 °C** | 4–8 h |
| **ASA** | **80 °C** | 4–8 h |

**Betrieb:**
- Nach dem Aufheizen (bei 40 vollen Rollen ca. 2–3 h) läuft der Zuluftlüfter in Intervallen, bis die Feuchte innen nicht mehr sinkt.
- Lagern: Heizung aus, Klappen zu, optional Silica-Kartusche in die Schublade. Ziel unter 20 % Luftfeuchte.
- **Alle Rollen in der oberen Kammer werden gleich warm.** Vor einem ABS/ASA-Lauf mit 80 °C müssen PLA, PETG und TPU
  heraus, die verformen sich sonst (PLA ab ca. 55 °C, PETG ab ca. 75 °C). Diese Rollen in die untere Kammer legen.
  Sie ist durch den gedämmten Zwischenboden getrennt. Auch Leerspulen aus PLA vorher aussortieren.
- **Höchstens 85 °C** einstellen. Was in der Kammer dafür passen muss:
  - Dämmung Steinwolle statt XPS (XPS hält nur ca. 75 °C)
  - Dichtungen aus Silikon oder EPDM
  - Vollauszüge mit Hochtemperatur-Wälzlagerfett (bis ≥ 120 °C) oder vor dem Einbau damit nachfetten. Normales Fett wird bei 80 °C flüssig.
  - Rollenbahn und Laufrollen **nicht aus PETG oder PLA drucken**: Alu oder POM, gedruckt höchstens aus PC oder PA
  - Schubladen-Korpus geschraubt und mit PU- oder Epoxidleim verleimt, nicht mit Weißleim (D3-PVAc wird ab ca. 70 °C weich)
  - PTFE-Schläuche, PC4-Kupplungen und die igus-Kette (PA) halten das aus
- Wärmebedarf (Handrechnung, nicht simuliert): Mit Deckeldämmung etwa 5–6 W/K, bei 85 °C (65 K über Raum) also ca. 350–400 W
  Verlust, dazu kommt das Aufheizen der Rollen. Darum 500–600 W. Ohne Dämmung unter der Tischplatte wären es über 500 W Verlust.
- Die Tischoberfläche über der Kammer wird mit Deckeldämmung nur handwarm.
- Elektrik 230 V nur mit Schutzleiter und FI-Schutzschalter. Wenn du unsicher bist, von einer Elektrofachkraft anschließen lassen.

## Filamentförderung (im Modell)

Das Filament läuft von **10 Rollen** in der oberen Schublade direkt zum Drucker. Die Schläuche verlassen die Schublade
**rechts** und gehen neben der Schublade senkrecht nach oben, nicht hinten herum:

1. Die **rechte Rollenreihe** (10 Rollen hintereinander) steht auf einer **Rollenbahn**: Grundplatte mit Lagerböcken,
   je Rolle 2 Laufrollen Ø 22 mit 608-Lagern auf zwei durchgehenden Achsen Ø 8. Jede Laufrolle dreht für sich.
   Zieht ein Drucker an einer Rolle, drehen die Nachbarrollen nicht mit. Die übrigen 30 Plätze (3 Reihen) sind Lager.
2. Neben jeder Rolle sitzt eine **Steckkupplung PC4-M10 in der rechten Schubladenwand**, auf Höhe der Kette.
   Jeder Schlauch geht kurz quer nach außen in seine Spur und dann **gerade nach hinten**. Die 10 Schläuche liegen dort
   schon so wie in der Kette: 2 Lagen à 5 (vordere 5 Rollen unten, hintere 5 oben, Spurabstand 5,5 mm).
   Ein **Schlauchkanal** (Winkel mit Deckel) an der Schubladenseite führt sie, sie kreuzen sich nirgends.
3. Am hinteren Ende der Schublade laufen die Schläuche **ohne Umlenkung direkt in das bewegliche Ende der Energiekette**
   (Mitnehmer). Die Kette liegt in derselben Spur auf dem Schubladenträger, läuft nach hinten, biegt hinter der Schublade
   nach oben um und läuft oben nach vorne zum **Festpunkt** (Mitte des Verfahrwegs, an einem Halteblech unter der Tischplatte).
   Beim Ausziehen rollt die Kette ab, die Schlauchlänge bleibt gleich. Die Schublade lässt sich also öffnen, ohne Filament zu entladen.
4. Am Festpunkt gehen die **10 PTFE-Schläuche senkrecht nach oben** durch das Langloch in der Tischplatte und eine
   Durchführungsplatte. Von dort laufen sie zum Drucker, AMS oder MMU oder in einen Filamentpuffer.

| Teil | Stk | Hinweis |
|---|---:|---|
| Energiekette, z. B. igus E2.15, Innenbreite ≥ 25, Innenhöhe ≥ 11, Biegeradius ≈ 38, Länge ca. 560 mm | 1 | inkl. Anschlussteile. Festpunkt oben am Halteblech, Mitnehmer an der Schublade |
| PTFE-Schlauch 4 × 2 (für 1,75 mm Filament) | 10 × ca. 1,5 m + Weg zum Drucker | |
| Steckkupplung PC4-M10 | 10 | in der rechten Schubladenwand (Holz: Gewindeeinsatz M10 oder Mutter von außen) |
| Kugellager 608 (8 × 22 × 7) | 40 | 2 je Laufrolle, 20 Laufrollen |
| Laufrolle Ø 22 × 60, Alu oder POM (kein PETG/PLA, siehe 85 °C) | 20 | |
| Rollenbahn Alu (oder Druck aus PC/PA), Grundplatte 160 × 722 × 4 mit 22 Lagerböcken | 1 | Achsen 2 × Ø 8 × 720 (Silberstahl) |
| Mitnehmer (Alu-Winkel oder Druckteil) | 1 | rechts an der Schublade hinten, hält das bewegliche Kettenende |
| Schlauchkanal, Alu-Winkel 3 mm mit Deckel 50 breit, ca. 720 lang, 10 Bohrungen Ø 5 | 1 | rechts außen an der Schublade, über der Schiene |
| Silica-Kartusche ca. 200 × 40 × 150, mit Farbindikator | 2 | untere Schublade hinten, optional eine oben |

## Modellhinweise

- Profilquerschnitt angenähert: Nut 8,2 breit und 12 tief, Hinterschnitt 16 breit (2,5–7,5 mm tief),
  Kernbohrungen Ø 6,8. Die Hohlkammern der L-Profile sind nicht modelliert. Das Modellgewicht ist
  daher höher als real.
- Schrauben sind vereinfacht dargestellt (ohne Gewinde, Innensechskant ohne Kontur).
- Referenz-Filamentrollen liegen im Zeitleisten-Ordner „Referenz Filamentrollen“ bzw. „Referenz Filamentrollen unten“. Unterdrücke sie vor dem Export, wenn du sie nicht brauchst.
- Kollisionsprüfung: 506 Körper, 0 Überschneidungen. Geprüft geschlossen, oben halb und ganz offen; ohne Förderung auch bei 1400 × 1000 × 900. Jeder Nutenstein sitzt in der Nut seines Profils.
- **Schubladen ausziehen:** Parameter `ao` (oben) und `au` (unten) auf einen Wert zwischen 0 und 800 setzen. Die Energiekette rollt dabei
  passend ab (Bogen wandert um den halben Weg). Geprüft wurden zu, halb offen (oben 400) und ganz offen (beide 800), jeweils ohne Kollisionen.
  Die Schienen fahren im Modell als Ganzes mit (vereinfacht). Real bleibt die äußere Schiene am Träger.
- Die Energiekette ist vereinfacht als Block mit Bogen dargestellt. Die Schläuche in der Kette sind nicht einzeln gezeichnet.
- Die untere Dichtleiste ist je Schublade 0,5 mm niedriger als der Spalt, damit die Schienen beim Ausziehen nicht darüber schleifen.
- Heizlüfter, Lüfter, Sensor und Steuerkasten sind Platzhalter-Blöcke.
- Prüfe Artikelbezeichnungen und Gewinde vor der Bestellung im aktuellen item-Katalog.
