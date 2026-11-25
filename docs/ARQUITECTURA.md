# Arquitectura — Sección de precios (SEPA)

Decisiones tomadas para publicar precios multiproducto del SEPA dentro de
`tuscuentas.com.ar`, monetizado con AdSense y alojado en Cloudflare.

## 1. Dónde vive

**Misma web, sección `/precios/`.** No un dominio nuevo.

Motivos:

- AdSense ya está en revisión con este dominio. Un dominio nuevo arranca de cero
  y vuelve a pasar por revisión.
- El dominio ya tiene antigüedad e indexación.
- Encaja temáticamente: "Tus Cuentas" = economía doméstica. Calculadoras de
  sueldo + precios de la canasta + inflación es un mismo eje editorial.

## 2. Hosting

**Cloudflare Pages**, sitio estático, migrando desde GitHub Pages. El DNS ya
está en Cloudflare, así que el cambio es de origen, no de nameservers.

Se mantiene la filosofía actual del repo: **sin build, sin dependencias en el
runtime**. El HTML se genera en el pipeline y se publica como archivos. Google y
AdSense ven HTML completo; el CDN de Cloudflare sirve millones de visitas sin
coste de cómputo.

Workers + D1 quedan como fase 2, solo si hace falta búsqueda server-side.

## 3. Datos

| Pieza | Uso |
|---|---|
| **HTML estático** | Portada, categorías, fichas de producto |
| **JSON por categoría** | Búsqueda y filtros en cliente, sin backend |
| **R2** | Parquet del histórico y series temporales |
| **D1** | Solo si en fase 2 se necesita consulta dinámica |

## 4. Ingesta

**GitHub Actions + Python + DuckDB.** Corre fuera de Cloudflare.

El dump diario son ~335 MB comprimidos y ~12 millones de filas. Cloudflare no
procesa eso en runtime. Actions lo hace gratis, genera los HTML/JSON y publica
en Pages; el histórico va a R2.

### Flujo diario

```
datos.produccion.gob.ar (ZIP del día)
        │
        ▼
GitHub Actions · cron 17:00 UTC (14:00 ART)
        │
        ├─ DuckDB: normaliza EAN, nombres, precios, promos
        │
   ┌────┴─────┐
   ▼          ▼
  R2       /precios/
parquet    HTML + JSON
histórico  generados
   │          │
   └────┬─────┘
        ▼
Cloudflare Pages (CDN) → visitantes y Googlebot
```

### Por qué el cron a las 17:00 UTC

El dump se publica alrededor de las 16:20 UTC (13:20 ART). Una hora de margen.

## 5. Modelo de datos

Tres capas, para no guardar 12 M filas × 365 días.

| Capa | Tabla | Retención |
|---|---|---|
| Crudo | R2 `raw/AAAA-MM-DD.parquet` | 90 días |
| Producto-día | `precio_producto_dia` (min, mediana, max, n_comercios, n_cadenas) | permanente |
| Agregados | `precio_cadena_semana`, `precio_provincia_dia`, `precio_categoria_dia` | permanente |

El histórico es el activo: el SEPA da el precio de hoy, la serie es tuya.

## 6. Licencia y atribución

- Dataset: **CC BY 4.0**. Sitio: **CC BY 2.5 AR**. Uso comercial permitido.
- Obligatorio: crédito visible y enlace a la licencia en el pie de cada página
  de precios. Sin excepción.
- Las imágenes y marcas de producto son de sus titulares: no se usan fotos de
  comercios.

## 7. Riesgos asumidos

- **Fuente única**: si el SEPA cambia de alcance, el histórico propio amortigua.
- **Calidad**: hay comercios que informan precios erróneos. Reglas de descarte
  por outliers y etiqueta "dato informado por el comercio".
- **Sin stock**: el propio SEPA advierte disponibilidad sujeta a stock. Se
  replica el aviso.
- **Contenido a escala**: nunca generar 70.000 fichas. Solo fichas con demanda
  y contenido propio.
