# Vertical Proyectos — DINAFIL

Estado: `[HIPÓTESIS]` de experiencia para mockup local. No conecta servicios externos ni guarda datos.

## Experiencia propuesta

1. El visitante llega desde el hero a `Abrir proyecto`.
2. Completa identidad, contexto y urgencia de la obra.
3. Adjunta planos o pliegos para evitar ida y vuelta.
4. El mockup calcula una lectura inicial local: `Primer contacto`, `En evaluación` u `Oportunidad prioritaria`.
5. Selecciona WhatsApp, email o llamada como contacto preferencial.
6. Recibe una confirmación del próximo paso.

La clasificación es orientativa y no reemplaza la revisión comercial o técnica.

## Modelo de datos mínimo

### `ProjectOpportunity`

- `id`: identificador interno.
- `createdAt`: fecha de alta.
- `status`: `new | evaluating | qualified | quoted | won | lost`.
- `priority`: `first_contact | evaluating | priority`.
- `projectName`, `company`, `contactName`.
- `email`, `phone`, `contactPreference`.
- `location`, `stage`, `projectType`, `timeline`, `estimatedVolume`.
- `notes`.
- `files[]`: `{ id, name, mimeType, size, storageKey }`.
- `consent`: `{ accepted, acceptedAt, purpose }`.
- `source`: `website | whatsapp | referral | other`.

## Contratos de integración futura

- **Stock:** consultar disponibilidad, alternativas y fecha estimada; no confirmar sin una fuente de inventario autorizada.
- **CRM:** crear o actualizar organización, contacto y oportunidad; conservar el origen y la trazabilidad.
- **WhatsApp:** iniciar conversación solo con consentimiento y preferencia explícita.
- **Email:** enviar resumen, archivos permitidos y próximo paso al equipo y al contacto.
- **Cotizaciones:** convertir una oportunidad evaluada en solicitud de cotización con líneas, cantidades, unidad y condiciones.

## Datos y derechos

La implementación actual no transmite ni persiste información. Antes de conectar almacenamiento o terceros hay que definir retención de archivos, permisos, tratamiento de datos personales y fuente autorizada para stock y precios.
