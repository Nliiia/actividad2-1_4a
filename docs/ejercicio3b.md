# 🚀 Blog Con tema personalizado en Bucket de AWS  

---

## 🛠️ Creación inicial del Bucket 

1. Configura `_config.yml` con `baseurl: ""` y `url: "http://NOMBRE-BUCKET.s3-websiteREGION.amazonaws.com"`.

   ![1](img/3b-1.png)

2. Construye el sitio:

   ```bash
   bundle exec jekyll build
   ```

3. Comprueba que `_site/index.html` y `_site/404.html` existen.

   ![2](img/3b-2.png)

---

## 🪣 Configuración del Bucket 

1. Crea un bucket con un nombre único (`NOMBRE-BUCKET`): `iaw-actividad21-2B-apellido-nombre`, en la región de trabajo.

   ![3](img/3b-3.png)

2. En **Permisos**, desactiva **Bloquear todo el acceso público** y confirma el aviso.

   ![4](img/3b-4.png)

3. En **Propiedades → Alojamiento de sitios web estáticos**, actívalo con documento de índice `index.html` y documento de error `404.html`.

   ![5](img/3b-5.png)

4. En **Permisos → Política del bucket**, pega esta política cambiando el nombre:

   ```json
   {
    "Version": "2012-10-17",
    "Statement": [{
    "Sid": "LecturaPublica",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3::: NOMBRE-BUCKET /*"
    }]
   }
   ```

   ![6](img/3b-6.png)

---

## 📤 Subida del sitio  

### Primera subida: consola

1. En **Objetos → Cargar**, arrastra el contenido de `_site` (no la carpeta).

   ![7](img/3b-7.png)

Abre el punto de enlace del sitio web que aparece en **Propiedades** y comprueba portada, un post, una página interna y una URL inexistente (debe salir tu 404).

Portada

![8](img/3b-8.png)  

Post  

![9](img/3b-9.png)  

Url Inexistente  

![10](img/3b-10.png)  

