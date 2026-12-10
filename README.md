# iShop para Vercel — Mercado Pago, panel y sin base de datos

Lee **LEEME-VERCEL.txt** antes de subir.

## Estructura (no la cambies)

- `api/` — el pago con Mercado Pago y el panel del token. **Obligatoria.**
- `public/` — la tienda completa y la página del panel.
- `vercel.json` — cómo sirve Vercel la tienda y el panel.
- `package.json` — versión de Node y prueba automática.

## Comprobar que el pago quedó activo

Abre `https://TU-DIRECCION/api/estado`. Debe responder algo como:

```json
{"ok":true,"pago":true,"panel":true,"publicacionAutomatica":true}
```

Si da 404, la carpeta `api` no subió: súbela con **Add file → Upload files** en
GitHub y Vercel volverá a publicar solo.

## Pruebas

```
npm test
```

No necesitan credenciales reales: usan respuestas simuladas de Mercado Pago y
de Vercel.
