# Notizen Kiana – Datenbasis & Datenqualität (Abschnitt 2)

Quelle: Doblhammer & Vaupel (2001), *Lifespan depends on month of birth* (PNAS)

---

## 1. Dänemark (Längsschnittstudie / Registerdaten)
- **Grundgesamtheit:** 1.371.003 Personen, die am 1. April 1968 mindestens 50 Jahre alt waren (Dänisches Zentrales Personenregister).
- **Datenbereinigung:** 1.994 Personen (ca. 0,14 %) wurden ausgeschlossen, da Daten im Register unvollständig/verloren waren (z. B. Übertragungsfehler bei Registereinführung).
- **Beobachtungszeitraum:** 1. April 1968 bis Woche 32 im Jahr 1998 (über 30 Jahre Follow-up).
- **Zensierung / Status am Ende:**
  - 86 % (1.176.383 Personen) bis 1998 verstorben.
  - 14 % (192.626 Personen) lebten noch (rechtszensierte Daten).
- **Methodische Korrektur (Left Truncation):**
  - Problem: Das Register startete erst 1968. Personen, die vor 1968 starben, fehlen komplett (Links-Trunkierung / Selektionseffekt).
  - Lösung: Korrektur über *Occurrence-Exposure-Matrizen* (Verhältnis aus tatsächlichen Todesfällen und der real unter Risiko verbrachten Personenzeit ab Stichtag 1968).

---

## 2. Österreich & Australien (Querschnitt / Sterberegister)
- Lebenserwartung wurde anhand des Alters zum Todeszeitpunkt bei Personen ab 50 Jahren geschätzt.

### Österreich
- **Datensatz:** 681.677 Personen.
- **Sterbezeitraum:** Zwischen 1988 und 1996 verstorben.

### Australien (Südhalbkugel-Vergleich)
- **Datensatz:** 219.820 in Australien geborene Personen.
- **Sterbezeitraum:** Zwischen 1993 und 1997 verstorben.
- **Zusatzgruppe (43.074 Migranten aus Großbritannien):**
  - Gleicher Sterbezeitraum (1993–1997) in Australien, Alter 50+.
  - Dient als Kontrollgruppe: Haben in England geborene Migranten das Muster der Nord- oder der Südhalbkugel?

## 3. Notizen für ein Handout (oder Spickzettel)
- Studienstart 1. April 1968 (Left truncated, alle Tode davor fehlen)
- Taggenaue zählung der Personenjahre 
- [,) Klassen mit Tode/Personenjahre (sum) (als bruch)
- 86 % (1.176.383 Personen) bis 1998 verstorben.
- 14 % (192.626 Personen) lebten noch (rechtszensierte Daten).
- 1.994 Personen (ca. 0,14%) wegen Übertragungsfehlern/fehlenden Daten ausgeschlossen.

---

## 4. Spickzettel & Notizen zu den Hypothesen-Plots (Abschnitt 3: Figure 2A, 3, 4)
*Strukturierte Erläuterungen und Kernaussagen für den mündlichen Vortrag und Nachfragen:*

### Folie 5: Figure 2A – Zerlegung in 3 Effekte (1. Sterblichkeitsphasen)
- **Hintergrund:** Prüft, ob der Unterschied in der Lebenserwartung nur ein statistisches Artefakt aus dem Zusammenspiel von Wintersterblichkeit und Alterung ist.
- **Sterbemonat (Periodeneffekt, pink):**
  - Saisonaler Winter-Peak: Deutliche Übersterblichkeit im Winter (Höchstwert Januar/Februar, Tiefstwert im August; Schwankung ca. 14–18 %).
- **Alter im Jahr (Alterseffekt / Age in months, grün):**
  - Kontinuierliche Alterung: Die Sterberate steigt um ca. +10 % pro Lebensjahr.
- **Geburtsmonat (Kohorteneffekt, blau):**
  - Frühjahr hoch, Herbst tief: Unabhängig von Saison und Alter haben Frühjahrsgeborene eine ca. 5 % höhere Grundsterblichkeit als Herbstgeborene.
- **Kernaussage / Fazit:**
  - Die drei Faktoren wirken unabhängig voneinander (multivariates Regressionsmodell).
  - Das Muster ist bei Frauen (durchgezogen) und Männern (gestrichelt) identisch.
  - $\rightarrow$ Hypothese 1 ist widerlegt: Es handelt sich um keinen Recheneffekt der Wintersterblichkeit.

### Folie 6: Figure 3 – Soziale Unterschiede (2. Soziale Schichten in Österreich)
- **Hintergrund:** Prüft, ob wohlhabendere/gebildetere Mütter ihre Kinder bevorzugt im Herbst gebären und der Vorteil daher rein sozial/ökonomisch bedingt ist.
- **Linke Achse – Saisonalität der Geburten nach Bildungsgrad:**
  - **Hohe Bildung (pink, Matura / Hochschule):** Deutlicher Geburtenpeak im Frühjahr (+3,3 % im März–Mai), Tiefstwert im Oktober (−4,9 %).
  - **Mittlere Bildung (grün, Lehre / Berufsbildung):** Ebenfalls Peak im Frühjahr (+1,3 %), Tief im Herbst.
  - **Basisausbildung (orange, Pflichtschule):** Tief im Frühjahr (−1,3 %), Geburtenpeak im Herbst (+1,9 % im Oktober).
- **Rechte Achse – Tatsächliche Lebensspanne (blaue Kurve):**
  - Zeigt die reale Abweichung der Lebenserwartung ab 50 nach Geburtsmonat (Tief im Mai bei −0,35 Jahren, Peak im Oktober bei +0,37 Jahren).
- **Das Paradoxon & die Widerlegung:**
  - Mütter mit höherer Bildung bekommen ihre Kinder überproportional im **Frühjahr** – aber genau diese Frühlingsgeborenen sterben im Alter früher!
  - Korrelation zwischen hoher Bildung und Lebenserwartung: **$r = -0{,}93$ ($P < 0{,}001$)**!
  - $\rightarrow$ Hypothese 2 ist widerlegt: Der biologische Geburtsmonatseffekt setzt sich sogar *gegen* den sozialen Privileg-Vorteil der Frühlingsgeborenen durch.

### Folie 7: Figure 4 – Säuglings- vs. Alterssterblichkeit (3. Selektion vs. Schwächung)
- **Hintergrund:** Unterscheidet zwischen zwei gegensätzlichen biologischen Mechanismen:
  - *Hypothese 3 (Selektion im Säuglingsalter / "Survival of the Fittest"):* Wenn widrige Bedingungen im ersten Lebensjahr schwache Babys wegtöten, müssten die Überlebenden robuster sein $\rightarrow$ erfordert eine **negative Korrelation**.
  - *Hypothese 4 (Vorgeburtliche Schwächung / Barker-Hypothese):* Dieselben Umweltfaktoren (Mangelernährung der Mutter im Winter/Frühjahr, intrauterine Infektionen) schädigen Säuglinge und prägen die Überlebenden lebenslang geschwächt $\rightarrow$ erfordert eine **positive Korrelation**.
- **Die Kurven (Dänemark):**
  - **Grüne Kurve (linke Achse):** Standardisierte Säuglingssterblichkeit im 1. Lebensjahr (Kohorten 1911–1915). Massiver Peak bei Juni-Geborenen (+32 % ggü. Januar).
  - **Blaue Kurve (rechte Achse):** Standardisierte Sterberate im Alter 50+. Peak ebenfalls im Mai/Juni (+3,5 % ggü. Januar).
- **Das Ergebnis:**
  - Beide Kurven verlaufen nahezu deckungsgleich im Gleichschritt.
  - Hochgradig signifikante positive Korrelation: **$r = +0{,}87$ ($P < 0{,}0001$)**!
  - $\rightarrow$ Hypothese 3 (Selektion) ist klar widerlegt: Hohe Säuglingssterblichkeit hinterlässt keine „robusteren“ Überlebenden.
  - $\rightarrow$ Hypothese 4 (vorgeburtliche / frühkindliche Schwächung) wird empirisch bestätigt.

---

## 5. Zusatzwissen für Publikumsfragen (Figure 2B & Figure 2C)

### Figure 2B – Gompertz-Trajektorien im Alter 70 bis 85 Jahre (Parallelität)
- **Befund:** Zeigt monatliche Sterberaten für Juni- (pink) und Dezember-Frauen (blau).
- **Kernaussage:** Die monatlichen Raten schwanken zwar saisonal, verlaufen aber entlang zweier **streng paralleler exponentieller Kurven** (Gompertz-Modell).
- **Bedeutung:** Es gibt bis ins höchste Alter (85) **keinerlei Konvergenz oder Annäherung**. Das beweist, dass der Unterschied lebenslang stabil bleibt und nicht auf selektivem Vorversterben beruht.

### Figure 2C – Sterblichkeitsverlauf im Lebensjahr ab Geburtstag (12-Monats-Ausgleich)
- **Befund:** Modelliert den Sterblichkeitsverlauf in den 0 bis 11 Monaten nach dem Geburtstag für März, Juni, September und Dezember.
- **Kernaussage:** Zwar schlägt der saisonale Winter-Peak bei März-Geborenen erst 9–10 Monate nach dem Geburtstag zu und bei Dezember-Geborenen sofort – aber **über die vollen 12 Monate eines Lebensjahres gleichen sich die saisonalen Effekte fast vollständig aus**.
- **Bedeutung:** Der Geburtstagseffekt ist kein Rechenfehler durch ungleiche Verteilung der Todesfälle über das Lebensjahr.
