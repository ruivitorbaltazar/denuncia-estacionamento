# Denúncia de Estacionamento (web app)

Static phone web app: photo -> auto-filled complaint PDF (template art. 170.º n.º 5 CE) -> sign with Chave Móvel Digital (gov.pt app or autenticacao.gov.pt) -> email to police.

- Personal data is stored only in the phone's localStorage ("Os meus dados").
- Host the folder on any HTTPS static host (GitHub Pages, Netlify, Cloudflare Pages). HTTPS is required for GPS and the share sheet.
- Uses OpenStreetMap Nominatim for street lookup and Tesseract.js (loaded from jsDelivr on demand) for best-effort plate reading.
