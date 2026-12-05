# Leerstoftrainer v1.0
Open index.html rechtstreeks in een browser. Geen installatie, backend of API-sleutel nodig. Kosmografie is ingebouwd. Importeer andere cursussen via de JSON-bestandskiezer. Voortgang wordt per cursus-ID lokaal opgeslagen; browserinstellingen kunnen lokale opslag blokkeren. Open vragen worden door de leerling zelf beoordeeld, in examenmodus pas na afloop. Numerieke antwoorden gebruiken een punt of komma als decimaalteken, zonder duizendtalscheiding.

## GitHub Pages
Maak een repository leerstoftrainer, upload de inhoud van deze map naar de hoofdmap en activeer Settings > Pages > Deploy from a branch > main / (root). De applicatie is één zelfstandig HTML-bestand met ingebouwde cursus; de losse JSON is ook importeerbaar. Geen buildstap. De repository is niet automatisch aangemaakt.

## Nieuwe cursussen
Gebruik GENERATION.md en quiz.schema.json met ChatGPT. De app controleert het formaat en de antwoordstructuur bij import; de runtime-validator is handgeschreven en geen volledige JSON Schema-validator. Voortgang is niet gesynchroniseerd tussen toestellen. Externe afbeeldingen vereisen internet.
