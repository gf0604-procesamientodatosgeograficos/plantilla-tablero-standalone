# Plantilla: tablero standalone con publicación automática en GitHub Pages

Esqueleto reutilizable para sacar un tablero de control de Quarto a su propio
repositorio en la organización y publicarlo en GitHub Pages, renderizado
automáticamente por GitHub Actions (sin render manual ni versionar `docs/`).

## Contenido de la plantilla

| Archivo | Para qué |
|---|---|
| `.github/workflows/publicar.yml` | Renderiza con Quarto en `rocker/geospatial` y despliega a Pages |
| `_quarto.yml` | Proyecto Quarto con salida en `docs/` |
| `.gitignore` | Ignora artefactos de R/Quarto y `docs/` |
| `README.plantilla.md` | Plantilla del README del repo nuevo (renombrar a `README.md`) |

## Pasos para crear un repo nuevo

> Reemplace `NOMBRE` por el nombre del tablero. El nombre del repo lleva el
> prefijo del ciclo lectivo, p. ej. `2026-i-NOMBRE`.

```sh
ORG=gf0604-procesamientodatosgeograficos
REPO=2026-i-NOMBRE
BASE=/home/mfvargas/gf0604-procesamientodatosgeograficos/2026-i/git

# 1. Crear el proyecto local a partir de la plantilla
cp -r "$BASE/plantilla-tablero-standalone" "$BASE/$REPO"
cd "$BASE/$REPO"
mv README.plantilla.md README.md

# 2. Colocar el tablero como index.qmd (desde el libro u otro origen)
cp /ruta/al/tablero.qmd index.qmd
#    - Ajustar en index.qmd el nav-button de GitHub para que apunte a:
#      https://github.com/$ORG/$REPO/blob/main/index.qmd
#    - Editar README.md (título, descripción y URLs, sustituyendo {{...}})
#    - Si el tablero usa paquetes que NO están en rocker/geospatial,
#      agregarlos a la lista del paso "Instalar paquetes de R faltantes"
#      en .github/workflows/publicar.yml (la imagen ya trae tidyverse, sf,
#      tmap, leaflet, plotly, DT, ggplot2; falta, por ejemplo, leaflet.extras).

# 3. Agregar una portada al README: captura del tablero recortada
#    (solo el contenido, sin navegador ni dock) en img/portada.png.

# 4. Commit inicial
git init -b main
git add -A
git commit -m "Crear el tablero NOMBRE como proyecto independiente"

# 5. Crear el repositorio en la organización y hacer push
gh repo create "$ORG/$REPO" --public --source=. --remote=origin --push \
  --description "DESCRIPCIÓN DEL TABLERO"

# 6. Activar GitHub Pages en modo "GitHub Actions"
gh api --method POST "repos/$ORG/$REPO/pages" -f "build_type=workflow"
#    Si Pages ya existía, usar en su lugar:
#    gh api --method PUT "repos/$ORG/$REPO/pages" -f "build_type=workflow"

# 7. Verificar el primer run (el push del paso 5 ya lo disparó)
gh run watch "$(gh run list --repo "$ORG/$REPO" --limit 1 --json databaseId -q '.[0].databaseId')" \
  --repo "$ORG/$REPO" --exit-status

# 8. Abrir el sitio publicado
echo "https://$ORG.github.io/$REPO/"
```

## Notas y aprendizajes

- **Quarto ya viene en `rocker/geospatial`.** Por eso el workflow NO usa
  `quarto-actions/setup` (ese paso fallaba en el contenedor por falta de `jq`).
- **Datos:** pueden cargarse en tiempo de ejecución desde las URLs `/raw/` del
  repo del libro [`2026-i`](https://github.com/gf0604-procesamientodatosgeograficos/2026-i)
  (sin duplicar) o incluirse en el propio repo para que sea autocontenido.
- **`docs/` no se versiona:** lo genera el workflow y se publica como artefacto.
  El render local a `docs/` sirve solo para vista previa.
- **El filtro `paths`** del workflow hace que cambios en README/imágenes NO
  disparen un render; solo lo hacen cambios en `index.qmd`, `_quarto.yml` o el
  propio workflow (además del disparo manual con *Run workflow*).

Referencia: el primer repo creado con esta plantilla es
[`2026-i-tablero-riqueza-felidos`](https://github.com/gf0604-procesamientodatosgeograficos/2026-i-tablero-riqueza-felidos).
