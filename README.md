# Distrito Shared UI

Contratos visuales y funcionales compartidos por tienda, ERP y Delivery.

## Dirección de entrega

`DeliveryAddressPicker` es la única implementación del autocompletado de Google Maps, el mapa y el marcador ajustable. Recibe la clave y el Map ID desde la aplicación consumidora; nunca contiene credenciales.

El campo usa la API de datos de Place Autocomplete y renderiza las sugerencias con React. Esto mantiene el mismo comportamiento en la tienda y en `Tomar pedido`, permite navegación con teclado y evita depender del foco interno del Web Component de Google. Las consultas se agrupan con `AutocompleteSessionToken` y se priorizan alrededor de Valledupar, Colombia.

Campos normalizados que entrega:

- `address`, `barrio`, `latitude`, `longitude` y `placeId`.
- `locationAdjusted` cuando el marcador se mueve.
- `locationConfirmed` cuando el usuario confirma el punto.

La tienda y el panel lo consumen como dependencia local `@distrito/shared-ui`.
El mismo componente acepta textos de contexto y se reutiliza en Configuración para
confirmar el punto exacto de la cocina sin copiar la integración con Places.

## Mapa de domicilios en vivo

`LiveDeliveryMap` es la única implementación visual del seguimiento. La tienda lo
usa para el seguimiento público, Delivery para el recorrido operativo y el panel
administrativo para todos los domiciliarios. El componente dibuja:

- sede central y destino del pedido;
- motocicletas con nombre, pedido y estado;
- recorrido GPS ya informado y tramo pendiente hacia el destino;
- actualizaciones de posición sin reconstruir el resto de la pantalla.

La API sigue siendo la fuente de las coordenadas. El componente no consulta la
base de datos, no guarda claves y no decide estados de negocio.

## Mensajes, estados y alertas

- `orderMessages.js` construye los mensajes de pedido nuevo y pedido listo para
  recoger, normaliza el teléfono y aplica `encodeURIComponent` una sola vez. Los
  emojis se declaran mediante puntos de código Unicode, el texto se normaliza a
  NFC y se descartan unidades UTF-16 inválidas antes de abrir WhatsApp; así el
  mensaje no depende de la codificación del editor o del servidor de archivos.
  La misma función de `unicode.js` se aplica a cada cadena del payload enviado por
  WhatsApp Cloud API, incluidas plantillas y respuestas del CRM.
- `orderFlow.js` define las líneas de tiempo, nombres cortos, descripción, tono y
  color semántico. Admin, Dashboard, Delivery y seguimiento no mantienen tablas
  visuales paralelas.
- `notifications.js` define idiomas, estilos de voz, frases operativas y el patrón
  de audio/vibración reutilizado por Admin y Delivery.

Las preferencias provienen de PostgreSQL. `speechSynthesis` elige la voz instalada
que mejor coincide; por eso el nombre exacto puede variar entre Android, iOS,
Windows y macOS.

| Valor persistido | Nombre visible | Color |
| --- | --- | --- |
| `Nuevo` | Recibido | Azul |
| `En preparación` | En cocina | Naranja |
| `Listo` | Listo para despacho / recoger | Cian |
| `En camino` | En reparto | Dorado |
| `Entregado` | Entregado | Verde |
| `Pendiente Pago` | Pago pendiente | Violeta |
| `Cancelado` | Cancelado | Rojo |

## Configuración de Google Cloud

- Habilitar **Maps JavaScript API** y **Places API (New)** en el proyecto de Google Cloud.
- Mantener la facturación activa.
- Restringir la clave como aplicación web y autorizar cada origen usado: dominio productivo, `http://localhost:5173`, `http://localhost:5174`, `http://localhost:5175` y los equivalentes de la IP LAN con su puerto.
- Restringir la clave a las APIs anteriores. Las variables siguen viviendo en `.env`, fuera del repositorio.

La clave de Maps en Vite es visible para el navegador por naturaleza; su protección
consiste en restricciones de referentes y APIs. Las credenciales privadas de base
de datos, JWT y correo nunca deben pasar a un frontend.

Si Google rechaza una consulta, el componente muestra el motivo operativo debajo del campo y habilita la captura manual para no bloquear un pedido.
