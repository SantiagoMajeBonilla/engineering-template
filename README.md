# Nombre del Proyecto

Descripción breve y directa del problema que resuelve el sistema y su alcance técnico.

## 1. Arquitectura y Diseño
* **Estilo arquitectónico:** (Ej. Arquitectura Hexagonal / Capas / Microservicios)
* **Diagrama de contexto y contenedores:** Ver `/docs/diagrams/`
* **Decisiones de arquitectura (ADRs):** Registradas en `/docs/adr/`

```mermaid
flowchart LR
    Client[Cliente] --> API[API Gateway / Backend]
    API --> DB[(Base de Datos)]
```

## 2. Atributos de Calidad Priorizados
* **Seguridad:** Validación estricta de entradas, autenticación con tokens de corta duración y principio de mínimo privilegio.
* **Confiabilidad / Integridad:** Manejo explícito de transacciones y control de concurrencia.
* **Mantenibilidad:** Separación de responsabilidades, pruebas automatizadas y linters.

## 3. Modelo de Datos
Descripción de las entidades principales, motores utilizados y estrategia de migraciones.

## 4. Ejecución Local y Pruebas
```bash
# 1. Clonar repositorio
git clone <url-del-repo>

# 2. Configurar variables de entorno
cp .env.example .env

# 3. Levantar servicios / ejecutar pruebas
```