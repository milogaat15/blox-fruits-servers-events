# Blox Fruits Stock Events

Aplicación web basada en React, TypeScript, TanStack Start, Vite y Nitro para Vercel.

## Archivos principales

- `src/`: aplicación y lógica.
- `src/lib/bf.functions.ts`: consulta y procesamiento de stocks normal y Mirage.
- `src/lib/fruits.ts`: catálogo de frutas.
- `src/components/`: interfaz.
- `public/`: logotipo, iconos e imágenes de frutas.
- `server/`: middleware del servidor.
- `migrations/`: migraciones SQL.
- `scripts/`: tareas de compilación, migración y comprobaciones.

## Desarrollo local

Requiere Node.js compatible con Vite 8 y npm.

```bash
npm install
npm run dev
```

## Compilación

```bash
npm run build
```

El script de migraciones omite la conexión si `DATABASE_URL` no está configurada. Para persistencia real en producción se necesita una base PostgreSQL compatible y configurar `DATABASE_URL` en el proveedor de hosting.

## Publicar en GitHub y Vercel

1. Sube el contenido de esta carpeta a la raíz de un repositorio GitHub (no subas `node_modules` ni archivos `.env` reales).
2. En Vercel, importa ese repositorio.
3. Vercel utilizará `npm install --no-audit --no-fund` y `npm run build`, configurados en `vercel.json`.

## Estado importante antes de producción

Este paquete conserva la integración de autenticación y conectores que venía del entorno Grok. La autenticación federada usa el broker de Grok y los conectores de datos usan el servicio de Grok; por eso **el proyecto todavía no es independiente de Grok**. Publicar el sitio no configura automáticamente esos servicios ni crea sus credenciales.

Antes de abrirlo al público hay que sustituir/configurar la autenticación y la capa de datos para un proveedor independiente, configurar PostgreSQL y revisar las políticas de acceso. No publiques secretos en GitHub.

## Protección de stocks

`src/lib/bf.functions.ts` se conserva byte por byte respecto al ZIP original recibido. No se cambió la lógica de consulta de stocks normal ni Mirage al preparar este paquete.
