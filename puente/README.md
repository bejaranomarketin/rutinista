# Puente de Rutinista con Claude

Este puente deja que la app use Claude (análisis con foto, «¿Me va?» con foto, «Que lo busque la dermatóloga» y el catálogo compartido) sin que la clave de la API esté en la app.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/bejaranomarketin/rutinista/tree/main/puente)

## Qué hace

- Guarda tu clave de la API de Claude como secreto en Cloudflare.
- Solo acepta peticiones de la app (https://bejaranomarketin.github.io).
- Como mucho, 20 análisis al día por persona y 150 al día entre todos.
- Las instrucciones para Claude están dentro del puente, así que no sirve para usar Claude para otras cosas.

## Al desplegar

Cloudflare te pide `ANTHROPIC_API_KEY`: pega ahí tu clave (empieza por `sk-ant-`). El espacio `KV` lo crea solo.
