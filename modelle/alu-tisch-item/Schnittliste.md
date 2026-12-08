# Alu-Profiltisch 1200 × 1000 mm – zwei Filament-Schubladen, optionale Seitenwände

Modell: `alu-tisch-item.sc` (SolidCraft, parametrisch, 326 Körper inkl. 80 Referenz-Filamentrollen) · Export: `exporte/step/alu-tisch-item.step`
Profilsystem: **item Profil 8** (Nut 8), Reihe **L**. Alle Maße in mm.

## Eckdaten

| | |
|---|---|
| Breite × Tiefe | 1200 × 1000 |
| Höhe Tischoberkante | 800 (40 Stellfuß + 730 Bein + 30 Platte) |
| Schublade oben | Öffnung 1040 × 240, Blende 1034 × 234, Korpus 934 × 800 × 230, innen 910 × 776 × **218** hoch, Vollauszug 800 |
| Schublade unten | Öffnung 1040 × 251, Blende 1034 × 245, Korpus 934 × 800 × 235, innen 910 × 776 × **223** hoch, Vollauszug 800 |
| Filamentrollen | **hochkant**, Ø 200 × 70 (Standard 1 kg): **40 Stück pro Schublade, 80 insgesamt** (je 4 nebeneinander × 10 hintereinander), Rollen bis ca. Ø 215 passen |
| Seitenwände / Rückwand | optional: 6-mm-Füllungen, in die Profilnut eingeschoben |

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
| `pw` | 6 | Stärke Seiten-/Rückwandfüllung |
| `spz` | 3 | Spalt um die Schubladenblenden |
| `zd`, `hd` | 162 / 245 | Unterkante und Höhe der unteren Blende (abgeleitet) |

Wenn du `B`, `T` oder `H` änderst, passen sich alle Teile mit an: Profile, Nuten, Winkel,
Schrauben und Nutensteine. Getestet mit 1400 × 900 × 900: Alles baut ohne Fehler neu auf, ohne Kollisionen.
Mit `H` = 900 wird die untere Schublade 100 mm höher (die obere bleibt bei `hs`).
Die Längen unten gelten für die Standardmaße.

**Seitenwände ein- und ausblenden:** In der Zeitleiste gibt es die Ordner „Seitenwand links (optional)“,
„Seitenwand rechts (optional)“ und „Rueckwand (optional)“. Unterdrückst du einen Ordner, ist die Seite offen.
Die Füllungen stecken in der Profilnut. Sie lassen sich beim Zusammenbau einschieben oder später einsetzen,
dafür eine Zarge lösen.

**Tür-Variante:** Die frühere Plexiglas-Doppeltür ist noch im Modell, aber unterdrückt (Türrahmen, Plexiglas,
Nuten, Stirnschrauben, Türgriffe). Schublade unten und Türen schließen sich gegenseitig aus. Es ist immer nur eine von beiden aktiv.

## Konstruktion – Stabilität und Vibration

- **Beine 80×80**, **Oberzarge 80×40 hochkant** mit Mittelträger: ein sehr steifer oberer Rahmen.
- **Unterrahmen 40×40** und **Trennriegel** zwischen den Schubladen: zwei weitere Rahmenebenen in der Front.
- **32 Winkel** an den Stößen, dazu eine durchgeschraubte Stirnverbindung am Trennriegel. Oben sind es breite Winkel mit 2 Schrauben je Schenkel, damit die Ecken
  nicht nachgeben. Durch die Winkel wackelt der Tisch deutlich weniger als nur mit Stirnverbindern.
- **Tischplatte 30 mm Multiplex**, verschraubt: Sie steift das Gestell zusätzlich aus (Schubfeld) und dämpft durch ihr Gewicht.
- **Seiten- und Rückwand eingesetzt**: Sie verhindern als Schubfelder, dass das Gestell seitlich ausweicht.
  Mit allen drei Wänden ist der Tisch am steifsten.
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
| 12 | Multiplex Birke 30 mm | **1200 × 1000** | 1 | Tischplatte |
| 13 | Multiplex/MDF 19 mm | **1040 × 954** | 1 | Bodenplatte, liegt auf den Bodenträgern |
| 15 | 6 mm Füllung* | **858 × 568** | 2 | Seitenwand links / rechts (optional) |
| 16 | 6 mm Füllung* | **1058 × 568** | 1 | Rückwand (optional) |
| 17 | Multiplex 19 mm | **1034 × 234** | 1 | Blende oben (überdeckt die Trägerenden), 2 Bohrungen Ø 5,5 für den Griff |
| 18 | Multiplex 12 mm | **800 × 230** | 2 | Schublade oben Seiten |
| 19 | Multiplex 12 mm | **910 × 230** | 2 | Schublade oben Front/Rückwand (zwischen den Seiten) |
| 20 | Multiplex 12 mm | **910 × 776** | 1 | Schublade oben Boden (eingesetzt) |
| 21 | Multiplex 19 mm | **1034 × 245** | 1 | Blende unten, 2 Bohrungen Ø 5,5 für den Griff |
| 22 | Multiplex 12 mm | **800 × 235** | 2 | Schublade unten Seiten |
| 23 | Multiplex 12 mm | **910 × 235** | 2 | Schublade unten Front/Rückwand |
| 24 | Multiplex 12 mm | **910 × 776** | 1 | Schublade unten Boden (eingesetzt) |

\* Für die Füllung eignet sich Acrylglas (Durchsicht), Alu-Verbundplatte (sehr steif, guter Schall-/Staubschutz)
oder HPL. Rundum steckt sie 9 mm in der Nut.

## Verbindungsteile (alle im Modell)

| Teil | Stk | Wo |
|---|---:|---|
| Winkel für 80er Profil (40 × 40 Schenkel, 80 breit, 2 Bohrungen je Schenkel) | 10 | Oberzarge ↔ Bein (8), Mittelträger ↔ Oberzarge (2) |
| Winkel 8 40×40 (1 Bohrung je Schenkel) | 22 | Unterrahmen ↔ Bein (8, von unten), Bodenträger (6), Schubladenträger oben (4), Schubladenträger unten ↔ Bein (4, von oben) |
| Linsenkopfschraube **ISO 7380 M8×16** | 84 | in den Winkeln |
| **Nutenstein 8 St M8** | 84 | in den Winkeln, je einer pro Schraube |
| Zylinderschraube **ISO 4762 M8×100** | 2 | Trennriegel, durch das Bein von außen |
| Zylinderschraube **M5×45** (Möbelgriffschraube) | 4 | Schubladengriffe, von innen durch Korpus und Blende |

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
| **Schwerlast**-Vollauszug seitlich, Länge 800, Einbaubreite 12,7, **≥ 80 kg** (40 Rollen ≈ 50 kg + Korpus) | 2 Paar | je Schublade an den Schubladenträgern, mit Nutensteinen M5/M6 |
| Keder/Dichtprofil Nut 8 für 6-mm-Füllung | ca. 9 m (Wände) | Füllungen klapperfrei halten |
| Befestigungswinkel + Nutenstein 8 M6 + Holzschrauben | ca. 12 | Tischplatte auf der Oberzarge |
| optional Möbelschloss / Zentralverschluss | 1–2 | Schubladen abschließbar |

## Modellhinweise

- Profilquerschnitt angenähert: Nut 8,2 breit und 12 tief, Hinterschnitt 16 breit (2,5–7,5 mm tief),
  Kernbohrungen Ø 6,8. Die Hohlkammern der L-Profile sind nicht modelliert. Das Modellgewicht ist
  daher höher als real.
- Schrauben sind vereinfacht dargestellt (ohne Gewinde, Innensechskant ohne Kontur).
- Referenz-Filamentrollen liegen im Zeitleisten-Ordner „Referenz Filamentrollen“ bzw. „Referenz Filamentrollen unten“. Unterdrücke sie vor dem Export, wenn du sie nicht brauchst.
- Kollisionsprüfung: 326 Körper, 0 Überschneidungen. Jeder Nutenstein sitzt in der Nut seines Profils.
- Prüfe Artikelbezeichnungen und Gewinde vor der Bestellung im aktuellen item-Katalog.
