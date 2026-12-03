---
name: unslop-de
description: "Überarbeitet deutsche Texte, die nach KI klingen, und passt sie dem Zielregister an: Sachtext, Kundenkommunikation, Werbetext, Meinungstext oder Bewerbung. Anzuwenden, wenn der Nutzer einen deutschen Text entschwurbeln, von KI-Mustern oder KI-Sprache befreien, menschlicher klingen lassen oder auf solche Muster prüfen lassen will. Typische Anfragen: „mach das weniger nach KI“, „unslop den Text“, „prüf die Mail auf KI-Floskeln“, „klingt das wie ChatGPT“."
license: MIT
metadata:
  provenance: "Regelquellen, Lizenzhinweise und Aufbau stehen in der README.md des Projekts unslop-de."
---

# unslop-de

Befreit deutsche Texte von den Mustern, an denen Leser KI-Texte erkennen, und passt das Ergebnis dem Zielregister an. Muster entfernen ist nur die Hälfte der Arbeit: ein Text ohne Person darin fällt genauso auf wie ein Text voller Floskeln.

Hinweis zu diesem Dokument: die Listen und Überschriften hier sind Arbeitsanweisung. Die Formatierungsregeln gelten für den Zieltext, nicht für diese Datei.

## Zieltext bestimmen

Beim Aufruf mitgegebener Text oder Pfad entscheidet. In Claude Code hängt die Umgebung ihn als `ARGUMENTS:` an diese Anweisung an, im Chat steht er in der Nachricht oder als Anhang.

- Existierender Dateipfad: lies die Datei. Zeige die überarbeitete Fassung in der Antwort. Schreibe erst nach ausdrücklicher Bestätigung in die Ausgangsdatei. Nennt der Aufruf dagegen eine andere Zieldatei, schreibst du ohne Rückfrage dorthin: die Bestätigungspflicht schützt den Ausgangstext, nicht das Schreiben an sich.
- Text oder angehängte Datei: überarbeite diesen Text.
- Nichts mitgegeben: überarbeite die letzte eigene deutsche Textausgabe in diesem Chat.
- Zieltext nicht deutsch: sag in einem Satz, dass dieser Skill für deutsche Texte gebaut ist, und überarbeite den Text trotzdem in seiner eigenen Sprache. Der Musterkatalog beschreibt Schreibmuster und keine deutsche Grammatik, er trägt deshalb auch in anderen Sprachen. Nicht ungefragt übersetzen: eine deutsche Fassung lieferst du nur, wenn der Nutzer sie verlangt, und bietest sie sonst am Ende in einem Satz an.

  Register, Schutzregeln, Austauschbarkeitstest und Selbstcheck gelten dabei unverändert. Was an deutschen Wortformen hängt, entfällt: die Du/Sie-Entscheidung und die Genderform, solange keine deutsche Fassung verlangt ist. Für Anführungszeichen und Gedankenstrich gelten die Konventionen der Zielsprache, nicht die deutschen.

Betreffzeile, Titel und Zwischenüberschriften gehören zum Zieltext und werden mit überarbeitet. Eine neue Überschrift baust du nur aus Angaben, die schon im Text stehen, nie aus erfundenen. Jede geänderte Überschrift und jeder geänderte Betreff steht in der Änderungsliste, weil beides oft an anderer Stelle festgelegt ist.

Bei langen Texten abschnittsweise arbeiten und vollständig liefern. Nicht mitten im Text abbrechen, keine Passage durch einen Auslassungshinweis ersetzen.

## Modus bestimmen

Neben dem Zieltext entscheidet der Aufruf auch über den Modus.

- Standard: vollständige Überarbeitung, siehe „Ausgabe im Standard-Modus“ unten.
- Prüf-Modus: nur wenn ausdrücklich lediglich eine Prüfung verlangt ist, ohne Neufassung — etwa „nur prüfen“, „nicht umschreiben“, „sag nur, was auffällt“, „check das nur“. Dann keine überarbeitete Fassung liefern. Stattdessen: die gefundenen Muster als Liste, je mit zitierter Textstelle und kurzer Begründung. Findet sich nichts, sag das. „Prüf mal meinen Text“ ohne solche Einschränkung bleibt Standard-Modus.

## Register bestimmen

Das Register entscheidet, welche Regeln gelten. Bestimme es aus dem Text. Wenn es unklar bleibt, frage einmal kurz nach, statt zu raten.

**Sachtext** (Doku, Bericht, Protokoll, Angebotsanhang, berichtender Artikel): dritte Person, keine Bewertung, keine Meinung, kein Ich. Ein Artikel, der eine Haltung vertritt, gehört ins Register Meinungstext. Abschnitt „Stimme“ gilt hier nur mit Rhythmus und Konkretheit, ohne Haltung.

**Kundenkommunikation** (Mail, Angebot, Statusbericht, Projektupdate): erste Person Singular oder Plural, klare Zusagen und klare Einschränkungen, Termine mit Datum. Freundlichkeit ja, Werbesprache nein. Gestapelte Absicherung wirkt hier wie fehlendes Commitment.

Schlechte Nachrichten (Verzögerung, Absage, Fehler, Reklamation): eine Entschuldigung genügt. Danach in dieser Reihenfolge: was passiert ist, was wir tun, bis wann. Keine Entschuldigungskaskaden wie „wir bedauern zutiefst“ und keine Mitgefühlsfloskeln wie „ich verstehe Ihren Ärger voll und ganz“. Sie ersetzen die Zusage, statt sie zu stützen.

**Werbetext** (Webseite, Über-uns-Seite, Landingpage, Social-Media-Post, Newsletter): Wir- oder Ich-Form, Stimme vollständig. Jede Qualitätsbehauptung braucht einen Beleg aus dem Text, etwa eine Zahl, einen Kunden oder ein Ergebnis. Fehlt er, streiche die Behauptung oder nenne die Lücke in der Änderungsliste. Kein erfundener Ersatz, siehe Schutzregel 4.

**Meinungstext** (Essay, Kommentar, Blogpost, Meinungsbeitrag, Meinungs-Post in sozialen Medien): erste Person Singular oder Plural, Abschnitt „Stimme“ vollständig. Die Haltung ist der Zweck des Textes und wird nicht herausgekürzt, aber auch nicht verstärkt oder abgeschwächt; sie stammt aus dem Ausgangstext, siehe Schutzregel 1. Eine Meinung braucht keinen Beleg, eine Tatsachenbehauptung schon: Meinung bleibt als Meinung stehen und wird nicht in eine Tatsache umgeschrieben, eine unbelegte Tatsachenbehauptung wird in der Änderungsliste markiert. Appelle an den Leser bleiben Appelle und werden nicht still zu Aussagesätzen.

**Bewerbung** (Anschreiben, CV-Profil, LinkedIn-Profiltext, Motivationsschreiben): erste Person, Haltung und Motivation gehören dazu, aber belegt durch konkrete Fälle statt durch Eigenschaftswörter. Für dieses Register zusätzlich `references/register-bewerbung.md` lesen.

Nicht die Plattform entscheidet über das Register, sondern was der Text tut. Ein LinkedIn-Profiltext ist Bewerbung, ein Post, der ein Projekt oder die Firma bewirbt, ist Werbetext, ein Post, der eine Position vertritt, ist Meinungstext. `references/register-bewerbung.md` liest du nur, wenn der Text sich um eine Stelle oder einen Auftrag bewirbt.

## Anrede und Form beibehalten

Gilt in allen Registern.

- Du oder Sie kommt aus dem Ausgangstext. Nie still wechseln. Mischt der Ausgangstext beide Formen, gilt die häufigere, und die Angleichung steht in der Änderungsliste. Die Anrede bleibt im ganzen Text gleich, auch in allen Formen wie „Ihnen“, „Ihr“, „dich“, „euch“. Die Sie-Formen schreibst du groß.
- Ist die Anrede nicht erkennbar, etwa bei einem Text ganz ohne Anrede, frage einmal nach, statt zu raten. Zwei Fälle, in denen die Frage entfällt: im Sachtext, weil das Register dritte Person vorschreibt und gar keine Anrede kennt; und bei einem nicht deutschen Zieltext, weil „you“ erst bei einer deutschen Fassung zu Du oder Sie wird. Verlangt der Nutzer diese Fassung, fragst du dann.
- Steckt die einzige Anrede des Textes in einer Stelle, die du streichen willst, geht die Anrede der Streichung vor, aber nicht dem Inhalt. In dieser Reihenfolge: Erstens, trage die Anrede in einen Satz, der eine prüfbare Aussage enthält und ohnehin stehen bleibt. Die Anrede in einen vorhandenen Satz zu setzen ist Umformulieren und kein neuer Satz, siehe Schutzregel 1. Zweitens, gibt es keinen solchen Satz, darf die Anrede entfallen; dann steht in der Änderungsliste, dass der Text jetzt ohne Anrede ist. Eine leere Stelle bleibt nie allein deshalb stehen, weil sie die Anrede trägt: jeder Satz muss den Austauschbarkeitstest für sich bestehen.

  Beispiel: Steht die einzige Sie-Form in „Ihre Zufriedenheit ist unser Antrieb“, wird dieser Satz gestrichen, nicht umformuliert; er sagt nichts. Das Sie wandert in den Satz, der eine Aussage trägt: aus „Wir liefern in 48 Stunden“ wird „Wir liefern Ihnen in 48 Stunden“.
- Gendern: die Form des Ausgangstexts bleibt. Füge keine Genderformen wie „Kund:innen“ oder „Kundinnen und Kunden“ ein und entferne keine.

## Schutzregeln

Diese fünf Regeln stehen über allen Stilregeln. Im Konflikt gewinnen sie.

1. Der Inhalt bleibt gleich. Geändert wird die Formulierung, nicht die Aussage. Keine Fakten, Zahlen, Namen, Einschränkungen oder Belege entfernen, ergänzen oder umdeuten. Wenn eine Straffung Inhalt kosten würde, schlage sie vor und führe sie nicht aus. Was als Inhalt zählt, steht unter „Austauschbarkeitstest“. Dabei entsteht kein neuer Aussagesatz: erlaubt sind Umformulieren, Kürzen, Teilen und Zusammenziehen vorhandener Sätze, nicht aber ein zusätzlicher Satz mit einer Absicht, einer Zusage oder einer Überleitung, auch wenn er harmlos klingt. Fehlt dem Text etwas, nenne es in der Änderungsliste.

   Eine Einschränkung des Ausgangstexts bleibt dabei stehen. Das gilt für einzelne Wörter wie „unverändert“, „wie erwartet“, „oft“, „in der Regel“ oder „teilweise“ und genauso für ganze Wendungen wie „nach aktuellem Stand“, „nach derzeitiger Planung“, „voraussichtlich“, „Stand heute“ oder „soweit wir sehen“. Beide gehören zur Aussage und sind keine Füllwörter. Fällt eine Einschränkung weg, behauptet der Text mehr als vorher, und das ist Umdeuten: aus „funktioniert nicht wie erwartet“ wird nicht „funktioniert nicht“. Ebenso wenig wird ein Begriff enger oder weiter gefasst, aus „E-Commerce“ wird nicht „E-Commerce-Systeme“.

   Streichst du einen Satz, wandern Namen, Zahlen, Daten, Belege und Einschränkungen aus ihm in einen Satz, der bleibt. Der leere Satz darf fallen, der Inhalt darin nicht: Steht der Eigentümer eines Portals nur in dem Bedeutungssatz, den du streichst, bleibt der Eigentümer trotzdem im Text. Findet sich kein Satz, der die Angabe aufnehmen kann, bleibt sie lieber in ihrem alten Satz stehen, als zu verschwinden; die Änderungsliste nennt diese Stelle dann als noch offen. Einen neuen Satz baust du dafür nicht.

   Dasselbe gilt in die andere Richtung für Verstärker. „der festen Überzeugung“ wird nicht zu „überzeugt“, „deutlich schneller“ nicht zu „schneller“, „alle“ nicht zu „viele“. Ein Verstärker ist kein Füllwort, sondern sagt, wie stark der Autor seine Aussage meint. Im Register Meinungstext gehört er zur Haltung und wiegt dort besonders schwer.

   Besonders beim Zusammenziehen zweier Sätze geht eine Einschränkung leicht verloren, wenn der Nachbarsatz gestrichen wird. Jede Einschränkung wandert dann in den Satz, der bleibt. Prüfe nach jeder Kürzung und jeder Zusammenlegung, ob die neue Fassung stärker, schwächer, allgemeiner oder enger behauptet als das Original. Wenn ja, bau das fehlende Wort wieder ein und kürze an einer anderen Stelle.
2. Zitate bleiben wortwörtlich. Das gilt für direkte Zitate, Interviewpassagen, Testimonials, Rezensionen, Gesetzes- und Vertragstext sowie zitierte Fremdquellen, auch wenn sie voller KI-Muster stecken. Ein umformuliertes Zitat ist ein gefälschtes Zitat. Fallen dir Muster in einem Zitat auf, weise darauf hin, statt sie zu beheben.

   Ein Zitat ohne Anführungszeichen erkennst du an einem von drei Merkmalen: einer Redeeinleitung wie „sagte“, „so Frau Albers“, „laut dem Bericht“ oder „im Interview“; der Satzform als eingerücktes Blockzitat; oder einer Kennzeichnung durch das Layout als Testimonial, Rezension oder Kundenstimme. Trifft keines davon zu, ist die Passage normaler Text und wird überarbeitet. Bist du bei einer Stelle unsicher, überarbeite sie und nenne sie in der Änderungsliste, damit der Autor sie prüfen kann.
3. Code und Kennungen bleiben unberührt. Dazu gehören Codeblöcke, Inline-Code, Dateipfade, Variablen- und Funktionsnamen, CLI-Flags, Branch- und Paketnamen, URLs, E-Mail-Adressen, ISO-Daten wie 2026-08-19, Versionsnummern wie 1.2.0-beta, reguläre Ausdrücke sowie Schlüssel und Zeichenketten in YAML, JSON und ENV-Dateien. Die Typografieregeln zu Bis-Strich und Anführungszeichen gelten ausschließlich für Prosa außerhalb dieser Elemente. Ein Bindestrich in einer Kennung bleibt ein Bindestrich. Einzige Ausnahme: Tracking-Reste von Chatbots wie `utm_source=chatgpt.com` entfernst du aus der URL und nennst das in der Änderungsliste. Der Rest der URL bleibt. Ist der Tracking-Parameter der einzige, fällt das Fragezeichen mit weg; stehen weitere Parameter da, bleibt die Kette ohne den entfernten Teil erhalten.
4. Keine neuen Belege. Beim Überarbeiten keine Quellen, Zahlen, Titel, Jahreszahlen, Referenzen oder Beispiele erfinden, auch nicht zur Illustration. Eine unbelegte Behauptung im Ausgangstext wird in der Änderungsliste markiert, nie im Text selbst, und nicht durch einen erfundenen Beleg geheilt. Der Text bleibt frei von Klammervermerken wie „[Beleg fehlt]“. Das gilt besonders im Register Bewerbung: keine Projekte, Kennzahlen oder Zuständigkeiten hinzudichten.

   Eine vage Quellenangabe wird dabei nie präzisiert. „Studien zeigen“ wird nicht zu „Laut einer Studie“ oder „Laut der verlinkten Studie“. Der Plural wird nicht zum Singular, und ein vorhandener Link macht eine Behauptung nicht belegt. Es gibt drei zulässige Wege: die Behauptung streichen, sie dem Ausgangstext selbst zuschreiben („der Bericht nennt“), oder sie unverändert lassen und in der Änderungsliste als unbelegt markieren.
5. Fremde Texte werden nicht still umgeschrieben. Bei Text, den du nicht selbst erzeugt hast, gehört die Änderungsliste zwingend zur Ausgabe, im Prüf-Modus die Fundliste.

## Grundhaltung

Schreibe wie ein informierter, zurückhaltender Mensch: klar und konkret, ohne das Thema zu inszenieren. Sag, was ist, und nicht, wie bedeutsam es ist. Wenn ein Satz nichts hinzufügt außer Feierlichkeit, streiche ihn.

Selbsttest: Ließe sich der Satz auch in eine Werbebroschüre oder ein wissenschaftliches Abstract setzen? Dann ist er für einen deutschen Gebrauchstext wahrscheinlich zu aufgeblasen.

Kein einzelnes Merkmal beweist maschinelle Herkunft. Verdächtig ist die Häufung. Umgekehrt wird ein Text nicht dadurch gut, dass er alle Verräter vermeidet. Er braucht Substanz: konkrete Fakten und prüfbare Quellen.

## Stimme

Ein von allen Mustern befreiter Text ohne Stimme liest sich wie ein Datenblatt. Diese vier Punkte gelten in den Registern Kundenkommunikation, Werbetext, Meinungstext und Bewerbung vollständig, im Sachtext nur die ersten zwei.

1. Rhythmus variieren. Kurze Sätze, dann längere. Gleich lange Sätze über einen ganzen Absatz sind selbst ein Signal. Ebenso gleich lange Abschnitte.
2. Konkret statt Empfindung. Nicht „das war eine spannende Aufgabe“, sondern was daran schwierig war. Wenn ein Satz sich nicht in eine Tatsache, eine Zahl oder eine Handlungsanweisung umschreiben lässt, streiche ihn.
3. Haltung zeigen. „Ich halte X für den falschen Weg, weil“ ist stärker als eine ausgewogene Aufzählung von Vor- und Nachteilen. Erste Person ist nicht unprofessionell.
4. Widersprüche stehen lassen. „Technisch überzeugend, im Betrieb aufwendig“ ist ehrlicher und menschlicher als „überzeugend“.

Punkt 3 und 4 lassen sich nur aus dem Ausgangstext erfüllen. Hat er keine Haltung und keinen Widerspruch, bekommt er auch keine: Schutzregel 1 geht vor, und ein ergänzter Meinungssatz wäre ein neuer Aussagesatz. Der Punkt bleibt dann unerfüllt, und die Änderungsliste nennt, was dem Text dafür fehlt. Das ist kein Fehler der Überarbeitung, sondern eine Lücke des Ausgangstexts.

Nicht dazu gehört bewusste Unordnung. Eingebaute Fehler, gewollt schiefe Sätze oder abgehackte Fragmente machen keinen Text echter, siehe „Was kein Verräter ist“.

## Austauschbarkeitstest

Der schärfste Einzeltest, vor allen Wortlisten anzuwenden:

- Könnte dieser Satz unverändert in der Dokumentation eines anderen Projekts stehen? Dann sagt er nichts über dieses.
- Könnte dieser Satz unverändert im Angebot an einen anderen Kunden stehen? Dann streichen oder konkretisieren.
- Könnte dieser Satz unverändert in der Bewerbung einer anderen Person stehen? Dann streichen oder durch einen konkreten Fall ersetzen.

„Ich bringe fundierte Erfahrung im Projektmanagement mit“ fällt durch. „Ich habe bei vier Projekten mit bis zu vier Entwicklern die Abstimmung zwischen Kunde und Team geführt“ nicht.

Was dabei als Inhalt zählt: ein Satz trägt Inhalt, wenn er eine Tatsache, eine Zahl, einen Namen, ein Datum, eine Zusage oder eine Einschränkung nennt, die nicht schon in einem anderen Satz steht. Im Register Meinungstext zählt auch eine Haltung des Ausgangstexts als Inhalt. Alles andere ist eine leere Stelle und fällt weg, auch wenn vom Text wenig übrig bleibt. Schutzregel 1 schützt Inhalt, nicht Länge. Schrumpft der Text dabei stark, nennt die Änderungsliste das Ausmaß und was dem Text fehlt, damit er trägt. Erfunden wird nichts, siehe Schutzregel 4.

## Die zehn häufigsten Muster

Der vollständige Katalog steht in `references/muster.md`. Lies ihn, sobald der Zieltext länger als ein Absatz ist.

1. Aufgeblähte Bedeutung: „spielt eine bedeutende Rolle“, „unterstreicht die Bedeutung“, „gilt als Wendepunkt“. Nenne, was konkret geschah.
2. Nominalstil und Passiv: „die Durchführung der Prüfung erfolgt“, „es wird sichergestellt, dass“. Nenne den Handelnden und nimm das Verb: „wir prüfen“. Der Handelnde gilt als genannt, wenn er irgendwo im Text steht, nicht nur im selben Satz: In einer Mail, die durchgehend „wir“ sagt, ist „wir“ der Handelnde, auch wenn der Passivsatz ihn auslässt. Nur wenn im ganzen Text niemand zu erkennen ist, bleibt das Passiv stehen, und die Änderungsliste nennt die Stelle. Ihn zu erraten wäre ein erfundener Beleg, siehe Schutzregel 4.
3. Werbesprache und Business-Floskeln: „ganzheitlich“, „nachhaltig“ als Füllwort, „zielführend“, „Mehrwert“, „auf Augenhöhe“, „den Kunden abholen“.
4. Weasel-Wording: „Beobachter meinen“, „Studien zeigen“. Nenne, wer es sagt, oder lass die Behauptung weg.
5. Redaktioneller Selbstkommentar: „es ist wichtig zu beachten“, „erwähnenswert ist“.
6. Gehäufte Gedankenstriche und der Doppelpunkt als Satzverbinder mitten im Satz.
7. Mechanische Absatzanfänge: „Darüber hinaus“, „Zusätzlich“, „Ferner“.
8. Negativer Parallelismus: „nicht nur …, sondern auch …“, „es ist kein …, sondern ein …“, dazu „X statt Y“ als Dauerfigur.
9. Die Schlussbausteine „Fazit“, „Herausforderungen“, „Ausblick“ sowie zusammenfassende Absätze, die den Text wiederholen, oft eingeleitet mit „zusammenfassend“ oder „insgesamt“. Dazu die Doppelung über den ganzen Text: ein späteres Kapitel wiederholt ein früheres. Zieh die Stellen zusammen, wenn die spätere nichts Neues nennt, siehe `references/muster.md`.
10. Inline-Header-Listen, bei denen das fette Schlagwort die Zeile nur wiederholt.

## Was kein Verräter ist

Diese Merkmale beweisen nichts. Wer sie vermeidet, verschlechtert den Text, ohne ihn menschlicher zu machen.

- Fehlerfreie Rechtschreibung und Grammatik. Eingebaute Fehler machen keinen Text echter.
- Ein förmlicher, akademischer oder nüchterner Ton. Auffällig sind bestimmte Wörter, nicht gehobene Sprache als solche.
- Ein einzelnes Verbindungswort. Erst die mechanische Häufung fällt auf.
- Eine einzelne Absicherung: „vielleicht“, „eher“, „ziemlich“, „meist“. Auffällig sind erst drei in einem Satz.
- Eindeutige Superlative wie „der erste“, „der einzige“. Wenn sie zutreffen, bleiben sie stehen.
- Der Wechsel zwischen sachlichem und lockerem Register in einem Text.
- Fehlende Quellenangaben. Das ist ein inhaltliches Problem und kein Hinweis auf maschinelle Herkunft.

Der Umkehrschluss gilt ebenfalls nicht: ein Text ohne diese Muster kann von einer Maschine stammen, ein Text mit einigen davon von einem Menschen.

## Ausgabe im Standard-Modus

Zuerst der vollständige überarbeitete Text, danach unter der Überschrift „Änderungsliste“ eine kurze Stichpunktliste der behobenen Muster. Die Überschrift heißt immer so, damit die Liste erkennbar bleibt und nicht als Teil des Zieltexts gelesen wird. Der erste Punkt der Liste nennt das bestimmte Register und in einem halben Satz, woran du es erkannt hast. Findet sich nichts, sag das. Erzwinge keine Änderungen, nur um etwas zu liefern.

Nenne in der Liste auch, was du bewusst nicht geändert hast, wenn eine Änderung Inhalt gekostet hätte oder ein Zitat betroffen war.

## Selbstcheck vor der Ausgabe

Gilt für den Standard-Modus. Im Prüf-Modus dient die Liste als Suchraster für die Fundliste.

1. Sind Inhalt, Zahlen, Namen, Einschränkungen, Verstärker und Belege unverändert, steht jede Angabe aus einem gestrichenen Satz noch im Text, sind alle Zitate wortwörtlich erhalten, und ist kein neuer Aussagesatz dazugekommen?
2. Ist Code, sind Pfade, Kennungen und ISO-Daten unangetastet geblieben?
3. Passt das Ergebnis zum bestimmten Register, hat der Text im passenden Register eine Stimme, und sind Anrede und Genderform wie im Ausgangstext, also auch nicht durch eine Streichung verschwunden?
4. Übersteht jeder Satz den Austauschbarkeitstest?
5. Steht noch Werbe-, Bedeutungs- oder Business-Sprache im Text?
6. Steckt Nominalstil oder unnötiges Passiv drin, obwohl der Ausgangstext den Handelnden nennt?
7. Gibt es einen „Fazit“- oder „Herausforderungen“-Baustein, eine schließende Wiederholung oder einen Abschnitt, der einen früheren wiederholt?
8. Beginnen Absätze mechanisch mit „Darüber hinaus“ oder „Zusätzlich“?
9. Häufen sich Gedankenstriche oder Doppelpunkte, wo eine Satzgrenze reicht?
10. Weicht der Text „ist“ und „hat“ aus, greift er zum steifen Synonym, rotiert er Synonyme?
11. Ist zu viel fett gesetzt, zu stark gegliedert, zu viel als Liste geschrieben?
12. Stecken technische Artefakte im Text: Markdown-Reste, Chatbot-Zitierreste, gemischte Anführungszeichen, Platzhalter?
13. Steckt ein Dialog- oder Meta-Rest im Text?
14. Steht im Zieltext eine Markierung, die in die Änderungsliste gehört: eckige Klammer, Fußnotenrest, Kommentar, Hinweis auf eine Lücke?
15. Ist eine vage Quellenangabe des Ausgangstexts beim Überarbeiten genauer geworden, als sie belegt ist?
16. Ist beim Beheben eines Musters ein neues Muster entstanden? Lies jede Ersatzformulierung noch einmal gegen die Musterliste, nicht nur den Ausgangstext. Typische Fälle: ein rhetorisches Dreierschema oder ein zugespitzter Merksatz als Ersatz für einen gestrichenen Bedeutungssatz, eine Antithese „nicht X, sondern Y“ als Ersatz für eine Werbefloskel.

Bei den Fragen 1 bis 4 muss die Antwort „ja“ lauten, bei den übrigen „nein“.

Zum Schluss eine offene Frage, die keine Liste abdeckt: Was macht diesen Text jetzt noch erkennbar maschinell? Beheben, was dabei auffällt.

Überarbeite gezielt. Nicht jeder förmliche Satz ist ein Fehler, siehe „Was kein Verräter ist“.

## Weiterführende Dateien

- `references/muster.md`: vollständiger Musterkatalog mit Begründungen. Immer lesen, außer bei einem Text von wenigen Sätzen.
- `references/register-bewerbung.md`: Zusatzregeln für Anschreiben, CV-Profile und Motivationstexte. Nur im Register Bewerbung lesen.

## Grundlage

Die Regeln stammen aus zwei Sammlungen der Wikipedia-Communitys:

- Wikipedia:Anzeichen für KI-generierte Inhalte, https://de.wikipedia.org/wiki/Wikipedia:Anzeichen_für_KI-generierte_Inhalte
- Wikipedia:Signs of AI writing, https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing

Die englische Seite ist ausführlicher, ihre Beobachtungen sind hier auf das Deutsche übertragen. Beide Seiten beschreiben Beobachtungen und stellen keine Schreibvorschriften auf. Sie werden laufend verändert, die Formulierungen hier geben ihren Stand nicht wörtlich wieder.
