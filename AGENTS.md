# AGENTS.md — pilatesapp

> 📜 **Primero lee [`REGLAS_ECOSISTEMA.md`](REGLAS_ECOSISTEMA.md)**: reglas obligatorias de TODOS los proyectos de Johan (gitflow, pruebas antes de subir, puertos libres antes de arrancar, multitenant, bots que no pierden chats, secretos). Lo de abajo es propio de este proyecto.

## Propio de este proyecto

**Qué es:** API para administrar estudios de pilates (clases, sedes, pagos, progresos y roles).

> **No es el bot de Bri Pilates** (ese vive en `saas-bot`) ni el CRM (Lion Platform).

**Estructura**

| Ruta | Qué hace |
|---|---|
| `backend_django/config/` | Configuración, rutas y `test_settings.py` |
| `backend_django/empresas/`, `sedes/`, `estudios/` | Negocios y sus sedes (multitenant) |
| `backend_django/clases/` | Horarios y reservas |
| `backend_django/usuarios/`, `accesos/` | Personas, roles y permisos |
| `backend_django/pagos/`, `progresos/`, `referidos/`, `notificaciones/` | Un módulo por tema |
| `docker-compose.yml`, `Dockerfile`, `railway.json` | Correrlo y publicarlo |

El frontend en Next.js no está publicado aquí.

**Stack:** Python, Django 5, Django REST Framework, JWT; SQLite en desarrollo y PostgreSQL en producción.

**Cómo probar**

```bash
cd backend_django
pip install -r requirements.txt
python manage.py test --settings=config.test_settings
```

**Reglas propias**

1. Una empresa o sede nunca ve datos de otra (`clases/tests_segregacion.py` lo prueba).
2. El repo es **público**: `.env`, `*.sqlite3` y datos de personas nunca se suben. Origen: el 6 y el 29 dic 2026 hubo que
   sacar un `.env` y una base de pruebas.

**Puertos:** Docker usa el 8000 y el 5432, que también usan otros proyectos. Validarlos antes con
`node scripts/check-ports.js` desde saas-bot.
