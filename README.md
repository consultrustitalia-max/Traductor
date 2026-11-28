# Interprete in cuffia

Web app da telefono per la traduzione simultanea tra italiano e spagnolo o cinese, con Gemini Live Translate.

- Apri il link GitHub Pages del repository in Chrome sul telefono.
- Collega un paio di auricolari stereo: uno per ogni persona.
- Incolla una chiave API di Google AI Studio e premi **Avvia traduzione**.

Il microfono del telefono ascolta entrambe le persone. L'app apre due sessioni Gemini in parallelo:
una traduce verso la seconda lingua, l'altra verso l'italiano. Ogni traduzione esce in un solo auricolare.

La chiave resta salvata nel browser del telefono e viene inviata solo a `generativelanguage.googleapis.com`.
Il modello `gemini-3.5-live-translate-preview` è in anteprima.
