<h1 align="center">Ramiro Fresia</h1>

<p align="center">
  <strong>Infraestructura · Redes · Automatización · Linux · Docker</strong><br/>
  Leones, Córdoba, Argentina
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ramiro-fresia"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ramirofresia05@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

Administro la infraestructura en producción de una agencia de marketing con unos 30 clientes activos: un servidor Linux con Docker, bases de datos y las automatizaciones de facturación, cobranza y reportes que corren solas todos los días. Estudio Telecomunicaciones en la UTN y me estoy preparando para el **CCNA 200-301**.

**Busco mi primer rol formal en Infraestructura, Redes, Soporte IT o Administración de Sistemas.** Disponible full-time o part-time, remoto, híbrido o presencial (Córdoba).

---

## Experiencia

### Automatización e Infraestructura IT · Berta
*Agencia de marketing · Leones, Córdoba · Enero 2026 – actualidad*

- **Servidor en producción:** administro un VPS Ubuntu 24.04 (4 vCPU, 8 GB RAM) con Docker y EasyPanel, en producción desde marzo de 2026. Corre n8n, PostgreSQL, Redis y Supabase self-hosted, detrás de un reverse proxy con TLS automático.
- **Automatización de procesos administrativos:** diseñé y mantengo los workflows de facturación y cobranza. Generan ~29 remitos por mes en Zoho Books y mandan ~115 recordatorios de cobranza por WhatsApp, con 0 duplicados y 0 mensajes fallidos. Liberan unas 6 h por mes del área administrativa.
- **Migración a la API oficial de WhatsApp:** diagnostiqué la restricción del número causada por una integración no oficial (Evolution API) y migré el envío a la WhatsApp Business Cloud API con plantillas aprobadas por Meta.
- **Seguridad de bases de datos:** en una auditoría encontré un Supabase con el secreto JWT de demo y sin Row Level Security, que exponía tokens de acceso. Roté secretos y keys, activé RLS en 15 tablas y verifiqué los permisos.
- **Backups:** armé respaldos diarios automáticos de las bases a un storage externo (Backblaze B2) con rclone y cron, separados del proveedor de hosting.
- **Incidentes en producción:** resolví una caída total por presión de memoria (con recuperación de PostgreSQL sin pérdida de datos) y fallos recurrentes de DNS.

---

## Proyectos

| Proyecto | Qué es | Stack | Resultado |
|----------|--------|-------|-----------|
| [production-vps-infrastructure](https://github.com/rami-fresia/production-vps-infrastructure) | Infraestructura del servidor de producción: arquitectura, backups, seguridad e incidentes | Ubuntu · Docker · EasyPanel · Traefik · rclone | Base de todas las automatizaciones |
| [automatizacion-remitos](https://github.com/rami-fresia/automatizacion-remitos) | Generación mensual de remitos con candado anti-duplicado | n8n · Zoho Books API · Google Sheets · JS | ~29 remitos/mes, 0 duplicados |
| [automatizacion-cobranzas-whatsapp](https://github.com/rami-fresia/automatizacion-cobranzas-whatsapp) | Secuencia de recordatorios de cobro con el PDF del remito | n8n · Zoho Books · WhatsApp Cloud API (YCloud) | ~115 mensajes/mes, 0 fallidos |
| [instagram-metrics](https://github.com/rami-fresia/instagram-metrics) | Pipeline de métricas e informe online por cliente | n8n · Meta Graph API · Supabase · React | 24 cuentas sincronizadas a diario |
| [ccna-labs](https://github.com/rami-fresia/ccna-labs) | Bitácora de labs de Packet Tracer (predicción → verificación → conclusión) | Cisco IOS · Packet Tracer | Preparación CCNA 200-301 |

---

## En qué estoy ahora

- **CCNA 200-301:** curso de Jeremy's IT Lab y simulacros con Boson ExSim. Examen previsto para principios de 2027. Documento los labs en [ccna-labs](https://github.com/rami-fresia/ccna-labs).
- **Homelab:** convertí una notebook vieja en un servidor Linux para practicar administración de sistemas fuera de producción. Lo próximo: un NOC con Zabbix y Uptime Kuma.

---

## Stack técnico

**Sistemas e infraestructura**

<p>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=white" alt="Traefik" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/Backblaze%20B2-E21E29?style=for-the-badge&logo=backblaze&logoColor=white" alt="Backblaze B2" />
</p>

**Redes**

<p>
  <img src="https://img.shields.io/badge/Cisco%20IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco IOS" />
  <img src="https://img.shields.io/badge/TCP%2FIP-1F6FEB?style=for-the-badge" alt="TCP/IP" />
  <img src="https://img.shields.io/badge/VLAN%20%2F%20STP-1F6FEB?style=for-the-badge" alt="VLAN / STP" />
  <img src="https://img.shields.io/badge/Subnetting-1F6FEB?style=for-the-badge" alt="Subnetting" />
  <img src="https://img.shields.io/badge/DNS%20%2F%20DHCP-1F6FEB?style=for-the-badge" alt="DNS / DHCP" />
</p>

**Automatización e integraciones**

<p>
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/REST%20APIs-6F42C1?style=for-the-badge" alt="REST APIs" />
  <img src="https://img.shields.io/badge/Webhooks-6F42C1?style=for-the-badge" alt="Webhooks" />
  <img src="https://img.shields.io/badge/WhatsApp%20Cloud%20API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp Cloud API" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
</p>

**Bases de datos y herramientas**

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

---

## Formación

- **Tecnicatura Universitaria en Telecomunicaciones**, UTN (virtual): en curso, 2026 – 2028
- **Licenciatura en Seguridad Informática**, Universidad Siglo 21: 2 años cursados
- **Cisco CCNA 200-301**: en preparación

**Idiomas:** español nativo · inglés técnico (lectura fluida de documentación)
