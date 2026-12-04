# Suorituskyky

## Mittausolosuhteet

- Selain: Edge InPrivate-tilassa (Chromium 158)
- Network-paneeli: Disable cache päällä, ei kuristusta
- Lighthouse 13.5.0: Navigation-tila, Mobile, vain Performance-kategoria
  (emuloitu Moto G Power, Slow 4G -kuristus)
- Lighthouse ajettiin kolme kertaa, ja taulukossa on mediaani.
- Mitattu julkaistusta osoitteesta https://ville-hipp.github.io/web-kurssi/

## Etusivu (index.html)

|  | Ennen (4.12.2026) | Jälkeen |
|---|---|---|
| Siirretty | 1,3 Mt | |
| Pyynnöt | 3 | |
| Logo | 1,3 Mt (PNG, 1536 × 1024 px) | |
| Lighthouse perf. (mediaani) | 100 | |
| LCP (mediaani) | 0,8 s | |

### Yksittäiset Lighthouse-ajot

| Ajo | Ennen: perf. | Ennen: LCP | Jälkeen: perf. | Jälkeen: LCP |
|---|---|---|---|---|
| 1 | 77 | 7,1 s | | |
| 2 | 100 | 0,8 s | | |
| 3 | 100 | 0,8 s | | |

Ennen-mittauksessa LCP-elementti oli etusivun ensimmäinen tekstikappale.

## Mitä muutin

- Logo 1536 × 1024 px PNG (1,3 Mt) → 320 × 213 px WebP. Logo näytetään
  160 px levyisenä, joten 320 px riittää myös tarkoille näytöille.
- Logon width- ja height-attribuutit 320 × 200 → 320 × 213, jotta ne
  vastaavat kuvan todellista kuvasuhdetta.
- Laiskaa latausta ei lisätty: sivuston ainoa kuva on logo ensimmäisessä
  näkymässä.

## Mikä teki suurimman eron

(Täydennetään jälkeen-mittauksen perusteella.)
