# Rakennus Curone – Materiaalilaskuri

## Tiedostot
- `index.html` – appin pääsivu (ei muokata)
- `data.json` – **TÄMÄ on ainoa tiedosto jota muokkaat**
- `netlify.toml` – Netlify-asetukset (ei muokata)

---

## KÄYTTÖÖNOTTO (kerran, ~15 min)

### Vaihe 1 – GitHub-repositorio
1. Mene github.com → kirjaudu sisään
2. Klikkaa vihreää "New"-painiketta (ylävasemmalla)
3. Repository name: `curone-laskuri`
4. Visibility: **Private**
5. Klikkaa "Create repository"
6. Klikkaa "uploading an existing file"
7. Vedä kaikki 3 tiedostoa (index.html, data.json, netlify.toml) sivulle
8. Klikkaa "Commit changes"

### Vaihe 2 – Netlify
1. Mene netlify.com → "Sign up" → valitse "GitHub"
2. Klikkaa "Add new site" → "Import an existing project"
3. Valitse GitHub → valitse `curone-laskuri`
4. Build settings: jätä kaikki tyhjäksi
5. Klikkaa "Deploy site"
6. 30 sekunnin kuluttua appi on osoitteessa: `https://[nimi].netlify.app`

### Vaihe 3 – Oma domain (valinnainen)
Netlify-asetuksissa: Domain settings → Add custom domain → `laskuri.rakennuscurone.fi`

---

## PÄIVITTÄMINEN (näin lisäät tuotteen tai muutat lukua)

### data.json rakenne
Jokainen laskuri on `calculators`-listassa. Rakenne:

```json
{
  "id": "uniikki_id",
  "name": "Näkyvä nimi",
  "icon": "🔵",
  "description": "Lyhyt kuvaus",
  "inputs": [...],
  "materials": [...]
}
```

### Materiaalirivin rakenne
```json
{
  "name": "Tuotteen nimi",
  "formula": "kaikki_hukalla * 1.5",
  "unit": "kg",
  "pack": 15,
  "pack_unit": "kg ämpäri"
}
```

### Käytettävissä olevat muuttujat kaavoissa
| Muuttuja | Selite |
|---|---|
| `lattia_hukalla` | Lattiapinta-ala × hukkakerroin |
| `seinat_hukalla` | Seinäpinta-ala × hukkakerroin |
| `kaikki_hukalla` | Lattia + seinät × hukkakerroin |
| `nauha_yht` | Vahvikenauha yhteensä (jm) |
| `silikon_jm` | Silikonin tarve (jm) |
| `kaivot` | Kaivojen lukumäärä |
| `suihkut` | Suihkujen lukumäärä |
| `kulmat` | Seinäkulmien lukumäärä |
| `piiri` | Seinäpiiri (jm) |

Kaavassa voi käyttää myös suoraan input-kentän id:tä, esim. `syvyys * leveys`.

### Esimerkki: uuden materiaalin lisääminen Ardex-listaan
Avaa data.json, etsi `"id": "ardex"`, etsi `"materials": [...]` ja lisää rivi:
```json
{"name": "Uusi tuote", "formula": "kaikki_hukalla * 2.5", "unit": "kg", "pack": 25, "pack_unit": "kg säkki"}
```

### Päivitys GitHubiin
1. Mene github.com → `curone-laskuri` → `data.json`
2. Klikkaa kynäikoni (Edit)
3. Tee muutos
4. Klikkaa "Commit changes"
5. Netlify päivittää automaattisesti ~30 sekunnissa

---

## KOTINÄYTÖLLE LISÄÄMINEN (työntekijöille)

### iPhone
1. Avaa Safari → kirjoita appin osoite
2. Klikkaa jakopainike (neliö nuolella)
3. Valitse "Lisää Koti-valikkoon"
4. Nimi: "Curone Laskuri"

### Android
1. Avaa Chrome → kirjoita appin osoite
2. Klikkaa ⋮ (kolme pistettä)
3. Valitse "Lisää aloitusnäyttöön"
