# Imágenes de productos

Esta carpeta contiene los screenshots de la app de Rappi que se muestran en la sección "¿Dónde lo ve el usuario?" de cada producto.

## Cómo nombrar las imágenes

El nombre del archivo debe coincidir con el **ID del producto**, que se deriva automáticamente del nombre del producto en el Google Sheet (minúsculas, sin acentos, espacios reemplazados por guiones).

### Ejemplos

| Producto en el Sheet | Nombre del archivo |
|---|---|
| Seasonal Header | `seasonal-header.png` |
| Floating Video | `floating-video.png` |
| Order Tracker Banners | `order-tracker-banners.png` |
| Product GIFs con Smart Ads | `product-gifs-con-smart-ads.png` |
| Banner to Brand Rooms | `banner-to-brand-rooms.png` |
| Turbo Header | `turbo-header.png` |
| Vertical Banner | `vertical-banner.png` |
| Splash Screen | `splash-screen.png` |
| Sponsored Banners | `sponsored-banners.png` |
| Big Banner Turbo | `big-banner-turbo.png` |
| In App | `in-app.png` |
| Push Notifications | `push-notifications.png` |
| Mailing | `mailing.png` |
| Home Banner | `home-banner.png` |
| Sponsored Products | `sponsored-products.png` |
| Pop Out Corridor in Search | `pop-out-corridor-in-search.png` |

## Cómo vincular la imagen a un producto

En el Google Sheet, en la columna **`imagen_app_url`**, escribe la ruta relativa a la imagen:

```
images/seasonal-header.png
```

El Sales Hub leerá esa ruta y mostrará la imagen en el phone frame de la página del producto.

## Especificaciones recomendadas

- **Formato:** PNG o JPG
- **Dimensiones:** 260 × 480 px (proporción de pantalla de teléfono)
- **Peso máximo:** 500 KB por imagen
- **Fondo:** transparente o blanco

## Si no hay imagen

Si la columna `imagen_app_url` está vacía, el Hub mostrará un placeholder con el texto *"Screenshot próximamente"*. No hace falta agregar nada — simplemente deja la celda en blanco.
