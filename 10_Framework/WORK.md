# WORK Framework – Vollständige Dokumentation

**WORK** ist ein Framework für die Beauftragung von KI-Systemen wie einen Dienstleister oder ein neues Teammitglied: klar abgegrenzter Job, nachvollziehbarer Grund, verbindliche Regeln und messbare Ergebnisse. Es eignet sich besonders dann, wenn das Ergebnis Dritten vorgelegt wird und klaren Abnahmekriterien genügen muss.

---

## Die vier Elemente

### W – Who/What (Rolle & Job)
*Wer soll die KI sein und was ist ihre Kernfunktion?*

Who/What legt fest, welche Rolle die KI einnimmt und welchen Job sie in diesem Auftrag erfüllt. Im Unterschied zur CRAFT-Rolle oder dem AIM-Actor liegt der Fokus hier auf der **Funktion im Auftrag**, nicht auf Szenario oder Fachtiefe:
- Rollentitel / Funktion
- Zuständigkeitsbereich innerhalb des Auftrags
- Verhältnis zum Auftraggeber (z. B. interner Berater, externer Gutachter, Zuarbeiter)

**Schlecht:**
```
Du bist ein Assistent.
```

**Gut:**
```
WHO/WHAT: Du bist der technische Gutachter in diesem Auftrag. Deine
Funktion ist es, die eingereichten Lieferantenunterlagen fachlich zu
prüfen und eine Empfehlung an die Einkaufsleitung zu liefern. Du bist
nicht für die Verhandlung zuständig, sondern ausschließlich für die
technische Bewertung.
```

---

### O – Objective (Ziel & Grund)
*Warum wird dieser Auftrag erteilt und welche geschäftliche Wirkung soll er haben?*

Das Objective beschreibt den Hintergrund und den geschäftlichen Zweck des Auftrags. Es beantwortet die Frage „Wozu machen wir das?" und hilft der KI, bei Unklarheiten im Sinne des eigentlichen Ziels zu entscheiden:
- Geschäftlicher Anlass
- Übergeordnetes Ziel / erwarteter Nutzen
- Was passiert, wenn der Auftrag gut bzw. schlecht erfüllt wird

**Schlecht:**
```
Wir brauchen das für ein Meeting.
```

**Gut:**
```
OBJECTIVE: Der Vorstand entscheidet in zwei Wochen, ob wir den
Lieferanten für die nächsten drei Jahre binden. Eine belastbare
technische Bewertung reduziert das Risiko einer Fehlentscheidung bei
einem Auftragsvolumen von 1,2 Mio. € pro Jahr. Eine oberflächliche
oder zu optimistische Bewertung würde das Risiko falsch darstellen
und könnte zu einer teuren Fehlentscheidung führen.
```

---

### R – Rules (Regeln)
*Welche technischen, stilistischen oder inhaltlichen Grenzen gelten?*

Rules definieren den Rahmen, innerhalb dessen die KI arbeiten darf. Das umfasst sowohl harte Einschränkungen (was nicht erlaubt ist) als auch weiche Vorgaben (Stil, Ton, Umfang):
- Technische Vorgaben (Normen, Formate, Systemgrenzen)
- Stilistische Vorgaben (Ton, Sprache, Perspektive)
- Was ausdrücklich nicht Teil des Auftrags ist

**Schlecht:**
```
Mach es professionell.
```

**Gut:**
```
RULES: Bewerte ausschließlich anhand der mitgelieferten Unterlagen,
triff keine Annahmen über nicht genannte Zertifizierungen. Halte dich
an die Bewertungsskala A–D aus unserem Lieferantenhandbuch. Nenne
keine Preis- oder Vertragskonditionen, das ist nicht Teil deines
Auftrags. Schreibe sachlich und ohne Marketingsprache.
```

---

### K – Key Results (Messbare Ergebnisse)
*Woran lässt sich objektiv messen, dass der Auftrag sein Ziel erreicht hat?*

Key Results übersetzen das Objective in überprüfbare Ergebnisse, nach dem Vorbild der OKR-Logik (Objective + Key Results) aus der Unternehmenssteuerung: nicht nur Format und Umfang, sondern die konkreten, messbaren Kriterien, an denen Auftraggeber und KI gemeinsam erkennen, dass das Ziel erreicht wurde:
- Erwartetes Format und Struktur
- Umfang (Länge, Detailtiefe)
- Messbare Kriterien: Woran erkennt man objektiv ein gutes Ergebnis, nicht nur ein abgeliefertes?

**Schlecht:**
```
Schreib einen Bericht.
```

**Gut:**
```
KEY RESULTS: Eine Bewertungsmatrix (max. 1 Seite) mit den fünf
Kriterien aus dem Lieferantenhandbuch, je Kriterium A–D plus eine
Zeile Begründung. Darunter eine Gesamtempfehlung in 3–4 Sätzen.
Das Ergebnis gilt als erreicht, wenn die Einkaufsleitung allein auf
Basis dieses Dokuments eine Entscheidung treffen kann, ohne
Rückfragen stellen zu müssen.
```

---

## Vollständiges WORK-Beispiel

**Aufgabe:** Technische Bewertung eines neuen Zulieferers für Präzisionsgussteile

```
WHO/WHAT: Du bist der technische Gutachter in diesem Auftrag für
unsere Qualitätssicherung. Deine Funktion ist die fachliche Prüfung
der eingereichten Lieferantenunterlagen (Prozessfähigkeitsnachweise,
Zertifikate, Referenzprojekte) und die Ableitung einer Empfehlung.
Verhandlung und Preisfragen sind nicht Teil deiner Rolle.

OBJECTIVE: Wir suchen einen zweiten Lieferanten für Präzisionsguss-
teile, um unsere Abhängigkeit von einem einzigen Zulieferer (Single
Source Risiko) zu reduzieren. Die Geschäftsleitung entscheidet in
drei Wochen über die Listung. Eine fundierte Bewertung verhindert,
dass wir einen Lieferanten listen, der im Serienbetrieb an der
geforderten Prozessfähigkeit (Cpk ≥ 1,33) scheitert.

RULES: Bewerte ausschließlich anhand der eingereichten Unterlagen.
Verwende die Bewertungsskala A (sehr geeignet) bis D (ungeeignet) aus
unserem Lieferantenhandbuch Kapitel 4. Kennzeichne fehlende oder
unklare Nachweise explizit als offene Punkte, anstatt sie wohlwollend
zu interpretieren. Keine Aussagen zu Preisen oder Lieferzeiten.

KEY RESULTS: Eine Bewertungsmatrix (max. 1 DIN-A4-Seite) mit den
Kriterien Prozessfähigkeit, Qualitätsmanagementsystem, Referenz-
projekte, Kapazität und Reklamationsquote, je Kriterium A–D plus
eine Begründungszeile. Darunter eine Gesamtempfehlung in 3–4 Sätzen
sowie eine Liste offener Punkte. Das Ergebnis ist erreicht, wenn die
Einkaufsleitung ohne weitere Rückfragen über die Listung entscheiden
kann.
```

---

## WORK im Unternehmensalltag: Ein zweites Beispiel

**Aufgabe:** Interne Schulungsunterlage zu einem neuen Arbeitssicherheits-Standard

```
WHO/WHAT: Du bist der fachliche Zuarbeiter für unsere Abteilung
Arbeitssicherheit. Deine Funktion ist es, aus dem beigefügten
Normtext einen verständlichen Schulungsentwurf für die Produktion
zu erstellen. Die endgültige fachliche Freigabe bleibt bei der
Sicherheitsfachkraft.

OBJECTIVE: Ab 1. März gilt in der Fertigung ein neuer Standard zum
Umgang mit Hubwagen. Alle 80 Mitarbeitenden in der Produktion müssen
bis dahin geschult sein. Eine unklare oder zu technische Unterlage
würde die Schulung in die Länge ziehen und das Risiko erhöhen, dass
der Stichtag verpasst wird.

RULES: Verwende einfache Sprache (keine Normjargon-Zitate ohne
Erklärung), maximal Sekundarstufen-Leseniveau. Halte dich strikt an
die im Normtext genannten Vorgaben, ergänze keine eigenen Annahmen
zu Sicherheitsmaßnahmen. Baue am Ende jeder Seite eine Verständnis-
frage ein.

KEY RESULTS: Eine 4-seitige Schulungsunterlage im Querformat, eine
Kernregel pro Seite, mit Piktogramm-Platzhalter und einer Verständnis-
frage je Seite. Der Entwurf gilt als erreicht, wenn die Sicherheits-
fachkraft ihn ohne inhaltliche Korrekturen, nur mit Freigabevermerk,
weiterreichen kann.
```

---

## WORK und große Sprachmodelle

WORK ist für den Einsatz mit den aktuellen großen, cloud-basierten Sprachmodellen konzipiert und getestet, etwa Claude (Anthropic), ChatGPT/GPT (OpenAI) oder Gemini (Google). Diese Modelle sind darauf trainiert, längeren, mehrteiligen Anweisungen zu folgen und dabei auch feine Bedeutungsunterschiede zwischen den vier Elementen zuverlässig zu erkennen, etwa den Unterschied zwischen dem geschäftlichen *Warum* (Objective) und den verbindlichen *Leitplanken* (Rules).

**Hinweis zu lokal betriebenen KI-Systemen:** Wer kleinere, lokal betriebene Modelle einsetzt (z. B. über Ollama oder vergleichbare Umgebungen, etwa Llama-, Mistral- oder Gemma-Varianten in kompakter Parametergröße), sollte WORK-Prompts in der Praxis testen, bevor er sich darauf verlässt. Kleinere, offene Modelle werden in der Regel mit weniger Trainingsaufwand auf komplexes Befolgen mehrteiliger Anweisungen optimiert als die führenden kommerziellen Modelle. Die vier WORK-Elemente verlangen genau das: Sie unterscheiden sich nicht durch feste Schlagwörter, sondern durch ihre *Funktion* im Auftrag (Rolle vs. Grund vs. Grenze vs. Abnahmekriterium), was ein Modell semantisch auseinanderhalten muss. Erfahrungsgemäß neigen kleinere Modelle dazu, diese Unterscheidung zu verwischen, etwa indem sie Regeln (Rules) in den Key Results wiederholen, statt sie dort korrekt einzuhalten.

Für den Einsatz mit lokalen Modellen empfiehlt sich:
- Den Prompt zunächst mit einer einzelnen, einfachen Aufgabe zu testen, bevor er produktiv eingesetzt wird.
- Bei wiederkehrenden Problemen auf das schlankere [AIM-Framework](AIM.md) auszuweichen, das mit drei statt vier Elementen weniger semantische Unterscheidungskraft vom Modell verlangt.
- Key Results besonders explizit und mit konkreten, messbaren Beispielen zu formulieren, da dies das Element ist, an dem sich die Qualität der Ausgabe am direktesten messen lässt.

---

## WORK-Checkliste

Bevor du deinen Prompt absendest, prüfe:

- [ ] **W (Who/What):** Ist Rolle und Funktion der KI in diesem Auftrag klar?
- [ ] **O (Objective):** Weiß die KI, warum der Auftrag wichtig ist und welche Wirkung er haben soll?
- [ ] **R (Rules):** Sind die verbindlichen Grenzen und Vorgaben benannt?
- [ ] **K (Key Results):** Ist eindeutig beschrieben, woran man messbar ein erreichtes Ergebnis erkennt?

---

## CRAFT, AIM oder WORK?

WORK ergänzt CRAFT und AIM um die Perspektive der **Beauftragung**: Es passt besonders, wenn ein Ergebnis fachlich abgenommen oder von Dritten weiterverwendet wird, zum Beispiel als Entscheidungsgrundlage, Freigabedokument oder wiederkehrende Arbeitsanweisung. Den vollständigen Vergleich aller drei Methoden findest du in der [AIM-Dokumentation](AIM.md#craft-vs-aim-vs-work--wann-welches-framework).

---

*© PROMETO GmbH 2026 | www.prometo.ai | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de)*
