[README.md](https://github.com/user-attachments/files/35735945/README.md)
# Fit in… Thailändisch · ภาษาไทย

Interaktive Zusatzübungen zum Selbstlernlehrgang **„Fit in… Thailändisch“** (40 Lektionen, A1 bis C2) von Ulrich Schmalz.

**Live:** https://ulrichschmalz-cloud.github.io/fit-in-thailaendisch/

## Inhalt

| Bereich | Adresse | Inhalt |
|---|---|---|
| Startseite | `/` | alle 40 Lektionen nach Niveau (A1–C2), Fortschritt (Sterne, Punkte) |
| Lektion | `/#L01` … `/#L40` | Hörtext, Karteikarten (mit Forvo-Link), Bedeutungsquiz, Hörquiz, Satzbau, Kulturquiz, Tontrainer (L2–L4) |
| Klausur-Hörteile | `/#Z`, `/#U`, `/#A` | Zwischen-, Übungs- und Abschlussklausur, jeder Text zweimal abspielbar |

Die QR-Codes im Kurs-PDF verweisen genau auf diese Adressen.

## Sprachausgabe

Die App nutzt die thailändische Stimme des Geräts (Web Speech API, `th-TH`). Das Sprechtempo steigt mit dem Niveau: A1 70 %, A2 80 %, B1 90 %, B2 95 %, C1 100 %, C2 105 %; Lernende können es zusätzlich regeln. Ist keine Thai-Stimme installiert, blendet die App eine Anleitung ein. Echte menschliche Stimmen liefern die Original-Videos der Kulturseiten und die Forvo-Links auf den Karteikarten.

## Veröffentlichen (GitHub Pages)

1. Neues öffentliches Repository `fit-in-thailaendisch` im Konto `ulrichschmalz-cloud` anlegen.
2. `index.html`, `README.md` und den Ordner `fonts/` hochladen (die PDFs sind optional).
3. *Settings → Pages → Branch: `main` / Ordner `/ (root)`* → Save.
4. Nach 1–2 Minuten ist die App unter der oben genannten Adresse erreichbar.

## Technik

- eine einzige Datei `index.html`, keine Abhängigkeiten, läuft offline nach dem ersten Laden
- Schrift: Sarabun und Noto Serif Thai (SIL Open Font License), im Ordner `fonts/`
- Fortschritt wird nur lokal im Browser gespeichert (`localStorage`)

## Lizenz und Urheber

Inhalte: Ulrich Schmalz. Schriftarten: SIL Open Font License 1.1.
