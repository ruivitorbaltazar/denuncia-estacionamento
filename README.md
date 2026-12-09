# Denúncia de Estacionamento (web app)

Phone web app: photos -> one complaint PDF per photo (art. 170.º n.º 5 CE template) -> sign with Chave Móvel Digital (gov.pt app, autenticacao.gov.pt, or the Autenticação.gov desktop app for many files at once) -> one email to the police with all signed PDFs.

Live: https://ruivitorbaltazar.github.io/denuncia-estacionamento/

- Personal data stays in the phone's localStorage ("Os meus dados"). Nothing is uploaded except reverse-geocoding coordinates to OpenStreetMap Nominatim.
- Reads JPEG and HEIC (HEIC converted in the browser with heic2any), with EXIF date and GPS.
- Plate reading (optional, free): Plate Recognizer Snapshot Cloud token in "Os meus dados" (free account: 2,500 lookups/month, 1/second; make/model only if your account has the MMC add-on). The biggest car in the photo is used. Always check it.

## Google Photos (optional, one-time setup)

Google only lets apps open your Google Photos through the Picker API with your own OAuth client ID:

1. Go to https://console.cloud.google.com/ and create a project (e.g. "denuncia").
2. APIs & Services -> Library -> enable **Google Photos Picker API**.
3. APIs & Services -> OAuth consent screen: User type **External**, fill app name and your email, add scope `.../auth/photospicker.mediaitems.readonly`, and add your Google account under **Test users**.
4. APIs & Services -> Credentials -> Create credentials -> **OAuth client ID** -> Web application. Under **Authorized JavaScript origins** add `https://ruivitorbaltazar.github.io`.
5. Copy the Client ID (`...apps.googleusercontent.com`) into the app: "Os meus dados" -> "Google Fotos: OAuth Client ID".

Note: Google Photos removes GPS location from downloaded photos, so the street must be typed (or use "Usar a minha localização atual"). On Android, "Escolher fotos" already shows Google Photos in the system picker, and those files usually keep their location.

## Claude pre-fill (optional, paid API usage)

Paste an Anthropic API key in "Os meus dados" and each photo is sent to Claude Opus 5.5 (vision, structured JSON output) to pre-fill the plate, make, model, infraction and any street/door number visible on signs. Fields you already typed are never overwritten; everything is marked "(confirme)".

- The key stays in the phone's localStorage and is sent only to api.anthropic.com (the official SDK, bundled in `lib/anthropic-sdk.min.js`, with direct browser access enabled). It's your own single-user app, so no server is needed. Set a monthly spend limit on the key in the Claude Console.
- Get a key at https://platform.claude.com/ → API Keys.
- Cost is a few cents per photo (Opus 5.5: $4 / $20 per million input / output tokens).

## Send directly from the app (Gmail API, optional)

Uses the same OAuth Client ID as Google Photos. One-time setup in the same Google Cloud project:

1. APIs & Services → Library → enable **Gmail API**.
2. Google Auth Platform → **Data access** → Add or remove scopes → add `https://www.googleapis.com/auth/gmail.send` → Save. (Your account must still be listed under Audience → Test users.)

The app then shows "Enviar agora pela minha conta Gmail". It asks for confirmation (recipient, Cc, subject, attachments) and sends with the signed PDFs attached. The message appears in Gmail's Sent folder. The app can only send, not read your mail.
