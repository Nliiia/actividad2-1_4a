# Creación del sitio MkDocs y despliegue en GitHub Pages y Cloudflare Pages

En este ejercicio se crea un sitio de documentación con **MkDocs** y el tema **Material**, trabajando en la instancia **nodo-1** del laboratorio de AWS. Después el sitio se despliega en **GitHub Pages** mediante GitHub Actions y en **Cloudfare Pages**.

## 1. Instalación de Python 3 y pip

Primero se actualiza la lista de paquetes y se instalan Python 3 y su gestor de paquetes, pip:

```bash
sudo apt update
sudo apt install python3 python3-pip
```

Se comprueba que quedaron instalados:

```bash
python3 --version
pip3 --version
```

![1](img/4b-1.png)

## 2. Instalación del módulo de entornos virtuales

Para no instalar paquetes en todo el sistema se usa un entorno virtual, así que se instala el módulo `venv`:

```bash
sudo apt install python3-venv
```

## 3. Creación del entorno virtual

Se crea una carpeta para guardar los entornos y dentro se genera el entorno `actividad21-4A`:

```bash
mkdir -p ~/entornos
python3 -m venv ~/entornos/actividad21-4A
```

## 4. Activación del entorno

```bash
source ~/entornos/actividad21-4A/bin/activate
```

Al activarse, el nombre del entorno aparece entre paréntesis al principio de la línea de comandos: `(actividad21-4A)`. Hay que activarlo cada vez que se abra una terminal nueva para trabajar en el proyecto.

## 5. Instalación de MkDocs

Con el entorno activado se instala MkDocs junto con el tema Material:

```bash
pip install mkdocs-material
```
## 6. Creación del sitio

Se crea el proyecto con el comando `new`:

```bash
cd ~
mkdocs new actividad2-1-4a
cd actividad2-1-4a
```  

Dentro de `docs/` se crean las páginas de cada ejercicio (`ejercicio1b.md`, `ejercicio2b.md`, `ejercicio3b.md` y `ejercicio4b.md`) y una carpeta `img/` para las imágenes. Las imágenes se referencian con rutas relativas, por ejemplo `![Descripción](img/1b-1.png)`, sin barra inicial, para que funcionen igual en local, en GitHub Pages y en Cloudflare.

## 7. Personalización de mkdocs.yml

El archivo `mkdocs.yml` es la configuración principal del proyecto: nombre del sitio, menú de navegación, tema, idioma y ubicación de los archivos. En mi caso quedó así:

```yaml
site_name: Actividad 2-1-4a - Natalia Arce
site_description: Documentación de la Actividad 2.1
site_author: Natalia Arce
site_url: https://nliiia.github.io/actividad2-1_4a/
repo_url: https://github.com/Nliiia/actividad2-1_4a
repo_name: Nliiia/actividad2-1_4a

theme:
  name: material
  language: es
  palette:
    primary: deep purple
    accent: purple

nav:
  - Inicio: index.md
  - Ejercicio 1B: ejercicio1b.md
  - Ejercicio 2B: ejercicio2b.md
  - Ejercicio 3B: ejercicio3b.md
  - Ejercicio 4B: ejercicio4b.md

plugins:
  - search

docs_dir: docs
site_dir: site
```

- `site_name`: título que se muestra en la cabecera del sitio.
- `nav`: organiza el menú lateral con las páginas de la documentación.
- `theme`: usa Material, en español y con la paleta de colores morada.
- `docs_dir` y `site_dir`: carpeta de origen (`docs`) y carpeta donde se genera el sitio compilado (`site`).

## 8. Preparación del repositorio

Antes de desplegar, se guardan las dependencias en `requirements.txt` y se comprueba que el sitio compila sin errores:

```bash
pip freeze > requirements.txt
mkdocs build --strict
```

Se crea un `.gitignore` en la raíz del proyecto para no subir la carpeta generada:  

Y se sube el proyecto a GitHub, al repositorio `Nliiia/actividad2-1_4a`, en la rama `main`.

## 9. Despliegue en GitHub Pages con GitHub Actions

El despliegue se automatiza con un workflow de GitHub Actions en `.github/workflows/deploy.yml`:

```yaml
name: Desplegar MkDocs en GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - name: Instalar dependencias
        run: pip install -r requirements.txt
      - name: Compilar MkDocs
        run: mkdocs build --strict
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: site
      - id: deployment
        uses: actions/deploy-pages@v4
```

En el repositorio, en **Settings → Pages**, se elige **GitHub Actions** como fuente. A partir de ahí, cada `push` a `main` compila y publica el sitio automáticamente.

El sitio queda publicado en: https://nliiia.github.io/actividad2-1_4a/

![2](img/4b-2.png)

## 10. Despliegue en Cloudflare Pages

El mismo repositorio se conecta también a Cloudflare Pages:

1. En el panel de Cloudflare, **Workers & Pages → Create application**.
2. Cloudflare empuja a crear un Worker, así que hay que pulsar el enlace pequeño **“Need to use the legacy Pages workflow? Continue to Pages”**.
3. Se elige **Import an existing Git repository** y se selecciona el repositorio `actividad2-1_4a`.
4. Se rellena la configuración, cada dato en su campo:
   - **Project name:** `actividad2-1-4a-natalia` (con mi nombre al final porque el nombre sin sufijo ya estaba ocupado)
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** `pip install -r requirements.txt && mkdocs build --strict`
   - **Build output directory:** `site`
5. Se pulsa **Save and Deploy**.

El sitio queda publicado en: https://actividad2-1-4a-natalia.pages.dev

![3](img/4b-3.png)

Cada vez que se hace `push` a `main`, el sitio se redespliega automáticamente en GitHub Pages y en Cloudflare Pages.
