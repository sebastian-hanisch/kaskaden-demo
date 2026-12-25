# Kaskaden und Ausbreitung – lastbasierte Kaskadenausfälle, SIR-Epidemieschwelle – Streamlit-Demo

**[→ Demo live ausprobieren](https://sebastianhanisch-kaskaden-demo.streamlit.app/)**

Neuntes Stück der **Graphen-und-Netzwerke-Reihe** der "Konzepte"-Reihe für die Website "Sebastian Hanisch – Operations Research und Machine Learning", Kind von Stück 8 (Robustheit, [robustheit-demo](https://github.com/sebastian-hanisch/robustheit-demo)): dort war jeder Knotenausfall ein EINMALIGES, unabhängiges Ereignis (Zufall oder gezielt) – hier geht es um FOLGEEREIGNISSE, die aus einem einzigen Ausfall eine viel größere Katastrophe machen. Zwei Dynamiken: **Lastbasierte Kaskadenausfälle** (in Anlehnung an Motter & Lai 2002, Phys. Rev. E 66, 065102(R); Abweichungen unter „Modell und Verfahren“): jeder Knoten trägt eine Anfangslast (seine Betweenness) und eine Kapazität = (1+α)·Anfangslast (Toleranz α); fällt ein Knoten aus, verteilen sich die kürzesten Wege neu – manche Knoten tragen jetzt mehr Last als ihre Kapazität und fallen ebenfalls aus, eine Kettenreaktion, die den einmaligen Schaden aus Stück 8 um ein Vielfaches übertreffen kann. **SIR-Ausbreitung** (Zustände S, I, R, diskrete Zeit; Pastor-Satorras & Vespignani 2001 untersuchen das verwandte SIS-Modell): eine stochastische Infektion (S→I→R, diskrete Zeit) verbreitet sich über die Kanten – skalenfreie Netze haben eine deutlich niedrigere Epidemieschwelle als homogene Netze (hier an den drei Vehikeln aus Stück 7/8 GEMESSEN, nicht vorausgesetzt).

**Einordnung in die Reihe:** die Reihe hat dreizehn Stücke (zwölf im Baum, dazu die Fall-Demo interne-verlinkung-demo), dies ist das neunte (Details in `graphen-planung/PLAN.md` des Portfolio-Ordners):

```
1 BFS und DFS (Wurzel)                                                        [gebaut: bfs-dfs-demo]
 ├─ 2 Brücken und Artikulationspunkte ─ 4 Euler-Touren                        [gebaut: bridges-demo, euler-tour-demo]
 ├─ 3 Starke Zusammenhangskomponenten, topologische Sortierung                [gebaut: scc-demo]
 ├─ 5 Graphfärbung                                                            [gebaut: graph-coloring-demo]
 ├─ 6 Zentralität ─ 7 Strukturkennzahlen ─ 8 Robustheit ─ 9 Kaskaden/Ausbr.   [gebaut: centrality-demo, strukturkennzahlen-demo, robustheit-demo, kaskaden-demo ─ DIESES STÜCK]
 │                            └─ 10 Kritische Knoten härten                   [gebaut: haertung-demo]
 └─ 11 Bandbreite ─ 12 Bandbreite von G(n,k,b) und Cliquenüberdeckung         [gebaut: bandbreite-demo, cliquenbandbreite-demo]
```

Ergebnis in Kürze: Die **kritische Toleranz** (kleinstes α, ab dem ein Hub-Ausfall auf dem skalenfreien Netz KEINE Sekundärausfälle mehr auslöst) unterscheidet die drei Vehikel im gezeigten Beispiel (Seed 35) deutlich klarer als der Schaden bei einem festen α (über andere Seeds streut sie stark, s. H3): **α\*=17.0 beim skalenfreien Netz** gegen nur **α\*=2.8 beim Betriebsnetz** und **α\*=0.0 exakt beim Barbell** (ein Satz: die Brücke ist nach der ersten Entfernung schon getrennt). Bei der Ausbreitung zeigt sich die Richtung der Aussage von Pastor-Satorras & Vespignani 2001 (dort SIS, hier SIR): das skalenfreie Netz hat eine etwa **halb so große Epidemieschwelle** wie ein vergleichbar großes homogenes Netz (β_c=0.033 gegen 0.064) – messbar niedriger, aber (bei den hier gewählten, endlichen Größen) NICHT buchstäblich null, wie ein vereinfachtes Schlagwort suggerieren könnte. Eine ehrliche Design-Entscheidung: die Mean-Field-Formel β_c=μ·⟨k⟩/⟨k²⟩ trifft auf einen Zufallsgraph erkennbar besser zu als auf das raumstrukturierte Straßenraster – ein strukturelles, kein zufälliges Manko (s. unten).

## Warum dieses Problem

Ein einzelner Knotenausfall ist selten das ganze Bild: in Stromnetzen, Verkehrsnetzen und im Internet lösen Ausfälle häufig FOLGEEREIGNISSE aus – überlastete Leitungen/Router übernehmen die umgeleitete Last und fallen selbst aus, was wiederum weitere Umleitungen erzwingt (Motter & Lai 2002 nennen als Beispiel den Ausfall im Stromnetz der westlichen USA vom 10. August 1996). Ähnlich verbreitet sich eine Infektion nicht gleichmäßig, sondern hängt entscheidend von der Netzstruktur ab: auf einem skalenfreien Kontaktnetz (wenige, aber extrem gut vernetzte "Superspreader"-Knoten) kann sich eine Epidemie schon bei sehr kleiner Ansteckungswahrscheinlichkeit ausbreiten, während Netze mit beschränktem Grad eine echte, positive Schwelle haben (Pastor-Satorras & Vespignani 2001, SIS-Modell). Beide Dynamiken macht diese Demo an denselben drei Vehikeln (Betriebsnetz, skalenfreies Netz, Barbell) messbar und vergleichbar.

## Design-Entscheidung: Mean-Field-Formel auf Raster gegen Zufallsgraph

Die heterogene Mean-Field-Näherung β_c=μ·⟨k⟩/⟨k²⟩ setzt implizit ein "gut gemischtes" Netz ohne starke räumliche Struktur voraus (ein Konfigurationsmodell-artiges Netz). Ein reines Straßenraster ist das Gegenteil: es ist niedrigdimensional und räumlich stark strukturiert (kaum Abkürzungen). Gemessen bei 289 Knoten (μ=0.3, Zufalls-Seed 35): auf der **Zufallsgraph-Option** des Betriebsnetzes (Poisson-artige Gradverteilung) liegt die gemessene Schwelle bei β\*=0.091 gegen die Vorhersage β_c=0.064 (Abstand 0.027), auf dem **unversperrten Raster** gleicher Größe bei β\*=0.147 gegen β_c=0.079 (Abstand 0.068). Beim unversperrten Raster wird der Abstand von 144 auf 289 Knoten nicht kleiner: 0.040 bei 144 Knoten, 0.068 bei 289 (β in 0,005-Schritten, 100 Läufe, s. `tests/test_claims.py`). Im Standardraster (100 Knoten, 20 % gesperrt) sind es β\*=0.142 gegen β_c=0.094 (Abstand 0.048). Für den eigentlichen Formelvergleich verwendet diese Demo darum die Zufallsgraph-Option; das reine Raster bleibt als Instanz wählbar und zeigt die größere Abweichung.

## Vorab-Hypothesen (vor der Messung notiert, hier geprüft)

| Hypothese | Ergebnis |
|---|---|
| **H1** Die Kaskaden-Lastneuberechnung je Runde stimmt mit einer unabhängigen Brandes-/networkx-Neuberechnung überein. | ✅ Bestätigt auf >20 kleinen Instanzen (Betriebsnetz, Skalenfrei, Barbell), Runde für Runde. |
| **H2** Ein Hub-Ausfall auf dem skalenfreien Netz löst eine Kaskade aus, die ein Vielfaches des einmaligen Schadens (Stück 8: 1 Knoten) kostet. | ✅ Bestätigt: bei Standard-Toleranz α=0.5 fallen 57 von 150 Knoten aus – das 57-fache. |
| **H3** Die kritische Toleranz unterscheidet die drei Vehikel deutlicher als der Schaden bei einem festen α. | ✅ Im Beispiel (Seed 35) bestätigt: α\*=17.0 (Skalenfrei) gegen 2.8 (Betriebsnetz) gegen 0.0 (Barbell) – rund Faktor 6 zwischen Skalenfrei und Betriebsnetz, wo der Schaden bei α=0.5 sich nicht annähernd so stark unterscheidet (G=0.38 gegen 0.39 – bei diesem einen Instanzpaar gleich groß). Beides stützt sich auf dieses Paar; über andere Seeds streut es stark: Seeds 1 bis 8: α\* skalenfrei 20.0 / 3.8 / 10.4 / 7.4 / 3.2 / 9.4 / nicht erreicht / 16.2 gegen Betriebsnetz 3.4 / 6.8 / 3.4 / 1.6 / 2.0 / 3.4 / 2.4 / 2.2 (bei Seed 2 umgekehrt); Gesamtausfall bei α=0.5 im Mittel über neun Seeds 41.0 % (skalenfrei) gegen 29.9 % (Betriebsnetz). |
| **H4** α→∞ stoppt die Kaskade beim Anfangsausfall (keine Sekundärausfälle), UNABHÄNGIG von der Instanz. | ⚠️ **Mit einer dokumentierten Einschränkung bestätigt:** empirisch auf allen drei Vehikeln und >55 zufälligen Stichproben (0 Ausreißer) – aber eine direkte Folge der Formel Kapazität = (1+α)·Anfangslast bleibt: ein Knoten mit Anfangslast EXAKT 0 hat Kapazität 0 für JEDES α; trägt er später auch nur minimal Last, fällt er trotzdem aus. Auf den hier verwendeten Instanzen/Größen nicht beobachtet, aber kein Beweis, dass es nie vorkommt (s. Grenzen unten). |
| **H5** Der Barbell zeigt den dramatischsten Kaskaden-Sonderfall: die Kaskade endet exakt nach Runde 1. | ✅ Bestätigt als Satz (nicht nur gemessen): nach Entfernung eines Brückenendes trägt in den beiden entstehenden vollständigen Teilgraphen kein Knoten mehr Last. |
| **H6** SIR degeneriert bei β=1, μ=0 zu einer deterministischen BFS-Wellenfront. | ✅ Bestätigt EXAKT (kein Toleranzband nötig) gegen `bfs_distances` auf allen Testinstanzen. |
| **H7** Das skalenfreie Netz hat eine messbar niedrigere Epidemieschwelle als ein vergleichbar großes homogenes Netz (angelehnt an Pastor-Satorras & Vespignani 2001, dort SIS). | ✅ Bestätigt: β_c=0.033 (Skalenfrei) gegen 0.064 (Betriebsnetz, Zufallsgraph-Option) – etwa halb so groß. NICHT bestätigt: "praktisch keine Schwelle" – bei den hier gewählten endlichen Größen bleibt β_c positiv und die Formel liefert eine sinnvolle, von Null verschiedene Zahl. |
| **H8** Die Mean-Field-Formel trifft auf ALLE Betriebsnetz-Varianten gleich gut zu. | ❌ **Widerlegt:** auf dem reinen Straßenraster ist der Abstand zur Formel STRUKTURELL größer als auf der Zufallsgraph-Option (s. Design-Entscheidung oben) – kein Rauschen. |
| **H9** Die mittlere SIR-Endgröße ist nicht fallend in β (über viele Läufe gemittelt). | ✅ Bestätigt (Mittelwert-Aussage) auf >100 (Instanz, Seed)-Kombinationen, gebändert gegen Stichprobenrauschen. |

## Befunde (gemessen, keine Behauptungen)

Seed 35, Standardeinstellungen sofern nicht anders angegeben; die SIR-Simulation ist stochastisch (Python-`random`, plattformstabile Seed-Formel), die Kaskade und die Instanzen sind deterministisch.

| Frage | Ergebnis |
|---|---|
| **Stimmt das Verfahren?** | ✅ Kaskaden-Lastneuberechnung je Runde == unabhängige Brandes-/networkx-Neuberechnung; Barbell-Sonderfall exakt (Runde 1); SIR-Erhaltungssatz S+I+R=n in JEDEM Zeitschritt; β=1,μ=0 exakt gegen BFS-Erreichbarkeit |
| **Skalenfreies Netz, Kaskade** (150 Knoten, 296 Kanten, Hub-Ausfall) | bei α=0.5: 57 von 150 Knoten fallen aus (G=0.38, **57-facher** Schaden gegenüber dem einmaligen Ausfall aus Stück 8). Kritische Toleranz **α\*=17.0**. |
| **Betriebsnetz, Kaskade** (100 Knoten, 144 Straßen, 20 % gesperrt, Hub-Ausfall) | bei α=0.5: 39 von 100 Knoten fallen aus (G=0.39 – **bei Seed 35 praktisch derselbe Schaden wie beim skalenfreien Netz bei diesem α**, aber nur bei diesem Instanzpaar: über neun Seeds im Mittel 41.0 % gegen 29.9 %). Kritische Toleranz **α\*=2.8** – schon bei α=3.0 GAR KEIN Sekundärausfall mehr. |
| **Barbell, Kaskade** (16 Knoten, k=8) | kritische Toleranz **α\*=0.0 EXAKT** (Satz) – die Brücke trennt sofort, keine Lastumverteilung mehr möglich. |
| **Barbell, Ausbreitung** (β=0.2, μ=0.3, Patient Null in einer Clique, 100 Läufe) | mittlere Endgröße 9.2 von 16; p50=8 (nur EINE Clique, Brücke NICHT passiert) gegen p90=16 (beide Cliquen) – nur **30 % der Läufe** überqueren die Brücke überhaupt. |
| **Epidemieschwelle, Betriebsnetz** (289 Knoten, Zufallsgraph-Option, μ=0.3) | β_c=0.0636 (Formel) gegen gemessen 0.0907 (Abstand +0.027, endliche Größe) |
| **Epidemieschwelle, Betriebsnetz** (100 Knoten, reines Raster) | β_c=0.0939 gegen gemessen 0.1423 (Abstand +0.048 – **deutlich größer** als bei der Zufallsgraph-Option, strukturell, s. Design-Entscheidung) |
| **Epidemieschwelle, Skalenfrei** (288 Knoten, μ=0.3) | β_c=0.0330 gegen gemessen 0.0397 (Abstand nur +0.007, viel enger als beim Betriebsnetz) – **etwa halb so groß** wie beim Betriebsnetz (Verhältnis 0.52) |

Presets (8), alle mit den Zahlen in ihren Hilfetexten (`tests/test_presets.py`):

| Preset | Was es zeigt |
|---|---|
| Barbell-Kaskade (bricht sofort ab) | Brückenende-Ausfall trennt sofort in K7+K8, Kaskade endet nach Runde 1 exakt |
| Barbell-Ausbreitung (muss die Brücke passieren) | p50=8 (eine Clique), p90=16 (beide) – nur 30 % überqueren die Brücke |
| Skalenfrei-Kaskade (ein Hub-Ausfall reißt ein Vielfaches mit) | 57-facher Schaden bei α=0.5, kritische Toleranz α\*=17.0 |
| Kritische Toleranz messen (Barbell: exakt 0) | α\*=0.0 exakt, im Kontrast zu 17.0 (Skalenfrei) und 2.8 (Betriebsnetz) |
| Betriebsnetz robust gegen Kaskaden | α\*=2.8 – schon bei α=3.0 kein Sekundärausfall mehr |
| Epidemieschwelle Betriebsnetz gegen Mean-Field-Formel | β_c=0.064 gegen gemessen 0.091 (Zufallsgraph-Option, enger als das reine Raster) |
| Skalenfrei hat eine deutlich niedrigere Schwelle | β_c=0.033 gegen 0.064 beim Betriebsnetz – etwa halb so groß |
| Drei-Netze-Vergleich | Beide Dynamiken nebeneinander: Skalenfrei am verwundbarsten in BEIDEN |

## Modell und Verfahren

- **Betriebsnetz, Skalenfreies Netz, Barbell** (`kas_scenario.py`, wortgleich aus `robustheit-demo`): dieselben drei Vehikel wie in Stück 8.
- **Lastbasierte Kaskade** (`motter_lai_cascade`, in Anlehnung an Motter & Lai 2002): Anfangslast = Betweenness auf dem vollen Graphen (einmal berechnet), Kapazität = (1+α)·Anfangslast; rundenweise Neuberechnung auf dem Restgraphen, bis keine neuen Ausfälle mehr auftreten. Abweichungen von der Arbeit: Die Last ist dort die Zahl der kürzesten Wege durch den Knoten, hier die Betweenness (bei mehreren kürzesten Wegen anteilig). G ist dort die relative Größe der größten Zusammenhangskomponente nach der Kaskade, hier der Anteil der ausgefallenen Knoten. Das skalenfreie Netz entsteht dort aus einer vorgegebenen Gradverteilung, hier durch bevorzugte Anbindung.
- **Skalenfreies Netz** in Anlehnung an Barabási & Albert 1999: Die Arbeit beginnt mit m0 Knoten, hier bilden diese zu Beginn einen Kreis.
- **Kritische Toleranz** (`critical_tolerance`): kleinstes α aus einem Sweep (0 bis 20), ab dem keine Sekundärausfälle mehr auftreten.
- **SIR-Ausbreitung** (`sir_simulate`, `sir_many_runs`): diskrete Zeit, S/I/R-Zustände, `random.Random`-Hauskonvention für plattformstabile Reproduzierbarkeit.
- **Epidemieschwelle** (`epidemic_threshold_prediction`): β_c=μ·⟨k⟩/⟨k²⟩ aus den GEMESSENEN Gradmomenten des konkreten Graphen. Die Form ⟨k⟩/⟨k²⟩ ist die gradbasierte Mean-Field-Schwelle aus der Übersicht von Pastor-Satorras u. a. 2015 (dort für β/μ in stetiger Zeit; die Arbeit von 2001 behandelt SIS und nennt sie nicht). Auf die diskrete Zeit dieser Demo übertragen ist sie eine Näherung. In der Befundtabelle sind die 289er-Netze in β-Schritten von 0,005 gemessen, das Raster mit 100 Knoten in Schritten von 0,01; die App rechnet Schritt 3 in Schritten von 0,01 und zeigt beim skalenfreien Netz 0.0396.

## Was die App zeigt

1. **Vier Schritte** (Schritt-Regler): **Kaskade/Ausbreitung in Aktion** (Karte mit Schieberegler über Runden/Zeitschritte) → **Kaskadengröße über die Toleranz** (G(α)-Kurve, kritische Toleranz markiert, Vervielfachungsfaktor-Balken – nur im Kaskade-Modus) → **Endgröße der Ausbreitung über β** (Kurve mit Streuband, Pastor-Satorras-Schwelle gestrichelt – nur im Ausbreitung-Modus) → **Drei Netze im Vergleich** (kritische Toleranz UND Epidemieschwelle je Netz, tabellarisch).
2. **Dynamik-Umschalter** (Kaskade / Ausbreitung): schaltet zwischen den beiden Regler-Sätzen um (Toleranz α ↔ β/μ/Wiederholungen) – Schritt 2 und 3 zeigen einen erklärenden Hinweis statt eines leeren Diagramms, wenn der aktuelle Modus nicht zu ihnen passt.
3. Regler: Instanz (Betriebsnetz / Skalenfreies Netz / Barbell), instanzspezifische Parameter, Startknoten-Strategie (höchste Last / Zufall), Zufalls-Seed (+🎲); Permalink in der Adresszeile.

## Was nicht funktioniert hat / Grenzen

- **Kapazität = (1+α)·Anfangslast wird für Knoten mit Anfangslast 0 problematisch.** Ein Knoten ohne jede Betweenness im Ausgangsnetz (z. B. ein Blatt) hat Kapazität 0 für JEDES α – trägt er nach einem Ausfall anderswo im Netz auch nur minimal Last, fällt er sofort aus, unabhängig von der Toleranz. Auf den drei Vehikeln dieser Demo empirisch nicht beobachtet (0 Ausreißer bei >55 Stichproben), es ist eine direkte Folge der Formel, keine Eigenheit dieser Implementierung.
- **Mean-Field-Formel auf räumlich strukturierten Netzen.** Die Epidemieschwellen-Formel trifft auf ein reines Straßenraster spürbar schlechter zu als auf einen Zufallsgraph gleicher Kantenzahl – ein strukturelles, kein zufälliges Manko (s. Design-Entscheidung oben).
- **"Kritische Toleranz" ist binär definiert** (keine Sekundärausfälle oder mindestens einer) – nicht als Prozentsatz an Gesamtschaden. Ein Netz mit vielen kleinen, aber knapp unterschwelligen Sekundärausfällen zählt hier noch als "kaskadierend".
- **SIR ohne Immunitätsverlust.** Genesene Knoten können sich nie wieder anstecken – für Krankheiten mit nachlassender Immunität eine Vereinfachung.
- **Synthetische Instanzen.** Betriebsnetz, skalenfreies Netz und Barbell sind erzeugt, keine echten Infrastruktur- oder Kontaktnetzdaten.

## Tests

`tests/test_scenario.py` (Rauchtests der drei Instanzen, wortgleich aus `robustheit-demo`), `tests/test_algorithm_base.py` (wortgleich kopierte Bausteine gegen networkx), `tests/test_cascade.py` (Korrektheits-Kette Punkte 1–4: Lastneuberechnung je Runde gegen unabhängige Brandes-/networkx-Neuberechnung, Monotonie/Terminierung, α→∞-Grenzfall, Barbell-Sonderfall exakt), `tests/test_sir.py` (Korrektheits-Kette Punkte 5–8: Erhaltungssatz jeden Zeitschritt, β=0-Grenzfall, β=1/μ=0 exakt gegen BFS, Mittelwert-Monotonie in β auf >100 Instanzen), `tests/test_evaluation.py` (Korrektheits-Kette Punkte 9–10: Epidemieschwelle gebändert gegen Pastor-Satorras, skalenfrei messbar niedriger, Design-Entscheidung Raster/Zufallsgraph, Sonderfälle), `tests/test_presets.py` (jede Zahl der Hilfetexte), `tests/test_claims.py` (jede README-Zahl über die echten Auswertungsfunktionen), `tests/test_app.py` (AppTest – Voreinstellung, jedes Preset, jeder Schritt für jede Instanzart und Dynamik, bedingte Regler, Permalink-Grenzen, Footer).

```
python -m pytest tests/ -v
```

## Dateistruktur

| Datei | Inhalt |
|---|---|
| `app.py` | Streamlit-App |
| `kas_algorithm.py` | Bausteine (wortgleich aus robustheit-demo), Kaskade (Motter & Lai), SIR-Ausbreitung, Epidemieschwelle |
| `kas_scenario.py` | Betriebsnetz, skalenfreies Netz, Barbell, Erdős-Rényi (wortgleich aus robustheit-demo) |
| `kas_evaluation.py` | Analyse, α-Sweep/kritische Toleranz, Vervielfachungsfaktor, β-Sweep/Epidemieschwelle, Netzvergleich |
| `kas_visualization.py` | Plotly-Figuren (Kaskaden-/SIR-Karte, G(α)-Kurve, β-Endgrößen-Kurve, Netzvergleichsbalken) |
| `kas_presets.py`, `kas_constants.py` | Permalink, Presets, gemessene Werte |
| `tests/` | Tests |

## Bewusst nicht umgesetzt

Kritische Knoten härten (Stück 10 der Reihe, inzwischen als haertung-demo gebaut) – ein eigenes Stück, das gezielte Mitigation/Verstärkung ausgewählter Knoten gegen genau diese beiden Dynamiken behandelt.

## Lokal ausführen

```
python -m venv venv
venv\Scripts\pip install -r requirements-dev.txt
venv\Scripts\streamlit run app.py
```

## Literatur

- Motter, A. E., & Lai, Y.-C. (2002). *Cascade-based attacks on complex networks.* Physical Review E 66, 065102(R).
- Pastor-Satorras, R., & Vespignani, A. (2001). *Epidemic spreading in scale-free networks.* Physical Review Letters 86(14), 3200–3203 (gelesen als arXiv cond-mat/0010317).
- Pastor-Satorras, R., Castellano, C., Van Mieghem, P., & Vespignani, A. (2015). *Epidemic processes in complex networks.* Reviews of Modern Physics 87, 925 (Schwellenformel für SIR).
- Barabási, A.-L., & Albert, R. (1999). *Emergence of scaling in random networks.* Science 286, 509–512.
- Brandes, U. (2001). *A faster algorithm for betweenness centrality.* Journal of Mathematical Sociology 25(2), 163–177 (Betweenness-Berechnung, wortgleich aus `robustheit-demo`/`centrality-demo`).

Gebaut mit Streamlit, Plotly, NumPy und pandas.

---

Diese Demo ist Teil des Portfolios von [Sebastian Hanisch](https://sebastianhanisch.net) – Operations Research und Machine Learning ([Über mich](https://sebastianhanisch.net/ueber-mich.html)). Mehr zur Reihe: [Graphen und Netzwerke: BFS bis Cliquenbandbreite](https://sebastianhanisch.net/konzepte-graphen-netzwerke.html).
