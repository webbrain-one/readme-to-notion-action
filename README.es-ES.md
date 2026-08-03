

# Acción de Readme a Notion
![](https://github.com/agonzalezl/test-github-actions/actions/workflows/main.yml/badge.svg)

Esta acción sube el contenido de un archivo Markdown proporcionado (por ejemplo, un archivo Readme) a una página de Notion.

# Entradas

##### `notion-token` (**Obligatorio**)
Token de integración de Notion. Accede [aquí](https://www.notion.so/my-integrations) para obtener tu propio token. No olvides darle a tu token [acceso a la página.](https://github.com/agonzalezl/test-github-actions#give-your-notion-integration-token-access-to-your-page)

##### `notion-page-id` (**Obligatorio**)
ID de la página de Notion que será editada. Este ID es parte de la URL de la página (`notion.so/blah-blah-blah-<page_id>`)

##### `file-path` (**Obligatorio**)
Ruta al archivo Markdown

##### `static-top-text` (**Opcional**)
Contenido estático añadido antes del contenido Markdown

##### `static-bottom-text` (**Opcional**)
Contenido estático añadido después del contenido Markdown


# Ejemplo de uso
Configura en la configuración de tu repositorio de GitHub Settings > Secrets (Actions) un secreto `NOTION_TOKEN` con tu Token de Integración de Notion y `NOTION_PAGE_ID` con el ID de tu página de Notion. No olvides darle a tu token [acceso a la página.](https://github.com/agonzalezl/test-github-actions#give-your-notion-integration-token-access-to-your-page).

Crea el archivo `.github/workflows/main.yml` con el siguiente contenido:
```yml
name: Main Workflow

on:
  workflow_dispatch: # Allow manual trigger
  push:
    branches:
      - 'master'
    paths:
      - './README.md'

jobs:
  hello_world_job:
    runs-on: ubuntu-latest
    name: Checkout and upload Readme to Notion
    steps:
      - name: checkout
        uses: "actions/checkout@2541b1294d2704b0964813337f33b291d3f8596b"
      - name: Upload to Notion
        uses: agonzalezl/readme-to-notion-action@88b6cb8eea354ac61c589f540e40cacadf0c8ecb
        with:
          static-top-text: '_This documentation is self-generated and will be overwritten. Please do not edit it manually._'
          static-bottom-text: '_This documentation is self-generated and will be overwritten. Please do not edit it manually._'
          file-path: './README.md'
          notion-token: ${{ secrets.NOTION_TOKEN }}
          notion-page-id: ${{ secrets.NOTION_PAGE_ID }}

```
Lee más [aquí](https://julienrenaux.fr/2019/12/20/github-actions-security-risk/) sobre por qué usar el hash del commit en lugar de la versión en las acciones de GitHub.

## Da acceso a tu página al token de integración de Notion
Después de crear un token en [my-integrations](https://www.notion.so/my-integrations), en tu página de Notion haz clic en `Share`, haz clic en el cuadro de búsqueda `invite` y busca el nombre de tu integración.

# Agradecimientos

Gracias a Notion por seguir haciendo cosas geniales 💜

SDK de Notion para JavaScript [makenotion/notion-sdk-js](https://github.com/makenotion/notion-sdk-js).

Martian: Analizador de Markdown a Notion [tryfabric/martian](https://github.com/tryfabric/martian).
