<p align="center">
  <img src="assets/header.svg" width="100%" alt="Erwin González · Automatización e IA aplicada"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=3000&pause=1200&color=00E5FF&center=true&vCenter=true&width=640&lines=Creo+agentes+de+IA+y+chatbots+para+negocios;Automatizo+procesos+con+n8n+%2B+IA;De+la+idea+al+prototipo+en+d%C3%ADas" alt="Agentes de IA, chatbots y automatización"/>
</p>

<p align="center">
  <a href="https://portafolio-erwin.vercel.app/"><img src="https://img.shields.io/badge/Portafolio-00E5FF?style=for-the-badge&logo=vercel&logoColor=0B0F14" alt="Portafolio"/></a>
  <a href="https://www.linkedin.com/in/erwingonzalezbonilla"><img src="https://img.shields.io/badge/LinkedIn-161B22?style=for-the-badge&logo=linkedin&logoColor=00E5FF" alt="LinkedIn"/></a>
  <a href="mailto:alexcultural@gmail.com"><img src="https://img.shields.io/badge/Email-161B22?style=for-the-badge&logo=gmail&logoColor=00E5FF" alt="Email"/></a>
</p>

<br/>

<table>
<tr>
<td width="55%" valign="middle">

### Hola, soy Erwin 👋

Creo **soluciones con IA para pequeñas empresas**: agentes que atienden a tus clientes, chatbots que responden por ti y automatizaciones que hacen solas las tareas repetitivas.

Antes de programar pasé **15+ años gestionando inventario, compras y proveedores**. Sé dónde pierde tiempo un negocio, y eso es lo que automatizo.

🎯 **Busco:** rol de *AI Automation / AI Operations*, presencial en Madrid o remoto.

</td>
<td width="45%" align="center" valign="middle">
<img src="assets/robot.svg" width="100%" alt="Robot asistente de IA"/>
</td>
</tr>
</table>

## Qué hago

<table>
<tr>
<td width="33%" valign="top">

#### ⚡ 1 · Automatización
Flujos con **n8n** y **Make** que conectan formularios, hojas de cálculo, email y APIs, para que las tareas repetitivas se hagan solas.

</td>
<td width="33%" valign="top">

#### 🤖 2 · Agentes y chatbots
Asistentes con **Claude** y **OpenAI** que atienden clientes, responden dudas y recomiendan productos con datos reales del negocio.

</td>
<td width="33%" valign="top">

#### 🌐 3 · Full Stack
Las webs y APIs donde viven: **React**, **Python** y **Node.js**, con pagos **Stripe** y despliegue en Vercel.

</td>
</tr>
</table>

### Así funciona una automatización que construyo

```mermaid
flowchart LR
    A["💬 Cliente escribe<br/>web · formulario"] --> B["🤖 Agente de IA<br/>entiende y responde"]
    B --> C{"⚡ n8n<br/>¿qué necesita?"}
    C -- Urgente --> D["📧 Aviso al negocio"]
    C -- Normal --> E[("📊 Google Sheets")]
    D --> F["✅ Cliente atendido<br/>sin trabajo manual"]
    E --> F

    classDef base fill:#0D1117,stroke:#2B3540,color:#E6EDF3
    classDef hot fill:#0D1117,stroke:#00E5FF,color:#E6EDF3
    class A,D,E,F base
    class B,C hot
```

## Proyectos principales

<table>
<tr>
<td width="33%" valign="top">

### 🎈 [Ballonette](https://github.com/ErwinGonzalezBonilla/ballonette-react)
<img src="https://img.shields.io/badge/CLIENTE_REAL-2EA043?style=flat-square"/> <img src="https://img.shields.io/badge/CHATBOT_IA-161B22?style=flat-square"/>

Web de eventos con **BalloonBot**, un chatbot con OpenAI que atiende a los clientes y responde sus dudas.

<sub>React · OpenAI API · Cloudinary</sub>

**[Ver web →](https://ballonette.com)**

</td>
<td width="33%" valign="top">

### 📦 [MyStock](https://github.com/ErwinGonzalezBonilla/MyStock)
<img src="https://img.shields.io/badge/EN_CONSTRUCCIÓN-D29922?style=flat-square"/> <img src="https://img.shields.io/badge/IA_+_n8n-161B22?style=flat-square"/>

Gestión de inventario y ventas para pequeños negocios, con un **asistente de IA que sugiere qué reponer** y **flujos n8n**.

<sub>React · FastAPI · PostgreSQL · OpenAI · n8n</sub>

</td>
<td width="33%" valign="top">

### 🎤 [Kevin Alva](https://github.com/ErwinGonzalezBonilla/kevin-alva-web)
<img src="https://img.shields.io/badge/CLIENTE_REAL-2EA043?style=flat-square"/> <img src="https://img.shields.io/badge/AUTOMATIZADO-161B22?style=flat-square"/>

Venta de entradas que funciona sola: **pago con Stripe → QR firmado → validación en puerta**.

<sub>Node.js · Stripe · Vercel</sub>

**[Ver web →](https://www.kevinalvamusic.com)**

</td>
</tr>
</table>

<details>
<summary><b>Otros proyectos</b></summary>
<br/>

| Proyecto | Qué es | Estado |
|:---|:---|:---|
| [Automatización de solicitudes](https://github.com/ErwinGonzalezBonilla/n8n-gestion-solicitudes-clientes) | Flujo n8n que clasifica solicitudes por presupuesto, las registra y avisa por email | 🔧 En construcción |
| Don Dog | Tienda online con el bot "El Don", que recomienda productos según la mascota | 🔧 En construcción |
| [Invitaciones](https://github.com/ErwinGonzalezBonilla/generador-invitaciones) | Generador de invitaciones que se envían por WhatsApp, sin backend | ✅ [Online](https://generador-invitaciones.vercel.app) |
| [Patitas Club](https://github.com/4GeeksAcademy/PatitasClub) | E-commerce con Flask, JWT y Stripe · proyecto final en equipo de 4Geeks Academy | ✅ Completado |

</details>

## Stack

| | |
|:---|:---|
| **Automatización** | <img src="https://img.shields.io/badge/n8n-161B22?style=for-the-badge&logo=n8n&logoColor=00E5FF"/> <img src="https://img.shields.io/badge/Make-161B22?style=for-the-badge&logo=make&logoColor=00E5FF"/> <img src="https://img.shields.io/badge/Google_Sheets-161B22?style=for-the-badge&logo=googlesheets&logoColor=00E5FF"/> |
| **IA** | <img src="https://img.shields.io/badge/Claude-161B22?style=for-the-badge&logo=anthropic&logoColor=00E5FF"/> <img src="https://img.shields.io/badge/OpenAI-161B22?style=for-the-badge&logo=openai&logoColor=00E5FF"/> <img src="https://img.shields.io/badge/Gemini-161B22?style=for-the-badge&logo=googlegemini&logoColor=00E5FF"/> |
| **Full Stack** | <img src="https://skillicons.dev/icons?i=python,fastapi,nodejs,react,postgres,vercel&theme=dark" height="40"/> |

<br/>

<p align="center">
  <b>¿Tienes un proceso que se repite cada día? Probablemente se puede automatizar.</b><br/><br/>
  <a href="https://www.linkedin.com/in/erwingonzalezbonilla"><img src="https://img.shields.io/badge/Escríbeme_por_LinkedIn-00E5FF?style=for-the-badge&logo=linkedin&logoColor=0B0F14" alt="LinkedIn"/></a>
  <a href="mailto:alexcultural@gmail.com"><img src="https://img.shields.io/badge/Enviar_email-161B22?style=for-the-badge&logo=gmail&logoColor=00E5FF" alt="Email"/></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0B0F14,50:00E5FF,100:0B0F14&height=2&section=footer" width="100%"/>
