<h1 align="center">Emmanuel Campos</h1>
<h3 align="center">Ingeniero de Software Full Stack · AI-First</h3>

<p align="center">
  Soy ingeniero de software full stack con enfoque AI-First. He trabajado en banca, en sistemas internos llevados a producción y en soluciones con agentes de IA, y hoy desarrollo con IA en Novacomp. Costa Rica 🇨🇷
</p>

<p align="center">
  <a href="https://emmanuelcampos.ecnexasoft.site"><img src="https://img.shields.io/badge/Portafolio-0E0E0E?style=for-the-badge" alt="Portafolio"/></a>
  <a href="https://www.linkedin.com/in/emmanuelcampos5"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:emmanuelcampos2111@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

### Sobre mí

- **Junior Developer Intern en Novacomp, AI Office** (virtual, desde nov 2026): desarrollo de soluciones de software con IA, aplicando *spec-driven development* y gobernando la implementación hecha con IA.
- **AI Apprentice en Novacomp** (Nova AI Apprentice Program, jul a nov 2026): agentes de IA, RAG, servidores MCP y LangGraph con enfoque AI-First.
- **Analista Programador Pasante y Junior en CR ATESA Software** (2024–2025): migración del flujo de crédito personal y prendario de **Banco Davivienda** a BPM Ultimus, con APIs REST en C# y .NET sobre microservicios.
- Dos sistemas internos en .NET (permisos y vacaciones, cuentas por cobrar) **llevados a producción** sobre IIS, desde el levantamiento de requerimientos.

### Cómo trabajo

1. **Especifico** — requerimientos, arquitectura, plan por fases y ADR antes de escribir código (*spec-driven development*).
2. **Gobierno a la IA** — la IA implementa sobre esas especificaciones; yo reviso, corrijo y decido qué entra.
3. **Entrego y observo** — despliego con pruebas y vuelta atrás automática si algo falla, y reviso cómo se comporta en producción.

---

### Proyectos destacados

#### 🤖 AgenteAutonomo — Equipo autónomo de ingeniería de software
Seis agentes especializados (Product → Architecture → Developer → Security → Testing → Reviewer) que convierten un requerimiento en lenguaje natural en código listo para probar, con retroceso automático entre etapas y *human-in-the-loop* ante riesgos críticos. Proyecto en equipo: implementé las compuertas de seguridad, la observabilidad, la suite adversarial y la UI web.

`Python` `FastAPI` `LangGraph` `RAG` `MCP` `Langfuse`

#### 🧭 devhub — Mi centro de trabajo diario
Mi página de trabajo diaria: registro de las actividades del día con **exportación a Excel** sobre la plantilla que me piden en el trabajo, revisión contra la jornada de 9.5 h (total, huecos y choques), calendario, fichas de proyecto, notas y *snippets* con botón de copiar. React 19 y una API en .NET 10 sobre PostgreSQL, con login de GitHub por invitación y despliegue automático que vuelve atrás si falla la comprobación de salud. **[Ver en vivo ↗](https://devhub.ecnexasoft.site)** (acceso por invitación).

`React 19` `TypeScript` `Tailwind 4` `Vite` `Vitest` `.NET 10` `ASP.NET Core` `PostgreSQL` `GitHub OAuth` `Docker` `GitHub Actions` `Oracle Cloud`

#### 🏖️ SistemaVacacionesPermisos + Oro-Agente — Vacaciones con asistente de IA
Sistema de solicitudes de vacaciones con roles de empleado, aprobador y RR. HH., construido en un mes con *spec-driven development* y pruebas unitarias y de integración. Se complementa con **Oro-Agente**, un chat multiagente construido en equipo que crea y consulta solicitudes contra la API del sistema y prepara un plan de viaje cuando la solicitud se aprueba.

`ASP.NET Core MVC` `Clean Architecture` `EF Core` `Identity` `xUnit` · `Python` `FastAPI` `smolagents` `Docker`

#### 🖥️ IBMi-Bridge — Modernizar IBM i (AS/400) sin reescribir
API REST en .NET 10 y web en React que trabajan sobre **los mismos datos de DB2 for i y la misma lógica de negocio RPG** que una pantalla 5250, sin reescribirla. Las escrituras de la web pasan por la capa de negocio RPG existente, expuesta como procedimientos SQL externos; una regla de límite de crédito escrita una sola vez en RPG se ejecuta desde las dos pantallas, y la concurrencia optimista (ETag sobre un `ROW CHANGE TIMESTAMP`) evita que la web pise un cambio hecho en la 5250. 69 pruebas automatizadas y pruebas de integración contra un IBM i real (PUB400). **[Demo en vivo ↗](https://ibmi-bridge.ecnexasoft.site)** (usa un IBM i simulado).

`C#` `.NET 10` `ASP.NET Core` `Dapper` `ODBC` `DB2 for i` `RPG IV Free` `SQLRPGLE` `DSPF` `React` `TypeScript` `Docker`

#### 🎧 AuroraBeat — Música personal para Android
App de música para Android con un **núcleo de lógica en TypeScript puro** y una interfaz en React, empaquetados con Capacitor y un reproductor nativo. Tiene biblioteca, cola, sincronización entre dispositivos con una API de cuentas, letras y descargas para escuchar sin conexión. La app se actualiza sin Play Store, desde mi propio servidor. Cada funcionalidad se especificó antes de programarla con Spec Kit. Fases 1 a 4 probadas en mi teléfono; la versión de escritorio sigue pendiente.

`TypeScript` `React 19` `Capacitor` `Android` `Media3` `Fastify` `PostgreSQL` `Vitest` `Spec-Driven Development`

#### 💸 TallyUp — Mis gastos, leídos desde el correo del banco
App de Android **sin servidor** que lee los avisos de transacciones de Davivienda y BCR desde Gmail y los registra en el teléfono. Tiene un mes que empieza el día que te pagan, sobres de gasto contra lo esperado a hoy, respaldo, exportación a CSV y actualizaciones dentro de la app. La contraseña del correo se guarda cifrada con Tink y nunca sale del teléfono.

`Kotlin` `Jetpack Compose` `Room` `Tink` `Gmail`

#### 🛰️ Plataforma — Un servidor, cinco productos
Infraestructura compartida en **Oracle Cloud** (ARM64, todo en contenedores) donde viven mis productos: un PostgreSQL con una base y un rol por producto, un solo túnel de Cloudflare como única entrada pública, **copias de seguridad cifradas cada hora** y métricas con **Prometheus** y tableros en **Grafana** accesibles solo por Tailscale. Los despliegues salen de GitHub Actions con imágenes de etiqueta fija; el CI entra por SSH sin acceso a Docker y un script del servidor vuelve atrás si falla la comprobación de salud.

`Docker Compose` `PostgreSQL` `Prometheus` `Grafana` `Uptime Kuma` `Cloudflare Tunnel` `Tailscale` `GitHub Actions` `Oracle Cloud`

<sub>Los repositorios son privados, por ser de trabajo en equipo o de uso personal. Con gusto muestro el código o una demo en una entrevista.</sub>

---

### Stack

**Lenguajes**<br/>
<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript%20(ES6%2B)-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/T--SQL-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white"/>

**Backend**<br/>
<img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/ASP.NET%20Core%20Web%20API-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/Razor%20Pages-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/APIs%20REST-0E0E0E?style=flat-square"/>
<img src="https://img.shields.io/badge/Entity%20Framework%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/ADO.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/Microservicios-0E0E0E?style=flat-square"/>

**Bases de datos**<br/>
<img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>

**Inteligencia artificial**<br/>
<img src="https://img.shields.io/badge/Agentes%20de%20IA-0E0E0E?style=flat-square"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/RAG-0E0E0E?style=flat-square"/>
<img src="https://img.shields.io/badge/MCP-0E0E0E?style=flat-square&logo=anthropic&logoColor=white"/>

**Frontend**<br/>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white"/>
<img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white"/>
<img src="https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white"/>
<img src="https://img.shields.io/badge/Bootstrap%205-7952B3?style=flat-square&logo=bootstrap&logoColor=white"/>

**DevOps e infraestructura**<br/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux%20(Ubuntu%20Server)-E95420?style=flat-square&logo=ubuntu&logoColor=white"/>
<img src="https://img.shields.io/badge/Oracle%20Cloud%20(OCI)-F80000?style=flat-square&logo=oracle&logoColor=white"/>

**Observabilidad**<br/>
<img src="https://img.shields.io/badge/Langfuse-0E0E0E?style=flat-square"/>
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/>
<img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white"/>

**Herramientas**<br/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/>
<img src="https://img.shields.io/badge/Team%20Foundation%20Server%20(TFS)-5C2D91?style=flat-square&logo=azuredevops&logoColor=white"/>

**Metodologías**<br/>
<img src="https://img.shields.io/badge/Scrum-0E0E0E?style=flat-square"/>
<img src="https://img.shields.io/badge/AI--First-0E0E0E?style=flat-square"/>
<img src="https://img.shields.io/badge/Spec--Driven%20Development-0E0E0E?style=flat-square"/>

**En aprendizaje**<br/>
<img src="https://img.shields.io/badge/IBM%20i%20(AS%2F400)-052FAD?style=flat-square&logo=ibm&logoColor=white"/>
<img src="https://img.shields.io/badge/RPG%20Fully%20Free-052FAD?style=flat-square&logo=ibm&logoColor=white"/>
<img src="https://img.shields.io/badge/DSPF-052FAD?style=flat-square&logo=ibm&logoColor=white"/>
<img src="https://img.shields.io/badge/DB2%20for%20i-052FAD?style=flat-square&logo=ibm&logoColor=white"/>

---

### Formación y certificaciones

- 🎓 Bachillerato en Informática Empresarial — Universidad de Costa Rica
- 🤖 [GitHub Copilot](https://learn.microsoft.com/api/credentials/share/es-es/emcampos/C6AD5E1E7F3EA9FF?sharingId=1F859EA926BD0243) — Microsoft, 2026
- ☁️ [Oracle Cloud Infrastructure Certified Enterprise AI Professional](https://catalog-education.oracle.com/ords/certview/sharebadge?id=694BAC5FB25E6982CE00A0650F3D035B34E9DF272C9E66D508AD6D9E8DB191FD) — Oracle University, 2026
- ✅ [Scrum Fundamentals Certified (SFC)](https://www.scrumstudy.com/certification/verify?type=SFC&number=1175159) — SCRUMstudy, 2026
- 💬 [English for IT I (50 h)](https://www.credly.com/badges/b98c3afa-cd53-4cae-825a-cf001f229b25) — MICITT, 2025
- 🌐 Español nativo · Inglés C1 (EF SET)

<p align="center"><sub>Especificado por mí, implementado con IA, revisado por mí.</sub></p>
