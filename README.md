# euclid-dr1-exploracion

Exploración del **Data Release 1 (DR1-Foundation)** del telescopio espacial **Euclid** de la ESA, centrada en **lentes gravitacionales fuertes, agujeros negros, materia oscura y energía oscura**.

Proyecto paralelo e independiente de [gw-learning](https://github.com/guadalopensource/gw-learning).

## Datos

- DR1-Foundation (12 nov 2026): ~10.000 imágenes, catálogos con 900M+ galaxias y ~15.000 candidatos a lente fuerte, 1.900 deg².
- Acceso gratuito vía [ESA Datalabs](https://euclid.dataspace.esa.int/data-analysis/datalabs) (32 GB RAM, 2 cores, 100 GB, datos DR1 montados).
- Tutoriales: [IRSA/Caltech](https://caltech-ipac.github.io/irsa-tutorials/euclid-cloud-access/) · [COSMOS ESA](https://www.cosmos.esa.int/en/web/euclid/dr1-tutorials)

## Fases del MVP (~4-6 meses, ~6 h/semana)

1. **Fase 1**: acceso a Datalabs, catálogo MER de un Deep Field pequeño, exploración con pandas.
2. **Fase 2**: primer modelo simple (scikit-learn) sobre el catálogo para puntuar probabilidad de lente fuerte.
3. **Fase 3**: cutouts VIS + CNN sencilla en Colab/Kaggle (GPU gratis).
4. **Producto**: catálogo propio + mosaico de mejores candidatos + página "about"; objetivo ESA BIC / Φ-lab.

## Coste

- Fases 1-2: **0 €** (Datalabs gratis; el servidor Hetzner existente solo aloja la demo, sin coste extra).
- Fase 3: 0 € en Colab/Kaggle; GPU dedicado en Hetzner (gama GEX) solo si hiciera falta.

## Licencia

Código MIT, datos según licencia ESA / Euclid Consortium.
