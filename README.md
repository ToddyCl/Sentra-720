# Sentra 720

Suite de seguridad para Windows con anÃ¡lisis de archivos, cuarentena, monitor de descargas y actualizaciones firmadas.

## Descargar

Descarga el ZIP desde la secciÃ³n **Releases**:

1. Descomprime `Sentra-720-Windows.zip`.
2. Ejecuta `Instalar Sentra 720.bat`.
3. Abre Sentra 720 desde el acceso directo.

## Actualizaciones

La aplicaciÃ³n consulta `sentra-manifest.json` desde el Ãºltimo release. Solo acepta paquetes firmados con Ed25519 y verificados por SHA-256.

## Seguridad

- El bloc `Modo desarrollador.txt` y la clave privada de firma no se incluyen en el instalador ni en el ZIP.
- Si compartes el instalador, nadie mÃ¡s puede publicar actualizaciones aceptadas por la app.