# Wizards of Boz · live meekijken

Alleen de gebouwde webpagina (statisch). Er staan geen gegevens of geheime sleutels in:
de pagina haalt een wedstrijd op via de databasefunctie `live_wedstrijd`.
De broncode staat in de (privé) hoofdrepository, map `apps/live`.

Gebruik: `https://np1234-46.github.io/ScoreDiamond-live/?w=<wedstrijd-id>` (met `&compact=1` voor een smal iframe).

## ScoreDiamond Web (map `app`)

De app in de browser: `https://np1234-46.github.io/ScoreDiamond-live/app/`. Ook hier staan geen gegevens of geheime
sleutels in; na het inloggen haalt de pagina de gegevens van je eigen club op.

Bijwerken, vanuit de hoofdrepository: `WEBAPP_PAD=/ScoreDiamond-live/app npm run webapp`, en daarna de inhoud van
`apps/score/web-build/` in een lege map `app` zetten.
