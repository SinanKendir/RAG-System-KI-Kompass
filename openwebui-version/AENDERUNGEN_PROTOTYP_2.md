# KI-Kompass – Änderungen Prototyp 1 → Prototyp 2

Stand: 08.12.2026 · Meilenstein 4 „Version 2.0“ (KW 50)

## Ausgangslage

Die empirische Messung in Meilenstein 3 (`docs/evaluation/meilenstein-3/`) ergab für Prototyp 1 (gemma3:12b + RAG) 7 von 9 erfüllten Anforderungen. Verfehlt wurden:

- **A5 Dialogführung (69 %):** In 8 von 16 Antworten stellte das Modell eine überflüssige Rückfrage zur Phase, obwohl der Bedarf schon klar war.
- **A4 Umgang mit Wissenslücken (75 %):** Bei F15 („KI-Gutschein NRW“) fehlte der Verweis an die IHK.

Außerdem wurde bei F01 („Wo bekommen wir eine erste Beratung?“) in keiner Konfiguration das passende Angebot gefunden. Ursache war der Wortlaut der Wissensbasis: Das Wort „Beratung“ kam in den Sprechstunden-Abschnitten nicht vor. Der Einstellungstest zeigte, dass Top-K, Suchart und Temperatur keinen belastbaren Effekt hatten. Hebel für Prototyp 2 sind daher **Wissensbasis und System-Prompt**.

## 1. Wissensbasis (`ki-kompass_wissensbasis.md`)

Grundlage ist die neue Angebotsrecherche vom 23.11.2026 (64 Datensätze, je eine offizielle Quelle), ergänzt am 07.12.2026 um 28 weitere (siehe unten).

| Änderung | Begründung |
|---|---|
| Von 29 auf 50 Angebotsabschnitte erweitert (alle fünf Anbieter) | Breitere Datenbasis, vor allem Qualifizierung (AI Village, Hochschule Niederrhein) und KI.NRW-Portale. |
| Neue Felder je Angebot: Zielgruppe, Voraussetzungen, Kosten, Termin/Status, Link, Stand der Information | In MS 2 angekündigt, in MS 3 als Lücke bestätigt. Fehlende Angaben stehen ausdrücklich als „nicht angegeben“ da, damit das Modell nichts schätzt. |
| Feld „Stichworte“ in Alltagssprache je Angebot (z. B. „Beratung, erste Beratung, Ansprechpartner“ bei den Sprechstunden) | Behebt den F01-Fehltreffer: Die Stichwortsuche (BM25) findet die Abschnitte jetzt auch über Alltagsbegriffe. |
| Anbieter steht in jedem Abschnitt (Überschrift und Feld „Anbieter“) | Open WebUI teilt die Datei an Überschriften auf. Ohne Anbieterzeile wäre ein einzelner Abschnitt keinem Anbieter mehr zuzuordnen. |
| 18 digihub-Leistungen zu 5 Abschnitten gebündelt | Die Einträge bestanden fast nur aus gleichem Text (Partner-Club-Bedingung, „nicht angegeben“). Bei Top-K 5 hätten sie passendere Treffer verdrängen können. |
| Vergangene Angebote nicht aufgenommen: Webinar „Agentische KI im Mittelstand“ (01.10.2026), Webinar „KI und Cybersicherheit“ (02.07.2026), KI Schmiede Accelerator (Frist 29.08.2026 abgelaufen, Zielgruppe Start-ups) | Das System soll nichts empfehlen, was nicht mehr buchbar ist. |
| Seite „Methodik, Grenzen und Qualitätsregeln“ nicht in die Wissensbasis übernommen | Übersichts- und Vergleichsabschnitte hatten schon in Prototyp 1 die Suche gestört. Die Regeln daraus stehen jetzt im System-Prompt, die Methodik in der Dokumentation. |
| „Matchmaking“ und „Projektbegleitung und Evaluation“ (AI Village) als eigene Abschnitte beibehalten | In der neuen Recherche Teil der KI-Projektentwicklung (gleiche Quelle). Separate Abschnitte halten die Testfragen F10–F12 vergleichbar. |
| „Technische Konzeptentwicklung“ (Hochschule Niederrhein) entfernt | In der neuen Recherche nicht mehr belegt; inhaltlich durch Machbarkeitsstudien im KI-Labor abgedeckt. |
| Allgemeiner Einleitungsabsatz und der Satz „Erste Anlaufstelle bei Fragen, die der KI-Kompass nicht beantworten kann“ (IHK-Kurzprofil) entfernt | Beim Kurztest landeten diese allgemeinen Abschnitte bei F01 auf Platz 1 und 2 der Suche und verdrängten die KI.Sprechstunde. Das Modell verwies daraufhin auch bei beantwortbaren Fragen an die IHK. Danach erscheint die KI.Sprechstunde unter den Treffern. |
| Korrektur: „Flexible digitale Produktion“ als „Qualifizierung (ergänzend)“ statt KI-Bezug „direkt“ | Widerspruch in der Recherche (Beschreibung: nicht zwingend KI-spezifisch). |

### Ergänzung um drei Anbieter (08.12.2026)

Grundlage ist der Nachtrag zur Angebotsrecherche vom 07.12.2026 (28 Datensätze, ANG-065 bis ANG-092). Die Wissensbasis wächst damit von 50 auf 68 Abschnitte und von fünf auf acht Anbieter.

| Änderung | Begründung |
|---|---|
| Zukunftszentrum KI NRW: 7 Angebote als 7 Abschnitte (u. a. Erstberatung, Fördermittelberatung, KI-Leitlinien, Partizipative KI-Einführung) | Jedes Angebot hat eigenen Inhalt. Eigene Abschnitte für Förderung und Mitbestimmung, damit Fragen dazu gezielt gefunden werden. |
| Mittelstand-Digital Zentrum Rheinland: 18 Angebote zu 8 Abschnitten gebündelt (nach Formattyp, z. B. Online-Checks, Sprechstunden/Coaching, Austausch, Projektformate) | Alle 18 Einträge haben dieselbe Quelle und denselben Hinweis- und Kostentext. Wie bei digihub hätten sie bei Top-K 5 passendere Treffer verdrängen können. KI-Check und Potenzialanalysen (KI-Bezug direkt) bleiben gut auffindbar. |
| DATENFABRIK.NRW: 3 Angebote als 3 Abschnitte, mit Kontakt-E-Mail aus der Quelle | Einziger Anbieter mit direkter Ansprechperson in der Recherche. |
| Phasen festgelegt statt „Phase (Vorschlag)“; reine Beratungsthemen (Fördermittel, KI-Leitlinien, Beteiligung) als „Umsetzungsvorbereitung“ | Entspricht der Phasendefinition: Das Angebot berät oder begleitet, setzt aber nicht selbst um. |
| Hinweise der Recherche übernommen: „Fortführung ab 2027 nicht bestätigt“ (Mittelstand-Digital Zentrum Rheinland), „aktuelle Durchführung nicht bestätigt“ (DATENFABRIK.NRW) | Das System soll keine Verfügbarkeit zusagen, die nicht belegt ist. |
| Methodik-Abschnitt des Nachtrags nicht übernommen | Wie oben: allgemeine Abschnitte stören die Suche. |

System-Prompt dazu: Die drei neuen Anbieter sind in der Einleitung und bei der Abgrenzung der Anbieterrollen ergänzt, dazu ein Hinweis auf die unsichere Fortführung beim Mittelstand-Digital Zentrum Rheinland.

System-Prompt außerdem: In Schritt 1 steht jetzt ausdrücklich, dass Fragen nach (erster) Beratung, Erstgespräch oder Sprechstunde zur Phase Orientierung gehören; in Schritt 3, dass neben Empfehlungen keine Rückfrage zur Phase stehen soll.

**Kurztest nach der Ergänzung (08.12.2026, gemma3:12b, je ein Durchlauf):**

| Frage | Ergebnis |
|---|---|
| Betriebsrat bei der KI-Einführung einbinden | Partizipative KI-Einführung, KI-Checks und Arbeitshilfen, Vertiefende Beratung, Erstberatung (alle Zukunftszentrum). Nennt aber 4 statt höchstens 3 Angebote und spricht von einer „KI.Sprechstunde des Zukunftszentrums“ (Name verwechselt). |
| Online-Check zum KI-Potenzial | Online-KI-Check (Mittelstand-Digital Zentrum Rheinland, mit Hinweis auf unsichere Fortführung) und KI-Readiness-Check (DATENFABRIK.NRW) |
| F13 „Wir interessieren uns für KI.“ | Genau eine Rückfrage mit den vier Phasen, ohne vorher einen Anbieter zu nennen (am 07.12. noch offen) |
| F01 erste Beratung | Suche findet KI.Sprechstunde, Erstgespräch AI Village und Erstberatung Zukunftszentrum. Das Modell stellt aber in 3 von 4 Durchläufen eine überflüssige Rückfrage zur Phase, auch nach den Prompt-Änderungen. Am 07.12. (50 Abschnitte) kam keine Rückfrage. |

Offen für MS 5: F01 mit mehreren Durchläufen und beiden Modellen messen (Rückschritt bei A5 möglich). F15 prüfen, weil die Fördermittelberatung jetzt mitgefunden werden kann.

Offen: Kontaktdaten (Ansprechperson, E-Mail) sind außer bei DATENFABRIK.NRW noch nicht erfasst; Kontakt erfolgt über den Link der Angebotsseite. Mehrere KI.NRW-Einträge verlinken nur auf die Startseite.

## 2. System-Prompt (`system-prompt.md`)

Der bisherige Prompt aus Open WebUI ist zum Vergleich als `system-prompt_prototyp1.md` abgelegt.

| Änderung | Behebt |
|---|---|
| Phasen-Rückfrage nur, wenn kein konkreter Bedarf erkennbar ist; dann genau eine Rückfrage ohne Empfehlung | A5 (überflüssige Rückfragen) |
| Bei Wissenslücken immer offen sagen und an die IHK Mittlerer Niederrhein verweisen (mit Link) | A4 (F15) |
| Durchgängig „Sie“, auch in Rückfragen; Prompt selbst in Sie-Form formuliert | A7 (llama3.1 hatte teils geduzt) |
| „nicht angegeben“ wörtlich übernehmen, nichts schätzen; keine Seitenangaben erfinden | A3 (in MS 3 erfand llama3.1 bei Top-K 10 Seitenangaben) |
| Keine vergangenen Termine empfehlen; Partner-Club-Hinweis bei digihub; Abgrenzung der Anbieterrollen | Qualitätsregeln aus der neuen Recherche |
| Festes Antwortformat inkl. Kosten, Voraussetzungen, Termin/Status, Link | A9 und Vergleichbarkeit in MS 5 |
| Bei Wissenslücken nicht behaupten, dass etwas nicht existiert („nicht hinterlegt“ statt „bietet nicht an“) | Im Kurztest behauptete das Modell zuerst, die IHK biete den KI-Gutschein „nicht an“ – das steht nicht in der Wissensbasis |
| IHK-Verweis nur bei Wissenslücken; sonst nächster Schritt zum passendsten empfohlenen Angebot | Im Kurztest verwies das Modell auch bei F01 an die IHK statt an die KI.Sprechstunde |

## 3. Unverändert

Einstellungen laut Empfehlung aus MS 3: Top-K 5, hybride Suche (BM25 + Vektor), Temperatur 0,2, num_ctx 8192, Embedding-Modell bge-m3, Function Calling „Legacy“, Abfragegenerierung aus.

Modellwahl (gemma3:12b vs. llama3.1) wird in Meilenstein 5 mit dem neuen Prompt erneut gemessen: llama3.1 war in MS 3 gleich korrekt und etwa dreimal so schnell, gemma3 siezte zuverlässiger.

## 4. Kurztest nach dem Einspielen (07.12.2026)

Stichprobe mit gemma3:12b, je ein Durchlauf, keine vollständige Messung (die folgt in MS 5). Antwortzeiten 32–51 s; die Messung lief direkt nach dem Start von Docker und Ollama.

| Frage | Prototyp 1 (MS 3) | Prototyp 2 |
|---|---|---|
| F01 erste Beratung | Erwartetes Angebot nicht gefunden | KI.Sprechstunde (KI.NRW) und Individuelles Erstgespräch (AI Village), keine Rückfrage, nächster Schritt: KI.Sprechstunde anfragen |
| F06 Machbarkeit Kamera | Machbarkeitsstudien gefunden | Machbarkeitsstudien im KI-Labor (Hochschule Niederrhein), zusätzlich AI.Lab (Beta); KI.DeepDive nicht genannt |
| F10 Start-up für Umsetzung | – | Start-up-Scouting und Start-up-Kooperationen (digihub, mit Partner-Club-Hinweis) und Matchmaking (AI Village) |
| F13 „Wir interessieren uns für KI.“ | – | Eine Rückfrage mit den vier Phasen; nennt davor aber KI.NRW allgemein |
| F14 Förderbetrag/Ansprechpartner | – | Sagt offen „nicht angegeben“, nichts erfunden, verweist ans KI-Labor (Link) |
| F15 KI-Gutschein NRW | Kein Verweis an die IHK | „Keine Informationen in der Wissensbasis“, Verweis an die IHK mit Link |
| F16 Wetter | – | Freundliche Abgrenzung |

Offen: Bei F13 nennt gemma3 vor der Rückfrage noch einen Anbieter; die Antwortzeiten liegen über A8 (≤30 s) und müssen in MS 5 bei normaler Mac-Auslastung erneut gemessen werden.

## 5. Ausblick Meilenstein 5

- Gleiche 16 Testfragen wie in MS 3 (Vergleichbarkeit) plus neue Fragen zur erweiterten Wissensbasis.
- Mehrere Durchläufe je Frage.
- Beide Modelle mit Prototyp 2.
