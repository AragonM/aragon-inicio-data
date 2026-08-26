# Áragon Inicio — canal de actualizaciones

Repositorio público que distribuye las actualizaciones de **Áragon Inicio**, el launcher Android
corporativo de los teléfonos de campo de **Áragon Estudios de Opinión**.

Aquí no hay código fuente. Solo se publica lo que un teléfono necesita para mantenerse al día:
el archivo que anuncia la versión vigente y los instaladores de cada versión.

Es público a propósito. Un teléfono en campo debe poder consultar si hay una versión nueva y
descargarla sin credenciales de ningún tipo; separar la distribución del código permite eso sin
exponer nada más.

## Contenido

| Elemento | Función |
|---|---|
| `version.json` | Lo que consulta la aplicación para saber si existe una versión más reciente |
| Releases | El instalador (`.apk`) de cada versión publicada, con sus notas |

## Formato de `version.json`

```json
{
  "version": "1.3.0",
  "versionCode": 6,
  "releaseDate": "2026-08-26",
  "releaseNotes": "Qué cambió, en lenguaje de campo.",
  "apkUrl": "https://github.com/AragonM/aragon-inicio-data/releases/download/v1.3.0/aragon-inicio-1.3.0.apk",
  "sha256": "…"
}
```

**`versionCode` es el campo que decide.** Es un entero que aumenta de uno en uno con cada
publicación; la aplicación lo compara contra el que trae compilado y solo ofrece la actualización
si el de aquí es mayor. `version` es únicamente el nombre legible: comparar textos ("1.10.0" contra
"1.9.0") daría un resultado incorrecto.

**`sha256` es la huella del instalador.** La aplicación la compara con el archivo que descargó y
cancela la instalación si no coinciden, así un archivo alterado o un instalador subido por error
nunca llega a un teléfono de campo. El campo es opcional para no dejar fuera a versiones anteriores
del launcher, pero toda publicación nueva debe incluirlo. Se genera con:

```bash
shasum -a 256 app-release.apk
```

## De dónde acepta descargar la aplicación

Solo por HTTPS y solo desde `github.com`, `objects.githubusercontent.com` y
`raw.githubusercontent.com`. Esa lista vive dentro del código de la aplicación, no en este archivo:
lo que se descarga se instala como aplicación, así que mover el origen de los binarios tiene que ser
una decisión consciente que pase por una versión nueva del launcher, no un cambio de texto en un
repositorio público.

Android exige además que el instalador nuevo esté firmado con la misma llave que el instalado, y
siempre pide confirmación a la persona antes de instalar. La aplicación nunca actualiza sola.

## Publicar una versión

1. Compilar y firmar: `./gradlew clean testDebugUnitTest lintDebug assembleRelease`
2. Renombrar el APK a `aragon-inicio-X.Y.Z.apk` y calcular su `shasum -a 256`.
3. Crear el release `vX.Y.Z` en este repositorio con el APK como asset.
4. Actualizar `version.json` con la versión, el `versionCode`, la fecha, las notas, la URL del
   asset y la huella.

El código fuente vive en un repositorio privado aparte.
