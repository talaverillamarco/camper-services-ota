# Camper Services OTA

Servidor de publicación OTA para **Camper Services V2**.

Este repositorio **publica** el paquete de datos (`camper.db`) y su manifiesto JSON.
**No define** el protocolo OTA.

## Objetivo

Permitir que la aplicación Flutter descargue e instale una base de datos real
sin publicar un nuevo APK/AAB en Play Store.

| Rol | Repositorio |
|-----|-------------|
| Define el protocolo | `camper-services-v2` → [`docs/specs/SPEC-OTA-001.md`](https://github.com/talaverillamarco/camper-services-v2/blob/main/docs/specs/SPEC-OTA-001.md) |
| Implementa el cliente | `camper-services-v2` → `OtaManifestParser`, `HttpOtaRepository` |
| Publica el contenido | **este repositorio** (`camper-services-ota`) |

## Arquitectura

```
SPEC-OTA-001
        │
        ▼
manifest.json
        │
        ▼
GitHub Pages
        │
        ▼
Camper Services V2
```

- La app Flutter **consume**.
- Este servidor OTA **publica**.
- El protocolo se define **únicamente** en Camper Services V2.

## Contrato oficial

Fuente de verdad del manifiesto:

**`camper-services-v2/docs/specs/SPEC-OTA-001.md`**

Cualquier `manifest.json` de este repositorio debe cumplir exactamente esa SPEC
(campos, tipos, obligatoriedad y validaciones). Este repositorio no mantiene una
copia normativa del contrato.

## Estructura

```
latest/
├── manifest.json      # Manifiesto OTA (contrato SPEC-OTA-001)
├── camper.db          # Paquete SQLite publicado
├── camper.db.sha256   # Digest SHA-256 (hex minúsculas)
└── release-notes.md   # Notas humanas de la versión
```

`.nojekyll` en la raíz evita el procesamiento Jekyll de GitHub Pages.

## Flujo OTA

1. Camper Services V2 solicita el manifiesto (`OTA_MANIFEST_URL`).
2. `HttpOtaRepository` descarga el JSON.
3. `OtaManifestParser` valida según SPEC-OTA-001.
4. Si hay nueva `dataVersion`, la app descarga `downloadUrl` (`camper.db`).
5. Verifica tamaño, SHA-256 (`checksum`) e integridad SQLite.
6. Intercambia el fichero local de forma atómica (backup / swap / rollback).

La descarga e instalación del binario no forman parte del contrato JSON;
están documentadas en `camper-services-v2/docs/OTA.md`.

## GitHub Pages

Publicación prevista desde la rama `main`, carpeta raíz `/`.

URLs esperadas (usuario `talaverillamarco`):

| Recurso | URL |
|---------|-----|
| Manifiesto | `https://talaverillamarco.github.io/camper-services-ota/latest/manifest.json` |
| Base de datos | `https://talaverillamarco.github.io/camper-services-ota/latest/camper.db` |
| Checksum | `https://talaverillamarco.github.io/camper-services-ota/latest/camper.db.sha256` |
| Notas | `https://talaverillamarco.github.io/camper-services-ota/latest/release-notes.md` |

Activación (una vez en GitHub):

1. Settings → Pages
2. Source: Deploy from a branch
3. Branch: `main` / `/` (root)

### Uso desde la app

```bash
flutter run \
  --dart-define=OTA_BACKEND=http \
  --dart-define=OTA_MANIFEST_URL=https://talaverillamarco.github.io/camper-services-ota/latest/manifest.json
```

## Relación con Camper Services V2

| Pieza en V2 | Rol |
|-------------|-----|
| `SPEC-OTA-001` | Contrato del manifiesto |
| `OtaManifestParser` | Parseo y validación |
| `HttpOtaRepository` | GET del JSON remoto |
| `OtaService` / pipeline install | Descarga, verify, swap |

Este repositorio solo aporta los artefactos estáticos servidos por HTTPS.

## Publicar una nueva versión

1. Generar un nuevo `camper.db` con el builder de V2.
2. Copiarlo a `latest/camper.db`.
3. Calcular SHA-256 → `latest/camper.db.sha256`.
4. Actualizar `latest/manifest.json`:
   - `dataVersion` = `metadata.data_version` del SQLite (debe coincidir exactamente)
   - `fileSize` = tamaño en bytes
   - `checksum` = SHA-256 hex
   - `downloadUrl` = URL pública de `camper.db`
   - `publishedAt`, `releaseNotes`, `minimumAppVersion`, `description` (opcional)
5. Actualizar `latest/release-notes.md`.
6. Verificar el JSON contra SPEC-OTA-001 antes de hacer push.

## Compatibilidad

Alineado con:

- SPEC-OTA-001 (`schemaVersion` 1)
- `OtaManifestParser`
- `HttpOtaRepository`

No modificar el contrato OTA en este repositorio.
