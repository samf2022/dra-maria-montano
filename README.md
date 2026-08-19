# Landing — Dra. María Montaño

Ginecología y Obstetricia en Carúpano, estado Sucre.
Publicada en <https://samf2022.github.io/dra-maria-montano/>.

`index.html` es un bundle autocontenido: fuentes, foto e iconos van embebidos, así que
la página no hace ni una petición externa al cargar (salvo el favicon, ver Pendiente
técnico). No hay build ni dependencias.

Versión actual: **v2** (rediseño, desplegada 2026-08-19). Ya trae foto real de la
doctora en el hero.

## Antes de promocionarla

- [x] **Número de WhatsApp** — configurado en el `default` de la prop `whatsapp`
      (`data-props` del `<script type="text/x-dc">`) y en el fallback de `wa()`:
      `584121835192`. Los 10 CTA verificados en producción.
- [ ] **Testimonios** — a diferencia de v1, la sección de testimonios SÍ se renderiza en
      producción pero con placeholders sin reemplazar: `[[Testimonio 1 — sustituir:
      ...]]`, `[[María G.]]`, etc. Reemplazar el contenido o volver a ocultar la sección
      hasta tener testimonios reales y autorizados — ahora mismo es texto de relleno
      visible al público.
- [ ] Precios reales (el copy dice "Consulta el precio por WhatsApp" en las tarjetas de
      servicio, sin cifras)
- [ ] Horario real y teléfono para el JSON-LD
- [ ] Al comprar dominio propio: descomentar `canonical`, `og:url` y `og:image` si siguen
      comentados en **los dos** `<head>` (el exterior es el único que leen los scrapers
      de WhatsApp)

## Pendiente técnico

- [ ] `/favicon.ico` da 404 en consola (ruido menor, no bloquea nada)

## Cómo editar

La página real vive como string JSON de una sola línea dentro de
`<script type="__bundler/template">`. No se edita a mano:

1. Localizar la línea que empieza por `"<!DOCTYPE` (nunca por índice fijo).
2. `html = json.loads(linea)` y editar el HTML decodificado.
3. Reempaquetar con `json.dumps(html, ensure_ascii=False).replace('</', '<\\/')` — el
   escape de `</` es obligatorio o un `</script>` del contenido rompe el archivo.
4. Verificar el roundtrip antes de escribir.

El `<head>` exterior (HTML plano) sí es editable directo, y es el que ven los scrapers:
mantener su SEO sincronizado con el `<head>` interior del template.
