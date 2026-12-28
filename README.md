# Audio Gear

<img src="./icon-192.png" alt="Audio Gear ikonica" width="96" />

**[Pokreni Audio Gear](https://by-frontier.github.io/audio-gear/)**

*(Ako repozitorijum na GitHub-u nazoveš drugačije, samo zameni `audio-gear` u linku iznad.)*

## O aplikaciji
**Audio Gear** je samostalna PWA muzička aplikacija koja radi i oflajn, napravljena za čist zvuk i jednostavno korišćenje na telefonu.

- **Hi-Fi Web Audio**: stabilan `playback` bafer, anti-clipping limiter (`-1.5 dB`), očuvanje visine tona pri promeni brzine (`0.75×`–`1.5×`), 3-pojasni EQ i dugme **`Pure (0)`** za referentan zvuk bez bojenja.
- **5 finiša u `2D` i `3D` modu**: Mesing / Hrom, Bakar / Titan, M-93 Maskirna / SMB, Čelik Plava / Srebro i Cigla & Pesak.
- **Pametna pokretna traka**: prikazuje `Naziv pesme — Izvođač`, a za YouTube i Spotify linkove automatski preuzima stvarni naziv (oEmbed).
- **Onlajn tab**: podrška za YouTube, Spotify i direktne audio linkove (`.mp3`, `.wav`, `.ogg`, `.m4a`, `.flac`, `.aac`), sa dugmetom **`Skloni`** ispod prikaza.
- **Trajno čuvanje**: ubačene pesme ostaju u telefonu (`IndexedDB`), a podešavanja u memoriji pregledača (`localStorage`).

## Kontrole na šrafovima
- **Gornji desni šraf** — otvara **MENI** (`Lista`, `Onlajn`, `Opcije`)
- **Donji levi šraf** — prebacuje **`2D` / `3D`** mod
- **Donji desni šraf** — menja **finiš (1–5)**

## Kako instalirati na telefon (GitHub Pages)
1. Otpakuj `audio_gear.zip` i otpremi sve fajlove direktno u glavni folder repozitorijuma (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`).
2. Otvori **Settings → Pages** → pod **Branch** izaberi **`main`** i **`/ (root)`** → **Save**.
3. Otvori [https://by-frontier.github.io/audio-gear/](https://by-frontier.github.io/audio-gear/) na telefonu:
   - **Android (Chrome)**: meni (`⋮`) → **Instaliraj aplikaciju** *(ili **Dodaj na početni ekran**)*
   - **iPhone (Safari)**: **Share** → **Add to Home Screen**

Ažuriranje: zameni fajlove na GitHub-u — nova verzija se automatski učitava (`sw.js` keš: `audio-gear-pwa-v13`).
