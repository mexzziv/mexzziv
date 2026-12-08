<p align="center">
  <img src="assets/banner.svg" alt="Iván Márquez · Full Stack y Back-End PHP (Laravel)" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mexzziv/"><img src="https://img.shields.io/badge/LinkedIn-mexzziv-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ivan_me_2@hotmail.com"><img src="https://img.shields.io/badge/Correo-ivan__me__2%40hotmail.com-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white" alt="Correo" /></a>
  <a href="https://mexzziv.github.io"><img src="https://img.shields.io/badge/Portafolio-mexzziv.github.io-24292F?style=flat-square&logo=githubpages&logoColor=white" alt="Portafolio" /></a>
  <img src="https://img.shields.io/badge/Estado-buscando_empleo-2EA043?style=flat-square" alt="Buscando empleo" />
</p>

Llevo **más de 7 años** haciendo que sistemas reales aguanten tráfico real: un e-commerce que el 14 de febrero recibe **hasta 10 veces sus pedidos normales**, un operador móvil con **10,000 usuarios activos** y, hoy, una **plataforma POS multi-tenant** donde cada comercio cobra con su propia cuenta. Trabajo sobre todo con **PHP y Laravel**, y uso **agentes de IA** a diario con reglas claras: nada se integra sin pruebas y CI en verde.

```php
<?php

namespace Mexzziv;

final class IvanMarquez extends Developer
{
    public array $busco = ['Full Stack', 'Back-End', 'Tech Lead'];
    public string $modalidad = 'Remoto · o Toluca, Querétaro y CDMX';

    public function stack(): array
    {
        return [
            'diario'  => ['PHP 8', 'Laravel', 'MySQL', 'PostgreSQL', 'Redis', 'Docker'],
            'también' => ['Rails', 'FastAPI', 'Django', 'React Native', 'Next.js', 'TypeScript'],
            'ia'      => ['Claude Code', 'Codex', 'MCP', 'subagentes', 'skills propias'],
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
    <td align="center" width="20%"><h2>1,400+</h2><sub>commits míos en la<br/>plataforma POS</sub></td>
  </tr>
</table>

## 🔍 Casos de estudio

### 1 · El catálogo que se estrenó el día más pesado del año
**EnviaFlores · Laravel, MySQL, Redis**

- **Problema:** el e-commerce nuevo en Laravel salió a producción el **14 de febrero de 2026**, su día de mayor venta (de 100–200 pedidos normales a 1,000–1,200), y no tenía caché. El catálogo tardaba **2 s** en responder.
- **Qué hice:** rediseñé las consultas del catálogo, eliminé las N+1 y armé un caché por capas según qué tanto cambia cada dato: de **5 minutos** para lo que se mueve mucho a **30 días** para lo estable. Respeta precios y productos por estado, ciudad, fecha y hora.
- **Resultado:** respuesta promedio de **menos de 1 s**.

### 2 · Migrar Atención a Clientes sin tirar producción, con agentes de IA
**EnviaFlores · CakePHP → Laravel · Claude Code**

- **Problema:** 3 módulos internos de Atención a Clientes seguían en CakePHP, y algunas consultas de clientes y pedidos **tiraban producción**.
- **Qué hice:** lideré la migración como **tech lead y full stack** junto con un PM y el área usuaria. Usé **agentes de Claude Code** para analizar, implementar y revisar.
- **Resultado:** las consultas dejaron de caerse; las más pesadas responden en **1 a 5 s**.

### 3 · Que cada comercio cobre con su propia cuenta
**Plataforma POS SaaS · Laravel, PostgreSQL, React Native, Next.js**

- **Problema:** en un POS multi-tenant, el dinero de cada comercio tiene que llegar a su propia cuenta, sin mezclarse con el de nadie más.
- **Qué hice:** cada comercio conecta su **Mercado Pago con un botón (OAuth)** y cobra con QR, terminal Point o liga de pago. Sumé webhooks, reembolsos y conciliación por tenant, más **pruebas negativas** que confirman que nadie puede operar recursos ajenos.
- **Resultado:** el comercio conecta Mercado Pago en un solo paso desde la app, y cada cobro queda conciliado con su cuenta.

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
         : Plataforma POS SaaS multi-tenant
```

## 🛠️ Herramientas

<p>
  <img src="https://skillicons.dev/icons?i=php,laravel,ruby,rails,py,fastapi,django,nodejs&theme=dark" alt="Back-end" /><br/>
  <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,vue&theme=dark" alt="Front-end y móvil" /><br/>
  <img src="https://skillicons.dev/icons?i=mysql,postgres,redis,docker,aws,githubactions,gitlab,linux,nginx&theme=dark" alt="Datos e infraestructura" />
</p>

**También:** PHPUnit · RSpec · Pytest · Playwright · k6 · Locust · Sentry · OpenAPI · Jira y Scrum · Claude Code · Codex · MCP · Whisper · Blender.

## 🧪 Laboratorio (lo que construyo fuera del trabajo)

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/estudio-titanic.jpg" alt="Miniatura 3D del Titanic en estilo voxel" /><br/>
      <b>🎬 Estudio de documentales 3D</b><br/>
      <sub>Un guion se convierte en un documental animado en Blender para el canal <a href="https://www.youtube.com/@platicandola4835">PlaticandoLA</a>. Escribí 6 skills de Claude Code, la ficha de época que bloquea los anacronismos, mapas con geografía real y la revisión automática de tomas.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/estudio-luna.jpg" alt="Miniatura 3D de una escena nocturna en el mar" /><br/>
      <b>📊 Pulso MX</b><br/>
      <sub>Análisis de datos públicos de INEGI y datos.gob.mx con un servidor MCP propio sobre DuckDB. Cada subagente usa el modelo más barato que hace bien su tarea. En curso.</sub>
    </td>
  </tr>
</table>

- **📈 Bot de trading para Polymarket** (Python, autor de 120 commits): arquitectura hexagonal, modos backtest, paper y live, y optimización con algoritmos genéticos.
- **🎙️ Clonación de voz** (F5-TTS, Whisper): modelo en español con acento mexicano y un pipeline que elige la mejor toma y masteriza a -16 LUFS. En curso.
- **🖥️ Servidor casero** con Linux, Docker, SSH y VPN con Tailscale.

> La mayor parte de mi código vive en repositorios privados de empresas y de la organización CodeWave Innovations. Con gusto lo muestro en una entrevista.

<details>
<summary><b>🇺🇸 In English</b></summary>

<br>

**Full Stack / Back-End Developer** (PHP/Laravel, Ruby on Rails, Python/FastAPI, TypeScript) with **7+ years** in production: e-commerce, ERPs, fintech, telecom and multi-tenant POS.

- **EnviaFlores (2023–2026):** helped migrate the storefront from CakePHP to Laravel. It went live on Valentine's Day, with peaks of 1,000–1,200 orders a day, and I designed its catalog cache (2 s → under 1 s). Led the migration of 3 customer-service modules with Claude Code agents.
- **Earlier:** Rails back-end for a mobile carrier (~10,000 active users, 85–90 % RSpec coverage), tech lead of 5 developers at a fintech, technical reference on an automotive ERP.
- **Now:** main author (1,400+ commits) of a multi-tenant POS SaaS with per-tenant payments, CFDI invoicing, OpenAPI contracts, Playwright, k6 and self-hosted CI.

</details>

<p align="center"><sub>Estado de México · Español nativo · Inglés técnico de lectura · ¿Platicamos? <a href="mailto:ivan_me_2@hotmail.com">ivan_me_2@hotmail.com</a></sub></p>
