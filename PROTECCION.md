# Protección de BerCraft 2D

Este repositorio contiene solamente el sitio web público. **No debe contener el código fuente del videojuego, proyectos de compilación, credenciales ni claves privadas.**

Este documento organiza medidas técnicas y de prueba de autoría. No convierte una copia en imposible de realizar, no sustituye una licencia revisada por un profesional y no prueba por sí solo quién es el titular legal.

## 1. Separación de repositorios

- **Repositorio privado del juego:** código Java, recursos originales, proyectos, herramientas, archivos de trabajo, documentación interna y respaldos.
- **Este repositorio público:** HTML, CSS, JavaScript del sitio, imágenes que se puedan publicar y documentación pública.
- **GitHub Releases:** solamente instaladores finales que se decida distribuir. No subir el código fuente ni los archivos de desarrollo como assets de una publicación.

GitHub Pages publica el sitio para visitantes. El HTML, CSS y JavaScript que el navegador necesita no pueden mantenerse secretos.

## 2. Protección de la cuenta y del repositorio

En GitHub, realizar estas tareas desde la cuenta titular:

1. Activar autenticación de dos factores (preferentemente passkey o llave de seguridad; también sirve una aplicación autenticadora).
2. Guardar los códigos de recuperación fuera de la computadora y no compartirlos.
3. Revisar **Settings → Collaborators** y retirar personas que ya no necesiten acceso.
4. Revisar **Settings → Applications** y revocar aplicaciones o tokens desconocidos.
5. No guardar contraseñas, tokens, certificados, claves de firma ni archivos `.env` en este repositorio.
6. Usar una dirección de correo exclusiva del proyecto para contacto público, en lugar de exponer una cuenta personal.

## 3. Reglas recomendadas para la rama main

El archivo `.github/CODEOWNERS` identifica a la cuenta responsable de revisar cambios, pero **no bloquea cambios por sí solo**. Para exigir controles:

1. Abrir **Settings → Rules → Rulesets → New branch ruleset**.
2. Aplicarlo a la rama `main` y dejarlo en estado **Active**.
3. Activar **Restrict deletions**, **Block force pushes** y **Require signed commits**.
4. Restringir las actualizaciones directas de `main` a la cuenta titular.
5. Si se incorporan colaboradores, exigir Pull Request y revisión del Code Owner antes de fusionar.
6. Crear una regla adicional para etiquetas de publicación (por ejemplo `v*`) que impida su eliminación o modificación por terceros.

Para un proyecto administrado por una sola persona, no configures una aprobación obligatoria de otra persona si no existe un revisor de confianza: podría impedirte fusionar tus propios cambios. Conservá siempre una forma de recuperación administrativa.

## 4. Control automático de archivos públicos

El workflow `.github/workflows/proteccion-publicacion.yml` revisa los archivos versionados y falla cuando detecta carpetas o extensiones que no deberían estar en un sitio público: código Java compilado o fuente, instaladores, archivos comprimidos, almacenes de claves y certificados privados.

Este control es una barrera adicional; no reemplaza las reglas de rama ni impide que un administrador las omita.

## 5. Publicaciones oficiales

Para cada versión:

- Crear una etiqueta de versión y una publicación de GitHub Releases.
- Adjuntar únicamente el instalador final que se haya revisado.
- Calcular y publicar el SHA-256 del instalador.
- Conservar una copia del instalador, el código y el manifiesto de hashes en un respaldo privado.
- Considerar firma Authenticode para Windows. La firma permite verificar el editor y detectar modificaciones; no impide que alguien copie el archivo.
- No distribuir el JAR ni el código fuente salvo que exista una decisión expresa de publicarlos.

El SHA-256 permite verificar que un archivo coincide con el publicado; por sí solo no demuestra quién lo creó.

## 6. Registro de autoría y materiales de terceros

Mantener fuera del repositorio público un registro con:

- Identidad legal del autor/titular y fecha de creación.
- Historial de versiones y respaldos fechados.
- Autores y aportes de cada colaborador, junto con los acuerdos de titularidad correspondientes.
- Inventario de código, imágenes, sonidos, fuentes, bibliotecas y demás recursos.
- Licencia y procedencia de cada material de terceros.

No declarar como propios recursos de terceros. El descargo de afiliación a Mojang/Microsoft no concede derechos para utilizar contenido ajeno.

## 7. Protección legal en Argentina

La Ley 11.723 incluye los programas de computación fuente y objeto entre las obras protegidas. La protección nace con la creación; el registro ante la DNDA sirve para fortalecer la prueba de autoría y fecha. Evaluar con la DNDA si corresponde el depósito en custodia de software inédito o el registro de software publicado, según el estado real de distribución.

El nombre **BerCraft 2D** es un tema separado del derecho de autor del código: consultar disponibilidad y evaluar su registro como marca ante el INPI antes de invertir en publicidad o comercialización.

Enlaces oficiales:
- Ley 11.723: https://www.argentina.gob.ar/normativa/nacional/ley-11723-42755/actualizacion
- Registro de software publicado: https://www.argentina.gob.ar/servicio/registrar-un-software-puesto-en-conocimiento-publico
- Depósito en custodia de software inédito: https://www.argentina.gob.ar/servicio/deposito-en-custodia-de-obra-inedita-software
- Registro de marca INPI: https://www.argentina.gob.ar/inpi/marcas/registrar-una-marca

## 8. Límites reales

No existe un mecanismo que garantice que nadie copie una web pública, capture imágenes, copie un ejecutable o intente descompilarlo. La estrategia es reducir la exposición, dificultar la ingeniería inversa, mantener pruebas de autoría y contar con licencias y registros para reclamar cuando corresponda.

Una aceptación de licencia hecha solamente con JavaScript en GitHub Pages no es un registro de aceptación confiable en servidor. Para registrar aceptaciones, gestionar compras o activar licencias individuales se necesita un backend o una plataforma comercial que lo haga. No colocar secretos ni claves de activación dentro del JavaScript público.

**Estado:** documento operativo. La licencia de distribución y el titular legal deben verificarse y completarse antes de vender o distribuir el juego.
