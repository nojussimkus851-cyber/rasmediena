# Rasmediena — svetainė (statinė versija, paruošta Vercel)

## Kaip įkelti į Vercel (be Git, be build proceso)

1. Eikite į https://vercel.com ir prisijunkite (per GitHub, GitLab arba el. paštą).
2. Paspauskite "Add New…" → "Project".
3. Pasirinkite galimybę įkelti be Git repo (nuvilkite šį aplanką arba jo ZIP
   turinį į įkėlimo langą).
4. Vercel automatiškai atpažins `index.html` kaip statinį puslapį —
   papildomų nustatymų nereikia (Build Command / Output Directory palikite
   tuščius).
5. Po įkėlimo gausite nuorodą tipo `jusu-projektas.vercel.app`. Vėliau
   galite prijungti savo domeną per Project Settings → Domains.

Alternatyva: nuvilkite šį aplanką į https://app.netlify.com/drop — dar
paprasčiau, be jokios paskyros kūrimo proceso.

## Ką reikėtų pakeisti prieš publikuojant

- Nuotraukos šiuo metu yra Unsplash placeholder'iai — pakeiskite jas
  tikromis jūsų darbų nuotraukomis (įkelkite failus į šį aplanką ir
  pakeiskite `src="..."` nuorodas `index.html` faile).
- Kontaktų forma atidaro naudotojo pašto programą su iš anksto užpildyta
  žinute (mailto:) — jei norite, kad žinutės būtų siunčiamos tiesiogiai be
  vartotojo pašto programos, reikės atskiro backend sprendimo (pvz.,
  Formspree).
- Google Maps nuoroda `kontaktai` sekcijoje naudoja bendrą paiešką pagal
  adresą — galite pakeisti į tikslų Place ID.

Visas turinys ir stiliai yra viename faile `index.html` — jį galima
redaguoti bet kuriuo teksto redaktoriumi arba paprašyti Claude atnaujinti.
