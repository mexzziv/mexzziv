<p align="center">
  <img src="assets/banner.svg" alt="Iván Márquez · Full Stack y Back-End PHP (Laravel)" width="100%" />
</p>

<p align="center">
  <a href="https://mexzziv.github.io"><img src="https://img.shields.io/badge/%E2%96%B6%20Ver%20mi%20portafolio-mexzziv.github.io-FF8A3D?style=for-the-badge&labelColor=0B0D10" alt="Ver mi portafolio" /></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mexzziv/"><img src="https://img.shields.io/badge/LinkedIn-mexzziv-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ivan_me_2@hotmail.com"><img src="https://img.shields.io/badge/Correo-ivan__me__2%40hotmail.com-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white" alt="Correo" /></a>
  <img src="https://img.shields.io/badge/Estado-buscando_empleo-2EA043?style=flat-square" alt="Buscando empleo" />
</p>

Llevo **más de 7 años** haciendo que sistemas reales aguanten tráfico real: un e-commerce que el 14 de febrero recibe **hasta 10 veces sus pedidos normales**, un operador móvil con **10,000 usuarios activos** y, hoy, el **SaaS multi-tenant de un cliente** donde cada comercio cobra con su propia cuenta. Trabajo sobre todo con **PHP y Laravel**, y ahora me especializo en **seguridad de aplicaciones** y **análisis de datos**.

Trabajo con **Claude Code como equipo de agentes**: escribo mis propios **servidores MCP**, **subagentes** y **skills**, y las reglas que no se pueden saltar. La IA ejecuta; yo diseño y verifico. Nada se integra sin pruebas y CI en verde.

```php
<?php

namespace Mexzziv;

final class IvanMarquez extends Developer
{
    public array $busco = ['Back-End', 'Full Stack', 'Tech Lead', 'AppSec'];
    public string $modalidad = 'Remoto · o Toluca, Querétaro y CDMX';

    public function stack(): array
    {
        return [
            'diario'  => ['PHP 8', 'Laravel', 'MySQL', 'PostgreSQL', 'Redis', 'Docker'],
            'también' => ['Rails', 'FastAPI', 'Django', 'React Native', 'Next.js', 'TypeScript'],
            'ia'      => ['Claude Code', 'Codex', 'servidores MCP propios', 'subagentes', 'skills propias'],
            'appsec'  => ['OWASP', 'CVSS', 'pentest web', 'multi-tenant', 'SSRF', 'IDOR'],
        ];
    }

    public function reglas(): array
    {
        return [
            'Si no tiene prueba, no está terminado.',
            'Un tenant nunca ve datos de otro, y hay una prueba que lo demuestra.',
            'Primero se mide, luego se optimiza.',
            'La IA propone; el CI y una persona deciden.',
        ];
    }
}
```

## 📊 En números

<table>
  <tr>
    <td align="center" width="20%"><h2>1,200</h2><sub>pedidos en un día pico<br/>en EnviaFlores</sub></td>
    <td align="center" width="20%"><h2>2 s → &lt;1 s</h2><sub>respuesta del catálogo<br/>tras mi rediseño de caché</sub></td>
    <td align="center" width="20%"><h2>10,000</h2><sub>usuarios activos<br/>en Betterware Connect</sub></td>
    <td align="center" width="20%"><h2>85–90 %</h2><sub>cobertura de pruebas<br/>con RSpec</sub></td>
    <td align="center" width="20%"><h2>10</h2><sub>vulnerabilidades corregidas<br/>en el SaaS de un cliente</sub></td>
  </tr>
</table>

## 🔐 Seguridad de aplicaciones · [`appsec-lab`](https://github.com/mexzziv/appsec-lab)

Reproduzco vulnerabilidades encontradas en sistemas de clientes, con código nuevo y datos ficticios: app vulnerable, exploit, corrección, tests en ambos modos y reporte con CVSS/CWE.

- **Lab 01 · Multi-tenant breaker:** cuatro fugas entre tenants en un SaaS Laravel (contexto sin resolver, jobs en cola, IDOR, escalada con `exists:`). El CI exige **4/4 exploits antes de la corrección y 0/4 después**.
- **[Casos de clientes anonimizados](https://github.com/mexzziv/appsec-lab/tree/main/casos):** pentest interno con 10 hallazgos corregidos y diseño de controles (SSRF con DNS rebinding, inyección de fórmulas, LLM, PCI DSS SAQ-A).

## 🤖 Cómo trabajo con Claude

| Pieza | Cómo la uso |
|---|---|
| **Claude Code** | Mi entorno diario: los agentes investigan, implementan y documentan bajo reglas que yo defino |
| **Servidores MCP propios** | `inegi`, `datosgob` y `pulso`: acceso *controlado* a APIs, catálogos y SQL de solo lectura |
| **Subagentes** | Cada tarea con el modelo más barato que la hace bien: analista con Sonnet; ingesta, verificación y documentación con Haiku |
| **Skills y `CLAUDE.md`** | El dominio por escrito: 6 skills del estudio 3D, orquestación de datos y reglas como "nunca exponer datos de clientes" |
| **Permisos y revisión** | El agente no puede leer `.env`; reviso lo que propone (los CVSS iniciales del AppSec Lab estaban mal y los corregí) y los commits llevan `Co-Authored-By: Claude` |

## 🔍 Casos de estudio

### 1 · El catálogo que se estrenó el día más pesado del año
<img align="right" width="340" src="assets/cover-enviaflores.svg" alt="Gráfica: 150 pedidos en un día normal contra 1,200 el 14 de febrero; catálogo de 2 s a menos de 1 s" />

**EnviaFlores · Laravel, MySQL, Redis**

- **Problema:** el e-commerce nuevo en Laravel salió a producción el **14 de febrero de 2026**, su día de mayor venta (de 100–200 pedidos normales a 1,000–1,200), y no tenía caché. El catálogo tardaba **2 s** en responder.
- **Qué hice:** rediseñé las consultas del catálogo, eliminé las N+1 y armé un caché por capas según qué tanto cambia cada dato: de **5 minutos** para lo que se mueve mucho a **30 días** para lo estable. Respeta precios y productos por estado, ciudad, fecha y hora.
- **Resultado:** respuesta promedio de **menos de 1 s**.

<br clear="right"/>

### 2 · Migrar Atención a Clientes sin tirar producción, con agentes de IA
**EnviaFlores · CakePHP → Laravel · Claude Code**

- **Problema:** 3 módulos internos de Atención a Clientes seguían en CakePHP, y algunas consultas de clientes y pedidos **tiraban producción**.
- **Qué hice:** lideré la migración como **tech lead y full stack** junto con un PM y el área usuaria. Usé **agentes de Claude Code** para analizar, implementar y revisar.
- **Resultado:** las consultas dejaron de caerse; las más pesadas responden en **1 a 5 s**.

### 3 · Que cada comercio cobre con su propia cuenta
<img align="right" width="340" src="assets/cover-pos.svg" alt="Ilustración del punto de venta: ticket cobrado y comercios aislados" />

**Cliente A (confidencial) · SaaS de punto de venta multi-tenant**

- **Problema:** en un POS multi-tenant, el dinero de cada comercio tiene que llegar a su propia cuenta, sin mezclarse con el de nadie más.
- **Qué hice:** cada comercio conecta su propia cuenta de cobro con **OAuth**, con webhooks, reembolsos y conciliación por tenant, más **pruebas negativas** que confirman que nadie puede operar recursos ajenos. También hice un **pentest interno** con 10 hallazgos corregidos.
- **Resultado:** cada cobro queda conciliado con la cuenta de su comercio, y las ventas concurrentes pasaron del **37 % al 100 %** de éxito tras corregir una condición de carrera.

<br clear="right"/>

<details>
<summary><b>Más casos: telecom en Rails y fintech</b></summary>

### 4 · Un operador móvil sobre Ruby on Rails
**Betterware Connect · Rails, RSpec, AWS**

Microsistemas para altas con número nuevo o portado, planes, recargas, cobertura y consumo de datos con **Altan Redes**, además de envío a buró de crédito. Unos **100 clientes nuevos al día**, cerca de **10,000 activos** y **85–90 % de cobertura** con RSpec y FactoryBot.

### 5 · Una fintech desde cero, con un equipo de 5
**Capital y Fondeo · Laravel, Scrum**

Dirigí a **5 desarrolladores junior**, pasamos los sistemas de PHP puro a Laravel y rediseñamos la base de datos. Integré pagos con **Stripe, Mercado Pago, Openpay y BBVA**, verificación en 2 pasos con Twilio, MessageBird y Vonage, y el **autollenado de datos con la CURP**: el cliente ya no captura a mano su nombre ni su edad.

</details>

## 🧭 Trayectoria

```mermaid
timeline
    2016 : CAPA Atlacomulco · plataforma de expedientes clínicos
         : Grupo AGM · encargado de sistemas en 3 sucursales
    2019 : Capital y Fondeo · líder técnico de 5 devs
    2021 : Betterware Connect · back-end en Rails
    2022 : Grupo Panamotors · ERP de 3 sucursales, de Laravel a Django
    2023 : EnviaFlores · migración del e-commerce a Laravel
    2026 : EnviaFlores · tech lead en formación
         : SaaS multi-tenant para clientes
         : Transición a AppSec y análisis de datos
```

## 🛠️ Herramientas

<p>
  <img src="https://skillicons.dev/icons?i=php,laravel,ruby,rails,py,fastapi,django,nodejs&theme=dark" alt="Back-end" /><br/>
  <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,vue&theme=dark" alt="Front-end y móvil" /><br/>
  <img src="https://skillicons.dev/icons?i=mysql,postgres,redis,docker,aws,githubactions,gitlab,linux,nginx&theme=dark" alt="Datos e infraestructura" />
</p>

**Seguridad:** OWASP Top 10 · CVSS · pentest web (IDOR, SSRF, control de acceso) · hardening · PCI DSS SAQ-A.

**También:** PHPUnit · RSpec · Pytest · Playwright · k6 · Locust · Sentry · OpenAPI · Jira y Scrum · Claude Code · Codex · MCP · Whisper · Blender.

## 🧪 Laboratorio · lo que construyo por mi cuenta

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/estudio-titanic-mapa.jpg" alt="Mapa de cubos con la ruta del Titanic: Southampton, Cherburgo, Queenstown y Nueva York" />
      <h3>🎬 Estudio de documentales 3D</h3>
      <p>Escribo un guion técnico (escenas, planos, cámara y sonido) y el motor lo convierte en un documental animado en Blender para <a href="https://www.youtube.com/@platicandola4835">PlaticandoLA</a>.</p>
      <ul>
        <li><b>6 documentales</b> renderizados, de 9 a 12 minutos cada uno</li>
        <li>Mapas con <b>10,000 lugares reales</b>: si no encuentra uno, avisa en vez de inventarlo</li>
        <li>Ficha de época: <b>sin barcos modernos en 1912</b></li>
        <li><b>2,812 modelos</b> convertidos a cubos y 6 skills de Claude Code</li>
      </ul>
      <sub><code>Python</code> <code>Blender</code> <code>Whisper</code> <code>FFmpeg</code></sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/cover-bot.svg" alt="Ilustración de velas de BTC con 71 % de acierto en 31 operaciones" />
      <h3>📈 Bot de trading para Polymarket</h3>
      <p>Mercados de 5 minutos: “¿BTC cerrará arriba de cierto precio?”. Soy el autor principal (120 commits).</p>
      <ul>
        <li>Momentum en <b>1, 3 y 15 minutos</b> con datos de Binance en tiempo real</li>
        <li><b>Algoritmo genético</b> que reajusta los parámetros en caliente</li>
        <li><b>71 % de acierto en 31 operaciones</b> (53.7 h, 644 ciclos). Es una muestra chica y lo documento así</li>
        <li>Red neuronal de 16 variables para mercados de clima</li>
      </ul>
      <sub><code>Python</code> <code>asyncio</code> <code>FastAPI</code> <code>WebSockets</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/cover-pulso.svg" alt="Terminal con el estado de Pulso MX: fuentes INEGI y datos.gob.mx, DuckDB y agentes" />
      <h3>📊 <a href="https://github.com/mexzziv/pulso-mx">Pulso MX</a></h3>
      <p>Laboratorio de datos públicos de México. Es mi puente del back-end al análisis de datos. <a href="https://mexzziv.github.io/pulso-mx/dashboard/fase1/">Dashboard en vivo</a>.</p>
      <ul>
        <li><b>3 servidores MCP propios</b> (<code>inegi</code>, <code>datosgob</code>, <code>pulso</code>) y skills de orquestación</li>
        <li>Analista con <b>Sonnet</b>; ingesta, verificación y documentación con <b>Haiku</b></li>
        <li>Microdatos de la <b>Encuesta Intercensal 2025 de INEGI</b></li>
        <li>Primer análisis publicado: la brecha digital municipal, 2020–2025</li>
      </ul>
      <sub><code>Python</code> <code>DuckDB</code> <code>MCP</code> <code>Claude Code</code></sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/cover-voz.svg" alt="Onda de audio y 3 tomas, con la toma B elegida" />
      <h3>🎙️ Clonación de voz</h3>
      <p>Un modelo de voz en español con acento mexicano para automatizar un podcast, con el consentimiento de cada voz.</p>
      <ul>
        <li>Afinado de F5-TTS en 2 etapas: <b>acento mexicano</b> (8,559 pasos) y luego <b>mi voz</b></li>
        <li>Genera <b>3 tomas por párrafo</b> y Whisper elige la mejor</li>
        <li>Limpieza de voz y masterizado a <b>−16 LUFS</b></li>
        <li>Lección: un micrófono Bluetooth graba a ~3 kHz y arruina el dataset</li>
      </ul>
      <sub><code>Python</code> <code>F5-TTS</code> <code>Whisper</code> <code>CUDA</code></sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/estudio-casco.jpg" width="32%" alt="Casco del Titanic con letreros de placas dobladas y remaches" />
  <img src="assets/estudio-volcan.jpg" width="32%" alt="Volcán de cubos con cráter, magma y burbujas de gas" />
  <img src="assets/estudio-bermudas.jpg" width="32%" alt="Barco de cubos en el mar del Triángulo de las Bermudas" />
  <br><sub>Cuadros reales de los documentales, renderizados por el motor.</sub>
</p>

> La mayor parte de mi código vive en repositorios privados de empresas y clientes. Los clientes actuales aparecen de forma anónima.

<details>
<summary><b>🇺🇸 In English</b></summary>

<br>

**Back-End / Full Stack Developer moving into AppSec** (PHP/Laravel, Ruby on Rails, Python/FastAPI, TypeScript) with **7+ years** in production: e-commerce, ERPs, fintech, telecom and multi-tenant POS.

- **EnviaFlores (2023–2026):** helped migrate the storefront from CakePHP to Laravel. It went live on Valentine's Day, with peaks of 1,000–1,200 orders a day, and I designed its catalog cache (2 s → under 1 s). Led the migration of 3 customer-service modules with Claude Code agents.
- **Earlier:** Rails back-end for a mobile carrier (~10,000 active users, 85–90 % RSpec coverage), tech lead of 5 developers at a fintech, technical reference on an automotive ERP.
- **Now:** co-lead developer of a client's multi-tenant POS SaaS (confidential): per-tenant payments, an internal pentest with 10 fixed findings, OpenAPI contracts, k6 and self-hosted CI.
- **Moving into application security and data:** [appsec-lab](https://github.com/mexzziv/appsec-lab) (real vulnerability classes reproduced with exploit, fix, tests and a CVSS report) and [pulso-mx](https://github.com/mexzziv/pulso-mx) (Mexican open data with custom MCP servers, subagents and skills). Built with Claude Code as an agent team, always verified by tests and CI.

</details>

<p align="center"><sub>Estado de México · Español nativo · Inglés técnico de lectura · ¿Platicamos? <a href="mailto:ivan_me_2@hotmail.com">ivan_me_2@hotmail.com</a></sub></p>
