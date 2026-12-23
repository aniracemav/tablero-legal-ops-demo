# Tablero Legal Ops (demo)

Demostración de un tablero para dar seguimiento a operaciones inmobiliarias y a las solicitudes dirigidas al área legal.

> Versión independiente, creada para portafolio. Todos los datos son ficticios y no contiene información, plantillas ni conexiones de ninguna empresa.

## Qué problema resuelve

El seguimiento de una operación suele repartirse entre correos, chats y hojas de cálculo. El tablero reúne en un solo lugar la fase de cada operación, los documentos pendientes y el estatus de la revisión legal.

## Qué se puede probar

- **Control por requisitos:** una operación no avanza de fase si faltan documentos.
- **Permisos por rol:** el asesor solicita apoyo; solo Legal cambia el estatus y valida el contrato.
- **Bitácora:** cada cambio queda registrado con el rol que lo hizo.
- **Filtro** por venta o renta.

Para verlo, descarga `index.html` y ábrelo en el navegador. No requiere instalación.

## Arquitectura de referencia

La demo funciona por completo en el navegador. Una versión para uso real se organizaría así:

```mermaid
flowchart LR
  U[Usuarios] --> A[Aplicación web]
  A --> S[API: sesión, permisos y reglas]
  S --> D[(Base de datos)]
  S --> B[(Bitácora)]
  S --> R[Reportes de solo lectura]
```

| Decisión | Razón |
|---|---|
| Permisos validados en el servidor | Ocultar un botón no protege la información |
| Bitácora de cambios | Permite saber quién hizo qué y cuándo |
| Credenciales fuera del código | Evita exponer accesos en el repositorio |
| Acceso mínimo a datos personales | Cada rol ve solo lo que necesita |

En esta demo los roles son una simulación visual, no un control de seguridad.

## Autoría

Anaid Vázquez: concepto, flujo legal y reglas de operación. Desarrollado con apoyo de IA (Claude).
