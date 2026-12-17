# mahya-veri

Data file for the **Mahya** prayer-times app (Android). It contains no code and no personal data.

The app downloads `ay-baslari.json` once a day. This keeps the hijri calendar and religious days in line with the Diyanet calendar without an app update. If there is no internet or the file is invalid, the app uses its built-in table.

## ay-baslari.json

| Field | Meaning |
|---|---|
| `bicim` | File format number. The app only reads formats it knows; it ignores unknown ones. |
| `surum` | Increases by 1 with each data change. |
| `ayBaslari` | `[hicri yıl, ay (1-12), "YYYY-MM-DD" ayın 1. günü, Diyanet listesiyle doğrulandı mı]` |

The app checks the file before using it: consecutive months, each month 29 or 30 days, sensible years.

## Updating (once a year, when Diyanet publishes the new year's religious days calendar)

1. Add the new month starts to the `AY_BASLARI` table in `src/lib/hicri.ts` in the Mahya repo.
2. In the Mahya folder: `node araclar/ay-baslari-yaz.js` (writes this folder's `ay-baslari.json`).
3. Commit and push this folder. Phones pick it up the next day.
