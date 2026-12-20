# Publicar AmiIptv.Core en NuGet

Al estilo de AmiIptvParser: CI en cada push a `main` y en PRs
(restore, build, tests y pack como artefacto), y publicación a
nuget.org solo al empujar una etiqueta `v*`, con trusted
publishing (OIDC), sin clave API guardada.

## Antes de la primera etiqueta

1. Crear el repositorio `amiiptvplayer-core`
   (`amian84/amiiptvplayer-core`) y subir este contenido,
   workflow incluido, desde el navegador como David.
2. En nuget.org, crear la política de trusted publishing para
   este repositorio y el workflow `ci.yml`.
3. En GitHub, variable de repositorio `NUGET_USER` con el nombre
   de perfil de nuget.org (no el correo, no una clave).

## Cada versión

1. Subir `Version` en `src/AmiIptvPlayer.Core.props`
   (versionado semántico) y mover los símbolos de
   `PublicAPI.Unshipped.txt` a `PublicAPI.Shipped.txt` en los
   tres proyectos.
2. Añadir la entrada en `CHANGELOG.md` y actualizar
   `PackageReleaseNotes`.
3. Etiquetar `v<versión>` (p. ej. `v0.1.0`): el CI comprueba que
   el paquete generado coincide con la etiqueta y lo publica.
4. Las apps suben la versión del paquete cuando les toca; hasta
   la primera publicación consumen el núcleo por referencia de
   proyecto en local.

## Tests que se mudan

Este esqueleto trae solo los tests de empaquetado. Al mudarse el
núcleo, los tests del repo Android que solo tocan Domain,
Application e Infrastructure se vienen aquí; los de ViewModels
se quedan en cada app.
