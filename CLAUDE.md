# Szia – Gustavs ungerska glosapp

Statisk app i en fil: `index.html`, publicerad med GitHub Pages från `main`. Användaren är Gustav, som lär sig ungerska från svenska. Svara på svenska.

## Ordlistan
Orden ligger i `RAW` i `index.html`. Varje kategori har formen `nyckel:["Svenskt namn","Ungerskt namn", "sv=hu=nivå;sv=hu=nivå;…"]`.
- Nivå 1–3 (1 = grundord, 3 = svårare). Appen öppnar nya ord upp till användarens nivå.
- Ett ords id är `kategori:svenska`. Byter du det svenska ordet tappas framstegen för just det ordet, så rätta hellre bara det ungerska.
- Tecknen `=` och `;` får inte förekomma i orden.
- Kontrollera ungerskan noga (accenter: á é í ó ö ő ú ü ű).
- För en ny kategori lägger du till en post i `RAW`. Resten byggs automatiskt.

## Framstegen
Appen synkar till `progress.json` i användarens privata data-repo, t.ex. `Hagstrom93/gustavs-ungerska-data`, via GitHub API med en token som bara finns i webbläsaren. Format:
- `p`: per ord-id `{c: antal rätt, w: antal fel, b: låda 0–6, d: nästa repetition (ms), h: senaste 8 svaren som "1"/"0", f: först sedd, t: senast besvarad}`
- `days`: per datum `{a: svar, c: rätt, r: rundor, s: sekunder}`
- `recent`: senaste 40 svaren, `rounds`, `best: {endless, timed, run}`, `saved`
- Status: "kan" = låda ≥ 4, "svår" = minst 40 % fel eller de två senaste svaren fel, annars "lär mig". Ord som saknas i `p` är osedda.

## Analys på begäran
Läs `progress.json`. Sammanfatta nivå, träffsäkerhet över tid, starka och svaga kategorier och de svåraste orden, med mönster som förväxlingar och accenter. Föreslå sedan konkreta ändringar, t.ex. nya ord på rätt nivå eller ändrade nivåer, och gör dem bara när Gustav säger till.
