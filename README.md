# Entrega: Blog Jekyll - Fase I

## Estructura del proyecto

La carpeta `docs/` es la fuente del sitio Jekyll y coincide con la carpeta que debe seleccionarse en GitHub Pages.

- `docs/_config.yml`: configuración de Jekyll.
- `docs/gestoresContenido/cms.md` y `docs/gestoresContenido/ssg.md`: actividades Markdown previas.
- `docs/assets/images/`: imágenes usadas en ambos documentos.
- `docs/assets/main.scss`: estilos del tema Minima.
- `docs/index.markdown`: página de inicio.
- `Gemfile` y `Gemfile.lock`: dependencias Ruby para trabajar localmente.

Las imágenes se insertan con Liquid y `relative_url`, por ejemplo:

```liquid
![Gráfico CMS]({{ 'docs\assets\images\cuota_cms.png' | relative_url }})
```

## Ejecutar en Windows (PowerShell integrado de VS Code)

Desde la carpeta raíz del proyecto:

```powershell
bundle install
bundle exec jekyll clean --source docs
bundle exec jekyll build --source docs
bundle exec jekyll serve --source docs
```

Abre la dirección local que indique Jekyll. Al usar `baseurl`, puede incluir `/blog_Victor_IAW/`.

## Publicación en GitHub Pages

En el repositorio, abre **Settings → Pages** y configura **Deploy from a branch**, rama `main` y carpeta `/docs`. Guarda y espera a que termine el despliegue en Actions. Mantén en `docs/_config.yml` el `baseurl` igual al nombre real del repositorio.

## Comprobaciones antes de entregar

- Ejecutar `bundle exec jekyll build --source docs` sin errores.
- Abrir las páginas `/cms/` y `/ssg/`.
- Comprobar las tres imágenes en cada vista donde se usan.
- Comprobar enlaces internos y externos.
- Verificar la publicación HTTPS desde otro equipo o red.

## Entregas que requieren acciones reales adicionales

La actividad de coevaluación mediante Pull Request requiere trabajar con el compañero asignado (Jacinto Rodríguez según la tabla del PDF), disponer de permisos de colaboración, realizar la revisión, responder comentarios, corregir en la misma rama y fusionar la PR. No se inventan enlaces, comentarios, notas ni commits de coevaluación dentro de este ZIP.

La actividad Markdown también pide dos capturas JPG de la vista previa de `cms.md` y `ssg.md` en GitHub. Deben tomarse desde GitHub después de publicar este proyecto; no se sustituyen por capturas simuladas.
