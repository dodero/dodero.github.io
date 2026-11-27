# Publicación de materiales

Este repositorio publica en `dodero.github.io` HTML y PDF generados desde los repositorios declarados en [`config/repositories.json`](config/repositories.json). Jekyll genera la portada, el layout y el estilo del sitio; los materiales generados se conservan como contenido estático.

Cada entrada permite seleccionar:

* `ref`: rama, tag o commit que se publica;
* `builder`: `marp`, `github-markdown`, `mkdocs`, `asciidoctor` o `custom`;
* `formats`: `html`, `pdf` o ambos;
* `sources`: materiales concretos que deben generarse;
* `publish_source`: publicación opcional del Markdown fuente, desactivada por defecto.
* `enabled`: con `false`, la entrada queda preparada en el catálogo pero los scripts la ignoran y no se publica; por defecto es `true`.

También puede declarar `icon`, `subject`, `degree`, `event`, `year` y `tags`. Los tags se normalizan sin el prefijo `#` en el catálogo y se muestran como `#tag` en las tarjetas; la búsqueda los incluye.

La portada admite filtros por tags en el fragmento de la URL: `/#ieu` filtra por `ieu` y `/#ieu#2026-27` exige simultáneamente los tags `ieu` y `2026-27`. Los tags del fragmento se aplican con lógica AND.

Cada fuente puede declarar `language` (`es`, `en`, etc.) y `group`. Las fuentes
con el mismo `group` se presentan como versiones idiomáticas de una única
tarjeta. El proceso genera además un paquete `*-html.zip` con el HTML y todas
sus dependencias locales; el PDF no se incluye en ese paquete.

Los materiales Marp pueden declarar `theme` con la ruta, dentro del repositorio fuente, de un tema CSS propio.

Para un material asociado a un evento en lugar de una asignatura se puede usar, por ejemplo, `event: "Cursos de verano de la UCA"`, `year: "2026"` y omitir `subject` y `degree`.

El workflow `.github/workflows/publish.yml` permite publicar todos los repositorios o seleccionar uno y sobrescribir su rama mediante `workflow_dispatch`. También acepta `repository_dispatch` con `repository` y `ref` en el payload.

Las publicaciones selectivas son incrementales: se recupera el último artefacto de Pages y solo se regeneran los materiales del repositorio seleccionado; el resto del catálogo y sus ficheros permanecen intactos. El artefacto se conserva 90 días. Si no existe un artefacto anterior disponible, la ejecución selectiva realiza automáticamente una generación completa.

Para que un repositorio fuente dispare la publicación al hacer push, puede incluir un workflow como este (requiere un secreto `SITE_DISPATCH_TOKEN` con permiso de escritura sobre `dodero/dodero.github.io`):

```yaml
name: Notify dodero.github.io

on:
  push:
    branches: [changes-2026]

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - name: Request publication
        env:
          GH_TOKEN: ${{ secrets.SITE_DISPATCH_TOKEN }}
        run: |
          gh api repos/dodero/dodero.github.io/dispatches \
            --method POST \
            -f event_type=publish-material \
            -f 'client_payload[repository]=${{ github.repository }}' \
            -f 'client_payload[ref]=${{ github.ref_name }}'
```

El payload debe incluir siempre `client_payload.repository` con el formato `owner/repositorio`; `client_payload.ref` es opcional y, si se omite, se usa la rama definida en `config/repositories.json`.

Los repositorios privados necesitan un secreto `PUBLISH_TOKEN` con permiso de lectura únicamente sobre los repositorios fuente seleccionados. Una entrada puede declarar `token_env` para usar otro secreto, por ejemplo `DODERO_PUBLISH_TOKEN` para repositorios del usuario `dodero`. Todo material copiado a GitHub Pages es público.

Los repositorios que almacenan en Git LFS ficheros no necesarios para la publicación pueden declarar `lfs: false`. El checkout conservará sus punteros LFS sin descargar los objetos grandes, evitando exigir permisos LFS al token de publicación.

Para ejecuciones locales, copia [`config/local-secrets.example.json`](config/local-secrets.example.json) a `config/local-secrets.json` y sustituye los valores. `config/local-secrets.json`, `.secrets/` y los ficheros `.env` están ignorados por Git. En GitHub Actions los secretos deben seguir configurándose en `Settings → Secrets and variables → Actions`; un fichero local no existe en el runner remoto.

Los secretos locales se cargan con `--secrets-file` o, por defecto, desde `config/local-secrets.json` y `.secrets/publish.json`. No se copian a `dist` ni a `_site`.

El HTML se sanitiza antes de publicarse: se eliminan todos los comentarios HTML y, por defecto, las notas del presentador Marp. Una ficha puede activar `"publish_speaker_notes": true` para conservarlas en su HTML; si se omite el campo o se establece en `false`, se eliminan como hasta ahora. La ejecución falla si queda algún comentario HTML.

Los builders JavaScript utilizan `pnpm`; el workflow no usa `npm`.

IEU tiene dos entradas: `ieu` para los apuntes completos y `ieu-clase` para un
único deck Reveal.js que reúne la presentación y los tres temas en cuatro
sesiones. Ambas publican HTML y PDF, con metadatos del curso 2026-27.
Seleccionar `ieu` o `dodero/ieu` publica ambas entradas. El deck conserva los
recursos locales, las lecturas previas y los enlaces a los apuntes completos.

En el builder `custom`, `commands.prepare` es opcional y se ejecuta antes de los
comandos de formato de cada fuente. Puede generar conjuntamente HTML y PDF
para que `commands.html` y `commands.pdf` solo exporten sus resultados. Los
comandos admiten `{source}`, `{html}`, `{pdf}`, `{out_dir}`, `{repo}` y `{site}`;
este último apunta a la raíz del repositorio publicador.

`github-markdown` convierte Markdown con sintaxis GitHub mediante `marked`, genera el HTML con un estilo documental sencillo y utiliza Chrome para imprimir el PDF.

El builder `mkdocs` genera el sitio HTML completo. Cuando se solicita PDF, imprime todas las páginas de contenido generadas por MkDocs y las combina en un único PDF plano, con marcadores por página. Sus dependencias Python se declaran en `dependencies`; `exclude_docs` permite omitir documentos concretos del HTML, el buscador y el PDF.

El builder `asciidoctor` genera HTML con `asciidoctor` y PDF con `asciidoctor-pdf`. Solo procesa los documentos enumerados en `sources`; los recursos locales referenciados por el HTML se copian junto al material publicado.

El workflow ejecuta `bundle exec jekyll build` después de generar el catálogo y los materiales, y publica el directorio `_site` en GitHub Pages.

## Prueba local

```bash
python3 scripts/checkout_sources.py --repository uca-gii/gii-dss --ref changes-2026
python3 scripts/publish.py --repository uca-gii/gii-dss --ref changes-2026 --browser-path "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
```

Para añadir más materiales solo hay que ampliar `sources` en la configuración. Los adaptadores de MKDocs y Asciidoctor permiten declarar sus comandos específicos cuando el repositorio no usa una convención estándar.
