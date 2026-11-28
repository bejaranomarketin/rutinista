# Rutinista · prototipo

Tu rutina de piel, cada día, sin pensar.

**Pruébala aquí:** https://bejaranomarketin.github.io/rutinista/

## Instálala como app

- **iPhone (Safari):** toca el botón de compartir y luego «Añadir a pantalla de inicio». Hazlo antes de empezar: lo que hagas en Safari no pasa a la app instalada.
- **Android (Chrome):** menú ⋮ y «Instalar app» o «Añadir a pantalla de inicio».

## Qué puedes probar

- El test de 15 preguntas y tu rutina ideal.
- «Ya tengo mis productos», con el análisis de tu neceser, o «Empiezo de cero», con tres presupuestos.
- Hoy, «Hazla conmigo» paso a paso, la racha y el neceser.
- «¿Me va?» buscando un producto por su nombre.
- «Ver un ejemplo ya hecho», para verlo todo funcionando sin hacer el test.

## Ten en cuenta

- Es un prototipo. Rutinista orienta, no diagnostica: si algo te preocupa, ve al dermatólogo.
- Tus datos se guardan solo en tu móvil, en este navegador.
- Los precios son orientativos y el pago de Plus es de mentira.
- Las funciones con IA (el análisis con foto, «¿Me va?» con foto y «Que lo busque la dermatóloga») se activan cuando el puente con Claude está conectado. Cada persona tiene un máximo de análisis al día.

## El puente con Claude

La carpeta `puente/` tiene el código del puente: un Cloudflare Worker que guarda la clave de la API de Claude en secreto, pone límites de uso y guarda el catálogo compartido. La clave nunca está en este repositorio ni en la app.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/bejaranomarketin/rutinista/tree/main/puente)
