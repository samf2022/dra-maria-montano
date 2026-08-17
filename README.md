# Landing — Dra. María Montaño

Ginecología y Obstetricia en Carúpano, estado Sucre.
Publicada en <https://samf2022.github.io/dra-maria-montano/>.

`index.html` es un bundle autocontenido: fuentes, foto e iconos van embebidos, así que
la página no hace ni una petición externa al cargar. No hay build ni dependencias.

## Antes de promocionarla

- [ ] **Número de WhatsApp** — sin él, los CTA caen al perfil de Instagram como red de
      seguridad (y avisan por consola). Se configura en un solo sitio: `NUMERO_WHATSAPP`
      dentro de la clase del componente, formato `58` + celular sin el 0 inicial.
- [ ] Horario real (hoy usa `Lun–Vie 8:00am–4:00pm` por defecto)
- [ ] Precios (`PRECIOS` + `mostrarPrecios`)
- [ ] Foto del consultorio
- [ ] Testimonios reales y autorizados (`TESTIMONIOS` + `mostrarTestimonios`); la sección
      no se renderiza mientras esté vacía
- [ ] Años de ejercicio (`anosExperiencia`) y teléfono para el JSON-LD
- [ ] Al comprar dominio propio: descomentar `canonical`, `og:url` y `og:image` en **los
      dos** `<head>` (el exterior es el único que leen los scrapers de WhatsApp)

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
