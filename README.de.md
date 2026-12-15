# Vocara: KI-Sprachagenten für kleine Unternehmen

**Eine Rezeption, die jeden Anruf annimmt, in Minuten eingerichtet.** Mit Vocara erstellt ein Unternehmen einen KI-Sprachagenten aus einer Vorlage (Rezeption, Kundenservice oder Vertrieb), trägt seine eigenen Angaben ein und spricht live im Browser mit dem Agenten. Nach jedem Anruf fasst Vocara ihn zusammen: Transkript, Zusammenfassung, die Angaben des Anrufers und was der Agent erledigt hat, zum Beispiel einen Termin gebucht.

[▶ Live-Demo ausprobieren (kostenloses Konto)](https://vocara.shabbir.pro) · [English version](README.md)

[![Vocara-Startseite](screenshots/01-landing-light.png)](https://vocara.shabbir.pro)

> Dieses Repository ist die Fallstudie: was das Produkt tut und wie gut es funktioniert. Die Anwendung ist nicht veröffentlicht; **ein Code-Einblick ist im Vorstellungsgespräch möglich.** Alle gezeigten Unternehmen, Anrufer und Anrufe sind erfunden. Die Oberfläche der Anwendung ist auf Englisch.

---

## Das Problem

Kleine Unternehmen verpassen Anrufe. Die Zahnärztin ist bei einem Patienten, im Laden ist viel los, und um sechs schließt das Büro. Jeder verpasste Anruf kann eine verlorene Buchung oder ein verärgerter Kunde sein. Eine Rezeption rund um die Uhr ist zu teuer, und alte Telefonmenüs nerven die Anrufer.

Ein KI-Sprachagent kann jeden Anruf annehmen, häufige Fragen beantworten und Termine buchen. Aber er muss sich ohne Technikkenntnisse einrichten lassen, natürlich klingen, darf nie vorgeben, ein Mensch zu sein, und muss jeden Anruf nachvollziehbar festhalten.

## Was ein Unternehmen tun kann

1. **Mit einer Vorlage starten:** Rezeption (Termine und Nachrichten), Kundenservice (Antworten aus den eigenen Dokumenten des Unternehmens) oder Vertrieb (qualifiziert neue Interessenten).
2. **Dem Agenten das Unternehmen beibringen,** mit einem einfachen Formular: Name, Öffnungszeiten, Leistungen, Adresse. Die Begrüßung des Agenten wird aus diesen Angaben gebildet.
3. **Im Browser mit ihm sprechen,** mit einem Klick, und das Live-Transkript mitlesen.
4. **Jeden Anruf nachlesen:** das vollständige Transkript, eine kurze Zusammenfassung, Name und Nummer des Anrufers, den Grund des Anrufs und die erledigten Aufgaben, etwa einen gebuchten Termin.
5. **Sehen, wie die Agenten arbeiten,** in der Übersicht: Anrufe pro Tag, Ergebnisse, Erfolgsquote und Kosten pro Minute.
6. **Eigene KI-Schlüssel nutzen,** wenn es die Anbieter direkt bezahlen möchte. Schlüssel werden verschlüsselt gespeichert und nie wieder angezeigt.

| | |
|---|---|
| ![Agenten-Editor mit Testanruf](screenshots/02-agent-editor-light.png) | ![Ein Anruf mit Zusammenfassung, Angaben und Aufgaben](screenshots/03-call-detail-light.png) |
| ![Übersicht über die Anrufe aller Agenten](screenshots/06-dashboard-light.png) | ![Anrufverlauf](screenshots/07-calls-light.png) |

Weitere Screenshots, hell und dunkel und auf dem Handy: [`screenshots/`](screenshots/).

## Ergebnisse

| | Ergebnis |
|---|---|
| Einrichtung | eine funktionierende Rezeption aus einer Vorlage in wenigen Minuten, ohne Technikkenntnisse |
| Anrufprotokolle | jeder Anruf wird automatisch festgehalten, und jede Zusammenfassung wird mit dem aufgezeichneten Ergebnis abgeglichen |
| Ausfallsicherheit | ist ein KI-Anbieter ausgelastet oder ausgefallen, wechselt der Anruf zu einem Ersatzanbieter, statt den Anrufer in der Stille zu lassen |
| Ehrlichkeit | der Agent stellt sich immer als KI-Assistent vor, wie es der EU AI Act ab August 2026 verlangt |
| Laufende Kosten | läuft auf kostenlosen Tarifen mit festen Grenzen: 3-Minuten-Anrufe, Tageslimits pro Konto und ein Schalter, der Anrufe pausiert |

## Sicherheit und Datenschutz

- **Die Daten jedes Unternehmens sind strikt getrennt.**
- **Eigene Schlüssel bleiben geheim:** verschlüsselt gespeichert, nur auf dem Server genutzt, nie an den Browser zurückgeschickt.
- **Für die EU gebaut:** Die Daten liegen in der EU, und der Agent sagt immer offen, dass er eine KI ist.
- **Kostengrenzen statt Rechnung:** Nutzungsgrenzen pro Konto und für die ganze Plattform, dazu ein Ausschalter.

## Technik (Überblick)

Next.js und TypeScript für die Web-App, Python für die Sprachagenten, LiveKit für Sprache in Echtzeit, Supabase für Konten und Daten, Spracherkennung, Sprachausgabe und Sprachmodelle von Deepgram, Groq und Google; helles und dunkles Design, funktioniert auf dem Handy.

## Was wir gelernt haben

- **Vorlagen schlagen leere Seiten.** Kleine Unternehmen wollen keine Prompts schreiben. Mit einer Rezeption, die schon Termine buchen kann, tragen sie nur ihre Angaben ein.
- **Das Anrufprotokoll ist das Produkt.** Inhaber vertrauen dem Agenten, weil sie jeden Anruf nachlesen, sehen, was er gebucht hat, und die Zusammenfassung mit dem Gespräch vergleichen können.
- **Mit Ausfällen rechnen.** Sprache in Echtzeit verzeiht keine Fehler. Ein Ersatz für jeden Anbieter hält den Anrufer im Gespräch.
- **Ehrlich von Anfang an.** Sich als KI-Assistent vorzustellen, ist Pflicht, und Kunden sehen darin einen Grund, dem Produkt zu vertrauen.

---

Erstellt von [Shabbir](https://shabbir.pro). Code-Einblick im Vorstellungsgespräch möglich.
