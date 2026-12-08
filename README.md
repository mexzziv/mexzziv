<div align="center">

# Hola, soy Iván Márquez 👋

### Desarrollador Full Stack · Back-End PHP (Laravel) · Python y Rails · SaaS multi-tenant, e-commerce y POS · Desarrollo con agentes de IA

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=2F81F7&center=true&vCenter=true&width=760&lines=Full+Stack+%2F+Back-End+%C2%B7+7%2B+a%C3%B1os+en+producci%C3%B3n;Laravel+%C2%B7+Rails+%C2%B7+FastAPI+%C2%B7+React+Native+%C2%B7+Next.js;E-commerce+con+picos+de+1%2C200+pedidos+al+d%C3%ADa;Agentes+de+IA%3A+del+issue+al+PR+con+CI+en+verde" alt="Typing SVG" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mexzziv/)
[![Portafolio](https://img.shields.io/badge/Portafolio-mexzziv.github.io-24292F?style=for-the-badge&logo=githubpages&logoColor=white)](https://mexzziv.github.io)
![Ubicación](https://img.shields.io/badge/Estado_de_M%C3%A9xico-Disponible_para_remoto-2EA043?style=for-the-badge&logo=googlemaps&logoColor=white)

</div>

---

## 🚀 Sobre mí

Desarrollador con formación en **Ingeniería en Sistemas Computacionales** y **más de 7 años construyendo software en producción** (desde 2019; mis primeros sistemas a la medida fueron en 2016): **e-commerce, ERPs, fintech, telecomunicaciones y puntos de venta multi-tenant**.

- 💐 **EnviaFlores.com (2023–2026):** backend del e-commerce de flores más conocido de México. Participé en la **migración de CakePHP a Laravel**, diseñé el **caché del catálogo** (respuesta de **2 s a menos de 1 s**) y lideré la migración de los módulos de **Atención a Clientes** como tech lead en formación.
- 🏢 Antes: **referente técnico** en el ERP de Grupo Panamotors, **backend en Rails** para Betterware Connect (~10,000 usuarios activos) y **líder técnico de 5 desarrolladores** en una fintech.
- 🧾 Hoy: **autor principal de una plataforma POS SaaS multi-tenant** (1,400+ commits): Laravel, React Native, Next.js y FastAPI, con pagos, CFDI e IA.
- 🤖 **Trabajo con agentes de IA todos los días** (Claude Code, antes Codex): flujos de issue a PR con validación, skills propias, servidores MCP y enrutamiento de modelos por costo.
- 🧪 Me importa la evidencia: pruebas automatizadas, contratos OpenAPI, CI, pruebas de carga y seguridad multi-tenant.

---

## 🤖 Cómo trabajo con IA

Uso la IA como un **equipo con reglas**, no como autocompletado. Así se lleva un cambio en la plataforma POS:

```mermaid
flowchart LR
  I["📋 Issue"] --> B["🌿 Rama dedicada"]
  B --> A["🤖 Agente implementa<br/>+ pruebas"]
  A --> T["🧪 Prueba negativa<br/>cross-tenant"]
  T --> O["📜 Contrato OpenAPI<br/>backend · app · panel"]
  O --> P["🔀 PR con Closes #N"]
  P --> C{"✅ CI verde<br/>(runner propio)"}
  C -->|Falla| A
  C -->|Pasa| V["🏷️ pr:validated<br/>+ revisión humana"]
  V --> M["🏁 Merge"]
```

| Qué hago | Cómo lo hago |
|---|---|
| **Migraciones con agentes en producción** | En EnviaFlores migré 3 módulos de Atención a Clientes de CakePHP a Laravel con **Claude Code**. Las consultas de clientes y pedidos que antes tiraban la base quedaron en **1 a 5 s** las más pesadas. |
| **Flujo issue → PR auditable** | Cada PR explica el bug, la prueba que lo cubre y el riesgo residual. La etiqueta `pr:validated` solo se pone con GitHub Actions en verde. Los cambios de permisos, pagos o inventario llevan **pruebas negativas entre tenants**. |
| **Enrutamiento de modelos por costo** | En mi laboratorio de datos el agente analista usa **Sonnet** y los de ingesta, verificación y documentación usan **Haiku**. El trabajo pesado corre en local y Claude solo orquesta. |
| **Skills propias para Claude Code** | Escribí 6 skills para un estudio de documentales 3D: guion verificado con fuentes, revisión de storyboard, revisión previa al render, miniaturas, pulido de modelos y paquete de publicación por red. |
| **Servidores MCP** | Servidor MCP propio sobre **DuckDB** para consultar datos de INEGI y datos.gob.mx desde Claude, con una CLI para no gastar tokens en lo que se resuelve en local. |
| **LLMs dentro de productos** | Proveedor de LLM intercambiable en el POS (incluye el nivel gratuito de **Gemini**), chat de ventas y atención por **WhatsApp** con IA en EnviaFlores. |

> La IA me hace más rápido. Las pruebas, la revisión y la evidencia son lo que hace confiable el resultado.

---

## 🛠️ Stack técnico

**Back-End**

![PHP](https://img.shields.io/badge/PHP_8-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![CakePHP](https://img.shields.io/badge/CakePHP-D33C43?style=flat-square&logo=cakephp&logoColor=white)
![Ruby on Rails](https://img.shields.io/badge/Ruby_on_Rails-CC0000?style=flat-square&logo=rubyonrails&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white)

**Front-End y móvil**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React Native](https://img.shields.io/badge/React_Native_%2F_Expo-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Vue](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)

**Bases de datos**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)

**DevOps, cloud y calidad**

![Docker](https://img.shields.io/badge/Docker_%2F_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white)
![PHPUnit](https://img.shields.io/badge/PHPUnit-3C9CD7?style=flat-square&logo=php&logoColor=white)
![RSpec](https://img.shields.io/badge/RSpec-CC0000?style=flat-square&logo=ruby&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)
![Locust](https://img.shields.io/badge/Locust-2C8C3C?style=flat-square)
![Jira](https://img.shields.io/badge/Jira_%2F_Scrum-0052CC?style=flat-square&logo=jira&logoColor=white)

**Inteligencia artificial**

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white)
![Agentes](https://img.shields.io/badge/Agentes_y_subagentes-6E40C9?style=flat-square)

---

## 💼 Experiencia

| Periodo | Puesto | Empresa |
|---|---|---|
| 05/2023 – 11/2026 | **Desarrollador Back-End / Full Stack** · tech lead en formación | EnviaFlores.com |
| 04/2022 – 04/2023 | **Desarrollador Full Stack** · referente técnico | Grupo Panamotors |
| 05/2021 – 03/2022 | **Desarrollador Back-End** (Ruby on Rails) | Betterware Connect |
| 07/2019 – 04/2021 | **Líder técnico** (equipo de 5) | Capital y Fondeo |
| 10/2016 – 05/2017 | Encargado del área de sistemas | Grupo AGM |
| 02/2016 – 08/2016 | Desarrollador (prácticas profesionales) | CAPA Atlacomulco |

**EnviaFlores.com** · PHP, Laravel, CakePHP, MySQL, Redis, AWS · Scrum
- Sistema con **100 a 200 pedidos diarios** y picos de **1,000 a 1,200** el 14 de febrero y el 10 de mayo.
- Participé en la **migración del e-commerce de CakePHP a Laravel** (equipo de 5 desarrolladores back-end): búsqueda, precios, orden y filtrado de productos por estado y ciudad, y activación de productos por fecha y hora.
- Diseñé el **caché del catálogo** del sistema nuevo: corregí consultas N+1 y guardé por partes según su rotación (de 5 minutos a 30 días). El tiempo de respuesta bajó de **2 s a menos de 1 s** en promedio.
- Lideré la **migración de los 3 módulos de Atención a Clientes** de CakePHP a Laravel, como tech lead y full stack, junto con un PM y el cliente interno. Trabajé con **agentes de Claude Code** desde junio de 2026.
- Colaboré en un **chat con IA por WhatsApp** para venta y atención automática, en pruebas de carga con Locust y en revisión de código.

**Grupo Panamotors** · PHP, Laravel, Python, Django, MySQL, AWS
- ERP de una agencia automotriz con **60 a 80 usuarios**, 3 sucursales, taller y sitio web.
- Construí los módulos de **inventario de autos y reportes**, y mejoré los reportes en PDF.
- Participé en la **migración del ERP de Laravel a Django** (30 % ya en uso cuando salí).
- Como referente técnico, mejoré las prácticas de código y dejé la base para pruebas y regresión.

**Betterware Connect** · Ruby on Rails, RSpec, FactoryBot, AWS, GitLab
- Microsistemas de un operador móvil: ERP, integración con **Altan Redes** (altas, portabilidad, planes, recargas, cobertura y consumo), conexión con Betterware y envío a **buró de crédito**.
- **~100 clientes nuevos al día** y **~10,000 usuarios activos**.
- **Cobertura de pruebas de ~85–90 %** con RSpec en modelos, controladores, jobs y policies. APIs JSON entre microservicios.

**Capital y Fondeo** · PHP, Laravel, MySQL · Scrum / Jira
- Dirigí a **5 desarrolladores junior**. Pasé los sistemas de **PHP puro a Laravel** y rediseñé la base de datos.
- Sistema de pólizas de gastos funerarios y bases de una **fintech desde cero**.
- Pagos con **Stripe, Mercado Pago, Openpay y BBVA**. Verificación en 2 pasos y primer contacto por WhatsApp con **Twilio, MessageBird y Vonage**.
- **Autollenado de datos con la CURP**: el cliente ya no captura a mano nombre ni edad.

---

## 🧩 Proyectos destacados

> La mayoría vive en **repositorios privados** (organización CodeWave Innovations). Con gusto muestro código, arquitectura y demos en una entrevista.

### 🧾 Plataforma POS SaaS multi-tenant · 2026
`Laravel` `PostgreSQL` `Redis` `React Native / Expo` `Next.js` `FastAPI` `Docker` `GitHub Actions`

Punto de venta para comercios y restaurantes, con app móvil, panel web multi-tenant y microservicio de analítica e IA. Proyecto de equipo con **2,100+ commits; soy el autor principal con 1,400+**.

- **Pagos por tenant:** cada comercio conecta su **Mercado Pago con un botón (OAuth)** y cobra con QR, terminal Point o liga de pago. Incluye webhooks, reembolsos y conciliación.
- **Negocio completo:** inventario con conciliación y alertas, **facturación CFDI** con autofactura pública, crédito, cupones y campañas, órdenes de trabajo y **reservas públicas** con anticipo y confirmación por **WhatsApp**.
- **Experiencia en tienda:** pantalla para el cliente en un segundo monitor, **local y sin internet**.
- **Analítica e IA:** comparativo contra negocios similares por municipio (catálogo completo de **INEGI**) y proveedor de **LLM intercambiable**.
- **Calidad y seguridad:** contratos OpenAPI en las 3 capas, pruebas E2E con Playwright, pruebas de carga con **k6** (condiciones de carrera en stock), runner de CI propio, límites de peticiones en endpoints públicos y pruebas negativas entre tenants.

### 🎬 Estudio de documentales 3D con IA · 2026
`Python` `Blender` `JavaScript` `Whisper` `Claude Code` `FFmpeg`

Motor que convierte un guion en un **documental animado en 3D voxel** para el canal [PlaticandoLA](https://www.youtube.com/@platicandola4835). Mis aportes al proyecto de equipo:

<p align="center">
  <img src="assets/estudio-titanic.jpg" alt="Miniatura 3D: el Titanic en estilo voxel" width="49%" />
  <img src="assets/estudio-luna.jpg" alt="Miniatura 3D: escena nocturna en el mar" width="49%" />
  <br><sub>Miniaturas renderizadas por el motor con Blender.</sub>
</p>

- **Guion técnico como fuente de verdad:** escenas, planos, ángulos, coreografía y sonido se leen del guion y se ejecutan en Blender.
- **Ficha de contexto por época:** filtra modelos anacrónicos (sin barcos modernos en 1912) y adapta vestuario, interiores y ciudades.
- **Mapas con geografía real:** costas de Natural Earth y 10,000 lugares en coordenadas reales. Si no encuentra un lugar, avisa en vez de inventarlo.
- **Revisión automática de tomas** antes del render (cuadros vacíos, cámara tapada, objetos sin modelo) y 6 skills de Claude Code para todo el flujo.

### 📈 Bot de trading algorítmico · 2026
`Python` `asyncio` `WebSockets` `Docker` `Arquitectura hexagonal`

Bot para mercados de predicción de Polymarket. **Autor principal (120 commits)**.
- Arquitectura hexagonal con modos **backtest, paper y live**, estrategia desacoplada del motor.
- Feeds de precios en tiempo real, clúster de workers de investigación con dashboard y **optimización de parámetros con algoritmos genéticos**.

### 📊 Pulso MX · Laboratorio de datos públicos · en curso
`Python` `DuckDB` `MCP` `Claude Code`

Análisis de datos de **INEGI y datos.gob.mx** con agentes: servidor MCP propio, subagentes por rol y modelo, y una CLI para correr todo en local. Primer análisis: la brecha digital en México de 2020 a 2025.

### 🛒 Otros
- **Store API** (Rails 8, PostgreSQL, JWT, RSpec, Docker): API REST de tiendas con dueños, empleados y autenticación por token.
- **Tienda Fácil** (Rails): punto de venta en la nube, antecesor de la plataforma POS.
- **Clonación de voz** (F5-TTS, Whisper): afinado de un modelo en español con acento mexicano y un pipeline que genera, elige la mejor toma y masteriza a -16 LUFS. Experimento en curso.
- **Servidor casero** con Linux, Docker, SSH y VPN con Tailscale.

---

## 🎓 Educación

- **Ingeniería en Sistemas Computacionales**, Instituto Universitario del Estado de México (2011–2014). Titulación en trámite.

## 🌎 Idiomas

- Español: nativo.
- Inglés: leo documentación técnica sin traductor; conversación en nivel básico-intermedio.

---

<details>
<summary><b>🇺🇸 English summary</b></summary>

<br>

**Full Stack / Back-End Developer** (PHP/Laravel, Ruby on Rails, Python/FastAPI, TypeScript) with **7+ years** shipping e-commerce, ERPs, fintech and multi-tenant POS systems.

At **EnviaFlores.com** (2023–2026) I helped migrate the storefront from CakePHP to Laravel (peaks of 1,000–1,200 orders a day), designed the catalog cache (2 s → under 1 s) and led the migration of the customer-service modules with Claude Code agents. Before that: technical reference on an automotive ERP, Rails back-end for a mobile carrier (~10,000 active users, ~85–90 % RSpec coverage) and tech lead of a 5-person team at a fintech.

Today I'm the main author (1,400+ commits) of a multi-tenant POS SaaS: Laravel, React Native, Next.js and FastAPI, with per-tenant Mercado Pago payments, CFDI invoicing, OpenAPI contracts, Playwright, k6 and self-hosted CI. I work with AI agents daily: issue-to-PR workflows with independent validation, custom Claude Code skills, MCP servers and cost-based model routing.

</details>

<div align="center">

### 📫 ¿Hablamos?

**Abierto a oportunidades** como Full Stack, Back-End o Tech Lead, de preferencia remoto.

[![LinkedIn](https://img.shields.io/badge/Conectemos_en_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mexzziv/)
[![Portafolio](https://img.shields.io/badge/Ver_portafolio-24292F?style=for-the-badge&logo=githubpages&logoColor=white)](https://mexzziv.github.io)

</div>
