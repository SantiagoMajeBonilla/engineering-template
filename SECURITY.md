# Política y Controles de Seguridad

## Controles Implementados en este Proyecto
* **Gestión de Secretos:** Ninguna credencial o llave se almacena en el código fuente. Todas se inyectan mediante variables de entorno (ver `.env.example`).
* **Autenticación y Autorización:** (Detallar esquema usado: hashing de contraseñas, JWT, control de roles RBAC).
* **Validación de Entradas:** Sanitización y validación de esquemas en todos los endpoints para mitigar inyecciones (OWASP A03).
* **Protección de Red y API:** Configuración de CORS restrictivo, encabezados HTTP seguros y límites de tasa (*Rate Limiting*).

## Reporte de Vulnerabilidades
Si detectas un fallo de seguridad en este repositorio, por favor repórtalo de forma privada a través de la pestaña **Security → Advisories** antes de abrir un issue público.