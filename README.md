# Hola, soy Dilan 👋

Desarrollador backend/frontend construyendo sistemas reales en producción para un centro médico: automatización de WhatsApp con visión por IA y una plataforma web de agendamiento quirúrgico.

**En producción 🚀** · **En crecimiento 📈**

---

## 🤖 Bot-RX-CMDRJM — Bot de WhatsApp con IA (en producción)

Backend PHP + MySQL que atiende y agenda pacientes por WhatsApp: interpreta órdenes médicas **por foto** con visión por IA (Gemini), cotiza según el baremo del centro, maneja coexistencia con la asesora humana y procesa colas con un worker por cron.

![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![WhatsApp API](https://img.shields.io/badge/WhatsApp_Cloud_API-25D366?logo=whatsapp&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-Visión-8E75B2?logo=google&logoColor=white)
![Hostinger](https://img.shields.io/badge/Desplegado-en_producci%C3%B3n-2E7D32)

- 🔍 Clasificación de órdenes médicas por imagen (vision IA) con confirmación antes de cotizar
- 💬 Motor de conversación: intents, botones interactivos, cotización en moneda local
- 🧑‍⚕️ Coexistencia bot + asesora: silencio automático cuando atiende una persona
- ⏱️ Worker CLI con cola de jobs, reintentos con backoff y locks de instancia
- 🧪 Suite de pruebas propia: 160+ pruebas sin red (fixtures), anti-fuga de PII

*Repositorio privado · demo disponible a solicitud*

---

## 🏥 Quirófanos — Agenda quirúrgica web (MVP casi listo)

Plataforma web de agendamiento de quirófanos: login con roles (9 roles), flujo electivo/urgencia con estados, cotizaciones y pagos, auditoría, notificaciones por correo y PWA instalable.

![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL/MariaDB-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-instalable-5A0FC8?logo=pwa&logoColor=white)
![CSRF](https://img.shields.io/badge/Seguridad-CSRF+%20sesiones-00599C)

- 🗓️ Agenda con salas, roles y reglas de negocio (electivos/urgencias, tiempos de pago)
- 🔐 Sesiones, CSRF, roles y auditoría en el backend PHP
- 📱 SPA en vanilla JS + PWA con service worker
- 📧 Notificaciones por correo (PHPMailer + cron de recordatorios)

*Repositorio privado · demo disponible a solicitud*

---

## 🛠️ Stack

`PHP 8` · `MySQL` · `JavaScript (vanilla)` · `Git` · `WhatsApp Business API` · `APIs de visión (Gemini)` · `Despliegue en hosting compartido (cron, SFTP, HTTPS)` · `Diseño de esquemas SQL y migraciones` · `Pruebas sin red (fixtures)`

---

📌 Este perfil muestra trabajo diario en repos privados (contribuciones privadas activadas). ¿Quieres ver una demo o el código? Escríbeme.