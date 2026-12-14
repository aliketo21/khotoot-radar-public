# khotoot-radar-public — PUBLIC

Public face of **KHOTOOT // RADAR**: approved dashboard, visualisations, charts, maps, reports and publishable datasets of the Khotoot institution.
الواجهة العامة لرادار خطوط: لوحة البيانات والرسوم والخرائط والتقارير والبيانات المعتمدة للنشر.

Everything here has passed the publication gate in the private core repository (licence, classification, personal-data and secret checks) and was merged by a human reviewer.

## Layout
```
site/          static dashboard (GitHub Pages: not enabled yet)
datasets/      approved datasets, each with <name>.provenance.json
charts/  maps/  reports/
methodology/   how each dataset was collected and processed
ATTRIBUTION.md sources and their licences
DATA-LICENSE.md
```

## Licences
- Site code: MIT (`LICENSE`).
- Khotoot-original data and content: CC BY 4.0 (`DATA-LICENSE.md`).
- Third-party data: its own licence, listed per dataset in `ATTRIBUTION.md`.
