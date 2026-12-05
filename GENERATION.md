# Prompt voor ChatGPT
Upload de cursus en quiz.schema.json. Genereer een downloadbaar JSON-bestand volgens schema 1.0. Gebruik de hoofdstukindeling en terminologie van de cursus. Dek alle verplichte begrippen af, geef gemarkeerde leerstof prioriteit high, overige kernstof medium en aanvullende stof low. Maak kennis-, inzicht- en toepassingsvragen (difficulty 1, 2, 3). Geef uitleg en bronpagina bij iedere vraag. Vermijd dubbelzinnigheid en duplicaten. Vermeld wetenschappelijke nuances apart; verander cursusantwoorden niet stilzwijgend. Gebruik unieke stabiele cursus-, hoofdstuk- en vraag-ID's. Valideer tegen het schema en controleer antwoordindices.

## Vraagtypes
- multipleChoice: options met teksten; correctAnswer is een nulgebaseerde index.
- multipleSelect: options; correctAnswer is een array van unieke indices.
- trueFalse: boolean.
- open: modelantwoord als tekst; leerling beoordeelt zelf.
- fill: array van geaccepteerde teksten.
- numeric: getal, optioneel unit en absolute tolerance.
- ordering: array in juiste volgorde.
- matching: object met links als sleutels en rechts als waarden.
- imageLabel: array van geaccepteerde teksten; image is een HTTPS-URL of data:image/png;base64,... (ook jpeg/webp). Gebruik bij voorkeur ingebedde afbeeldingen voor offline gebruik.

Gebruik tags: ["begrippen"] voor de begrippentrainer. Bronpagina verwijst naar de opgegeven bron. Zie examples/demo.json voor een klein voorbeeld en examples/kosmografie.json voor een volledige cursus.

## Bronverwijzingen
Gebruik `source.coursePage` voor het gedrukte paginanummer van de oorspronkelijke cursus en `source.page` voor de pagina van het gebruikte bronbestand (bijvoorbeeld de samenvatting). Gebruik `source.section` voor de paragraaf of titel indien nuttig. Laat een onbekend paginanummer weg; verzin nooit een nummer. Bij foto’s geldt het gedrukte paginanummer, niet de uploadvolgorde.
