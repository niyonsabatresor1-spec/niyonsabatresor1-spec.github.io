# Naast elkaar

Spoken Dutch for people who speak English and Kinyarwanda. One self-contained page, nine short lessons, 150 phrases. Every phrase is shown as **Dutch · pronunciation · English · Kinyarwanda**.

Each lesson has a short note in English and Kinyarwanda, a phrase list, a short dialogue, and a four-question check. The round button speaks the Dutch with the browser’s Web Speech API (`nl-NL`). A lesson is marked checked on that device when the quiz score is at least 3 out of 4. Progress is stored only in the browser (`localStorage`). Nothing is sent to a server.

## Use it

Open `naast-elkaar.html` (or `index.html`) in a browser. There is no build step and no install. The file is fully self-contained: CSS, lesson data, and scripts are all inlined.

Or serve the folder:

```bash
python3 -m http.server 47321
```

Then open `http://127.0.0.1:47321/`.

## Lessons

1. Groeten — Greetings
2. Voorstellen — Introductions
3. Getallen — Numbers
4. Dagen, maanden en tijd — Days, months and time
5. Eten en drinken — Food and drink
6. De weg vragen — Directions
7. Winkelen — Shopping
8. Reizen — Travel
9. Een gesprek — Basic conversation

A few Kinyarwanda word choices should still be checked by a native speaker, including “please” (`Nyamuneka`), “good evening” (`Mwiriwe neza`), eight (`umunani`), and clock times (Rwanda’s six-hour spoken-clock offset).
