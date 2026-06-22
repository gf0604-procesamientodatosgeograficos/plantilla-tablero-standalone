# {{TÍTULO DEL TABLERO}}

[![{{TÍTULO DEL TABLERO}}](img/portada.png)](https://gf0604-procesamientodatosgeograficos.github.io/{{REPO}}/)

> 🔗 **[Ver el tablero en vivo](https://gf0604-procesamientodatosgeograficos.github.io/{{REPO}}/)**

{{Descripción breve del tablero: qué muestra, con qué datos y de qué fuentes.}}

Es un ejemplo del libro del curso **GF-0604 Procesamiento de datos geográficos**
(Escuela de Geografía, Universidad de Costa Rica).

## Desarrollo

```sh
# Renderizar el tablero
quarto render

# Vista previa
quarto preview
```

El render local genera la salida en `docs/` (no se versiona).

## Publicación

La publicación en GitHub Pages es **automática**: al hacer *push* de cambios en `index.qmd`
a la rama `main`, un flujo de trabajo de [GitHub Actions](.github/workflows/publicar.yml)
renderiza el tablero con Quarto y lo despliega. No es necesario renderizar localmente ni
versionar la carpeta `docs/`.
