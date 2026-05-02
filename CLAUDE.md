# Rappi Ads Sales Hub — Contexto del proyecto

## Qué es este proyecto
Single Page Application (SPA) para el equipo comercial de Rappi Ads. Muestra el catálogo de productos publicitarios con toda la info necesaria para ventas: value prop, precios por país, cómo activarlo, stakeholders, etc.

## URLs
- **App en producción:** https://rappi-ads-commercial.github.io/sales-playbook-hub/
- **Repo GitHub:** https://github.com/rappi-ads-commercial/sales-playbook-hub
- **Google Sheet (fuente de datos):** https://docs.google.com/spreadsheets/d/e/2PACX-1vR1Ryv-HmqYaAxUfcQbTw5a8jV0t5-rxnYDYlShTTAxc-OoUFzHGL3GwKU16Aoin-zv-tbfmypLrizN/pub?gid=913552276&single=true&output=csv

## Archivos del proyecto
- `index.html` — toda la app (HTML + CSS + JS en un solo archivo)
- `images/` — screenshots de productos para el phone frame. Nombrar como `[id-producto].png`
- `images/README.md` — instrucciones para agregar imágenes
- `rappi_ads_hub_v4.html` — versión original con datos hardcodeados (no tocar)

## Cómo funciona la app
1. Al cargar, hace `fetch` al Google Sheet publicado como CSV vía `corsproxy.io`
2. Parsea el CSV y construye el array `PRODUCTS`
3. Renderiza sidebar, grid de productos y páginas de detalle dinámicamente

## Fuente de datos: Google Sheet
- Los datos viven en el Sheet — cualquier cambio ahí se refleja al recargar la app
- El Sheet tiene una fila de sección (`▌ IDENTIDAD...`) antes de los headers reales — el parser la skipea automáticamente buscando la fila que contiene `producto_nombre`
- Los headers tienen `*` al final — se limpian en el parser
- Separador para campos de lista: pipe `|` (ej: `paso 1 | paso 2 | paso 3`)

## Columnas del CSV y su mapeo
| Columna Sheet | Campo en la app |
|---|---|
| `producto_nombre` | Nombre del producto y base del ID (slugificado) |
| `producto_categoria` | Categoría — se normaliza: "Innovation Products" → "Innovation" |
| `parte_del_funnel` | Etiqueta de funnel en la card |
| `value_prop` | Descripción principal (también usada en hero y app preview) |
| `problema_que_resuelve` | Problema que resuelve |
| `casos_de_uso` | Sección "¿Cómo funciona?" — pasos separados por `\|` |
| `ideal_para` | Cards "Para quién" — items separados por `\|` |
| `no_ideal_para` | Aviso "No ideal para" |
| `combo_recomendado` | Combo recomendado |
| `precio_MX/CO/AR/PE/CL/BR/EC` | Precios por país |
| `modelo_compra` | Modelo de precio (CPM, Fijo diario, etc.) |
| `precio_nota` | Nota al pie de precios |
| `duracion_minima` / `duracion_maxima` | Duración de campaña |
| `requerimientos_cliente` | Lista de requisitos — separados por `\|` |
| `lead_time_dias` | Días de lead time |
| `proceso_activacion` | Pasos de activación — separados por `\|` |
| `canal_aprobacion` | Canal (si empieza con `#` se muestra como Slack) |
| `stakeholder_ops` / `stakeholder_ops_2` | Ops — formato "Nombre — Rol", se extrae solo el nombre |
| `stakeholder_product` | Product — mismo formato |
| `metrica_principal` | Métricas |
| `atribucion` | Tipo de atribución |
| `segmentacion_detalle` | Tags visuales en la sección app preview |
| `imagen_app_url` | Ruta a la imagen del producto (ej: `images/seasonal-header.png`) |
| `notas_adicionales` | Tip comercial (caja naranja en "Para quién") |
| `r4all` | Boolean — `TRUE`/`FALSE` si aplica para portafolio R4All |

## Categorías válidas (para los filtros)
- `Innovation` (en el Sheet puede venir como "Innovation Products")
- `Core Ads`
- `Comms`
- R4All no es categoría sino un flag (`r4all: true`)

## Flujo para hacer cambios de código
```bash
# 1. Editar index.html
# 2. Commit y push
cd "/Users/jorge.mercado/Desktop/Sales Playbook Rappi Ads"
git add index.html
git commit -m "descripción del cambio"
git push
# GitHub Pages se actualiza en ~1 minuto
```

## Perfil del usuario
Jorge trabaja en el equipo comercial de Rappi Ads. No tiene perfil técnico. Prefiere que Claude haga los cambios de código de forma autónoma y solo le pida intervención cuando sea estrictamente necesario (ej: acciones en la UI de GitHub).

## Pendientes conocidos
- **Sección "¿Cómo funciona?"** muestra contenido similar en todos los productos porque `casos_de_uso` tiene use cases genéricos. Solución acordada: agregar columna `como_funciona` al Sheet con pasos específicos por producto, o ajustar el mapeo.
