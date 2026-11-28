# Rapid 2 · web de proposta

Web d'una pàgina en català (`/`) i castellà (`/es/`), feta el 28/11/2026 per ensenyar-la al negoci. Publicada amb GitHub Pages: https://webnovadigitalstudio-rgb.github.io/rapid2-web/

## Dades del negoci
Carrer de la Riera Blanca, 15–17, 08028. Tel. taller 93 449 25 36, mòbil 676 34 54 18 (Google Maps). Facebook rapid2sabater. 4,5 a Google.

## D'on surt cada cosa
- Serveis i horari: anunci a AiYellow (sabater oficial FC Barcelona, reparació de calçat, duplicat de claus i comandaments, serralleria a domicili, fotocòpies, impressions, fax; dl–dv 9–14 i 16:30–20:30)
- Google Maps: dissabte tancat (AiYellow deia dissabte 9:30–14:00)
- Foto: claus i comandaments, de Google Maps
- Transport (metro, bus i Bicing): parades d'OpenStreetMap; els minuts a peu són aproximats (80 m per minut)

No s'ha inventat res: ni preus, ni horaris, ni opinions. El que falta surt a la web com a espai pendent o amb un enllaç per trucar.

## Pendent de confirmar amb el client
- [ ] Que el mòbil 676 34 54 18 tingui WhatsApp (el formulari «Ho podem copiar?» hi envia el missatge)
- [ ] Horari de dissabte
- [ ] Quins tipus de claus i comandaments copien exactament
- [ ] Si es pot dir «Sabater oficial del FC Barcelona» (marca registrada)
- [ ] Fotos del taller
- [ ] Avís legal i privacitat
- [ ] Els consells (claus, comandaments i sabates) són informació general

## Com editar-la
- El text és a `src/pagina.html`, amb les dues llengües juntes: `[[text en català||texto en castellano]]`.
- Després d'editar: `python build.py` genera `index.html` (català) i `es/index.html` (castellà).
- Commit + push a `main` i GitHub Pages la torna a publicar sola en un minut.
- `assets/base.css` i `assets/base.js` són la base comuna (menú, horari amb «obert ara», galeria, formularis).
- Té `noindex` fins que el client l'aprovi: treure `<meta name="robots" content="noindex">` de `src/pagina.html`.
