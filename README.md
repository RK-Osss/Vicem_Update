# ViceM Update

Repositorio de actualizaciones del launcher de **ViceM** (GTA VI multiplayer, tipo FiveM).

## Como funciona

El launcher de ViceM (pestana **UPDATE**) comprueba si hay una version nueva haciendo:

```
GET <url-base>/version          -> texto plano con la version (ej. "0.2.1")
GET <url-base>/vicem-launcher.exe  -> el binario nuevo
```

Si la version remota es mayor que la local, el launcher descarga el exe a un
fichero temporal junto al suyo, escribe un pequeño `.bat` que sustituye el
binario en caliente y relanza, y se cierra solo. El jugador no tiene que
descargar nada a mano.

## URL base que hay que poner en el launcher

```
https://raw.githubusercontent.com/RK-Osss/Vicem_Update/main
```

Pegala en la pestana **UPDATE** -> campo "URL base de actualizaciones" -> **Guardar URL**.

## Publicar una actualizacion nueva

1. Sube el nuevo `vicem-launcher.exe` a la raiz de este repo.
2. Cambia el contenido del fichero `version` a la nueva version (ej. `0.2.1`).
3. Commit + push.
4. Los jugadores que pulsen **Comprobar actualizacion** veran la nueva version y podran actualizar con un clic.

## Estructura

```
version                 <- version actual publicada (texto plano)
vicem-launcher.exe      <- binario del launcher (se sube en cada release)
README.md
.gitignore
```

## Notas

- El binario es grande (~19 MB) porque lleva los payloads embebidos (mods + resources).
- GitHub sirve los ficheros raw con `Content-Type` correcto; el launcher lee el cuerpo en bytes, asi que no hay problema con binarios.
- Si quieres usar GitHub Releases en lugar de commitear el exe, cambia la URL base a la del release asset y adapta el codigo del launcher.

## Licencia

Mismo proyecto que ViceM. Ver el repo principal.
