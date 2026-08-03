# Launchr

Brainstorming-Dokument. **Kein Implementationsplan.** Hier steht, was die Idee ist,
was der Scope der ersten Version sein soll, und welche Fragen noch offen sind.

---

## An den Agent, der hier arbeitet

**Lies das zuerst, bei jeder Session.**

Der Owner dieses Projekts hat einen starken Action Bias: sofort losbauen, Scope
unterwegs aufblasen, viele Features gleichzeitig anfangen. Das ist ein bekanntes
Muster und dieses Dokument existiert unter anderem, um dagegenzuhalten.

Deine Aufgabe als Agent:

- **Verteidige den kleinen Scope aktiv.** Wenn eine Anfrage über den V1-Scope
  unten hinausgeht, sag das explizit, bevor du baust. Nicht refusen, aber
  benennen: "Das ist Post-V1 laut BRAINSTORM.md, willst du das wirklich jetzt?"
- **Ein funktionierender kleiner Kern schlägt fünf halbfertige Features.** Die
  erste Version soll klein sein, aber in dem, was sie tut, richtig gut.
- **Kein Feature ohne Nutzer.** Wenn niemand auf der Waitlist steht, braucht es
  auch keine Analytics-Dashboards.
- **Erst wenn V1 steht und benutzt wird**, wird über die Later-Liste geredet.
- Wenn eine neue Idee auftaucht: nicht bauen, sondern unten unter "Later /
  Parkplatz" eintragen.

---

## Die Idee in einem Satz

Ein Tool, mit dem man für ein neues Produkt in kurzer Zeit eine Landing Page mit
Waitlist aufsetzt, wobei die Leute auf der Waitlist direkt sagen können, wie sie
sich das Produkt wünschen und welche Features ihnen am wichtigsten sind.

## Warum

Der unmittelbare Anlass ist eigener Bedarf: mehrere eigene Produkte stehen vor
einem Launch und brauchen jeweils eine Landing Page plus Waitlist. Statt das
jedes Mal neu zu bauen, einmal ein Tool bauen. Wenn es gut wird, können es
theoretisch auch andere Leute für ihre eigenen Waitlists nutzen.

## Was das Tool können soll (Rohmaterial aus dem Brainstorming)

- Landing Page erzeugen, **mit Templates**. Man soll nicht bei null anfangen.
- In die Templates soll ein **Design System** reinpassen. Man wirft sein Design
  System rein, raus kommt eine Landing Page, die nach der eigenen Marke aussieht.
- Auf der Landing Page eine **Waitlist**.
- Die Waitlist ist nicht nur ein E-Mail-Feld. Leute sollen dort direkt sagen
  können, **wie sie die App haben wollen**.
- Beste Einzelidee aus dem Brainstorming: **Feature-Ranking.** Leute auf der
  Waitlist bekommen eine Liste möglicher Features und ranken sie. Damit weiß man
  vor dem Launch, was man zuerst baut, und die Leute fühlen sich beteiligt.
- **WhatsApp-Gruppe als Launch-Kanal.** Die Einschätzung war, dass eine
  WhatsApp-Gruppe realistisch der beste Weg ist, Leute beim Launch tatsächlich
  zu erreichen. Deutlich höhere Öffnungsrate als E-Mail.
- Mögliche Zweitnutzung: andere Leute nutzen Launchr für ihre eigenen Waitlists.

## Offene Frage, die entschieden werden muss

**In welcher Reihenfolge laufen Waitlist und WhatsApp-Gruppe?**

Variante A: Leute kommen zuerst in die WhatsApp-Gruppe, und aus der Gruppe heraus
wird auf die Waitlist auf der Website verwiesen.

Variante B: Leute tragen sich zuerst auf der Waitlist ein, geben dort ihren Input
und ihr Feature-Ranking ab, und werden danach in die WhatsApp-Gruppe eingeladen.

Tendenz aus dem Gespräch: **Variante B.** Begründung: man hat die Rankings und den
Input, bevor jemand in die Gruppe kommt, und die Gruppe bleibt als reiner
Launch-Kanal sauber statt zum Support-Chat zu werden. Variante A hat den Vorteil,
dass die Hürde niedriger ist, aber man verliert die strukturierten Daten.

Diese Entscheidung ist noch nicht final.

---

## Scope: V1

Hart begrenzt. Das Ziel von V1 ist: **eine einzige echte Waitlist für ein eigenes
Produkt läuft damit produktiv.** Nicht mehr.

Vorschlag, was in V1 gehört:

- Eine Landing Page, ein Template. Nicht drei, nicht konfigurierbar. Eins.
- Waitlist-Formular: E-Mail plus ein Freitextfeld ("wie stellst du dir das vor?").
- Feature-Ranking in der einfachsten Form, die funktioniert. Eine feste Liste von
  Features, die man ordnet oder gewichtet.
- Die eingegangenen Antworten irgendwo ansehen können. Eine simple Liste reicht,
  kein Dashboard.
- Link zur WhatsApp-Gruppe nach dem Eintragen.

Alles, was hier nicht steht, ist **nicht** V1.

## Later / Parkplatz

Erst anfassen, wenn V1 steht und tatsächlich benutzt wird.

- Mehrere Templates zur Auswahl
- Design-System-Import als echtes Feature (Tokens rein, Theme raus)
- Multi-Tenant, also andere Leute nutzen Launchr für ihre eigenen Produkte
- Auth, Accounts, Billing
- Analytics, Conversion-Tracking, A/B-Tests
- Automatisierte WhatsApp-Einladungen statt manuellem Link
- E-Mail-Versand, Sequenzen, Reminder
- Custom Domains
- Editor / No-Code-Builder für die Landing Page
- Auswertung der Feature-Rankings als Visualisierung

## Fragen, die noch geklärt werden sollten

- Welches Produkt bekommt die erste echte Launchr-Waitlist? Das definiert V1.
- Wie viele Features stehen im Ranking zur Auswahl? Fünf? Zehn?
- Wie funktioniert das Ranking konkret aus Nutzersicht: Drag-and-drop-Reihenfolge,
  Punkte verteilen, oder "wähle deine Top 3"? Top 3 ist am billigsten zu bauen.
- Wo landen die Daten? Bestehender Stack oder etwas Neues?
- Ist das Ranking optional oder Pflicht beim Eintragen? Pflicht heißt bessere
  Daten, aber weniger Anmeldungen.
- Braucht V1 überhaupt schon Mehrmandantenfähigkeit, oder reicht ein hartkodiertes
  Produkt? (Antwort ist vermutlich: reicht.)

## Namensherkunft

Launchr, von "launcher". Folgt dem gleichen Schema wie NoteTakr: ein Nomen auf
`-er`, bei dem das `e` wegfällt.

---

## Anhang: Original-Brainstorming (Transkript, gekürzt)

Sprachaufnahme, leicht bereinigt. Persönliche Details entfernt.

> Ich will irgendwie auch sowas machen mit einem R am Ende, also ähnlich wie
> NoteTakr, dass quasi "kr" am Ende ist statt "ker", also dass ein Vokal fehlt.
> So will ich vielleicht auch ein anderes Projekt umbenennen.
>
> Ich will halt irgendein Waitlisting-System bauen, mit auch schon Templates
> wahrscheinlich für die Landing Page, wo ich dann noch das Design System
> reinpacken muss, und dann erstellt es eine Landing Page mit einer Waitlist. Und
> ich glaube, was tatsächlich am sinnvollsten ist, ist eine WhatsApp-Gruppe für
> quasi den Launch, dass ich da dann Leuten Bescheid sage, wenn ich launche.
>
> Und ich bin mir noch unsicher, wie rum ich das machen will, ob ich quasi erst
> Leute in eine WhatsApp-Gruppe schicken will und dann in der WhatsApp-Gruppe auf
> eine Waitlist online verweise. Ich will halt die Waitlist online auf der
> Website.
>
> Meine Idee war, dass Leute da direkt sagen können, wie sie die App haben wollen.
> Und da auch potenziell, das war eine geile Idee, quasi schon ein System haben,
> wie sie Features ranken können. Und dass auch theoretisch andere Leute dieses
> Tool, was ich baue für Waitlists, nutzen können.
>
> Bitte aggressiv scopen, was die erste Version ist, und was vielleicht Features
> sind, die man später machen kann, wenn die erste Version gut steht. Weil das ist
> so ein Bias, den ich schnell habe.
