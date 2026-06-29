# API Mobile-First — Control de Inventario con Auditoría

Backend profesional para aplicación Android/iOS de control de inventario regulado. Diseñado para entornos donde cada movimiento de stock debe estar trazado, firmado y auditado: quién retiró, cuánto, cuándo y con qué autorización.

## El problema

Ciertos tipos de inventario requieren control estricto: cada retiro debe registrar al responsable, la cantidad y la fecha, y debe poder auditarse en cualquier momento. Hacer esto en papel o en planillas genera errores, pérdidas y falta de trazabilidad.

## La solución

Una API REST mobile-first que centraliza el control de stock con roles diferenciados. Los operadores registran retiros desde el celular, los auditores consultan el historial completo, y el administrador gestiona usuarios y accesos. Todo con autenticación segura y despliegue containerizado.

## Stack

| Capa | Tecnología |
|---|---|
| API | REST / JSON |
| Autenticación | JWT + RBAC |
| Contenedores | Docker + Docker Compose |
| Proxy reverso | Caddy |
| Documentación | OpenAPI / Swagger |
| Plataformas cliente | Android + iOS |

## Roles y permisos

| Rol | Capacidades |
|---|---|
| `ADMIN` | Gestión de usuarios, stock inicial, ajustes y configuración |
| `OPERADOR` | Consulta de stock y registro de retiros (si fue habilitado) |
| `AUDITOR` | Consulta de stock e historial completo, sin modificar datos |

## Funcionalidades

- Stock en tiempo real consultable desde el celular
- Registro de retiros con responsable, cantidad y timestamp
- Historial de movimientos con filtros por fecha, usuario y cantidad
- Sistema de permisos por rol asignado por el administrador
- Respuestas livianas optimizadas para mobile y conexiones lentas
- Deploy con un solo comando (`docker-compose up`)

## Arquitectura

```
App Mobile (Android / iOS)
        │  HTTPS + JWT
        ▼
   Caddy (proxy + TLS)
        │
   REST API Backend
   ┌────┴────────────┐
   │  /auth          │  Login y refresh de tokens
   │  /stock         │  Consulta de inventario
   │  /retiros       │  Registro y listado de movimientos
   │  /usuarios      │  Alta y gestión de accesos
   └─────────────────┘
        │
   Base de datos
```

## Deploy

```bash
docker-compose up -d
```

## Estado

🔧 En desarrollo activo.

---

> Código privado. Disponible para revisión bajo NDA.  
> **Lucas Tomasello** · [lucastomasello.lt@gmail.com](mailto:lucastomasello.lt@gmail.com) · [GitHub](https://github.com/LucasT27)
