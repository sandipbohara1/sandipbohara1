<!-- ===================== HEADER ===================== -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:0f2027,50:203a43,100:2c5364&text=Sandip%20Bohara%20Chhetri&fontColor=ffffff&fontSize=50&fontAlignY=36&desc=Computer%20Engineering%20Technologist&descAlignY=56&descSize=22&animation=fadeIn" alt="Sandip Bohara Chhetri" />

  <a href="https://github.com/sandipbohara1">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3200&pause=1000&color=3DDC84&center=true&vCenter=true&width=720&lines=Software+%C2%B7+Embedded+%C2%B7+Full-Stack+%C2%B7+PLC;ASP.NET+Core+%26+SQL+Server+in+production;Embedded+C+%26+MicroPython+firmware;From+sensor+to+cloud+to+dashboard" alt="Typing intro" />
  </a>

  <p>
    <a href="https://www.linkedin.com/in/sandip-bohara/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
    <a href="mailto:sandipbohara2059@gmail.com"><img src="https://img.shields.io/badge/Email-Contact_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  </p>
</div>

---

## 👋 Hi, I'm Sandip

I build systems that span **hardware and software**: firmware on a microcontroller, a radio link, an API, a database, and a dashboard someone can actually use. I'm a **NAIT Computer Engineering Technology** graduate (Dean's Honor List) with **4+ years** of professional web development behind me.

<div align="center">

| 🏢 Experience | ⚡ API latency | 🐞 Production defects | 🧰 Domains |
|:---:|:---:|:---:|:---:|
| **4+ years** | **~30% faster** | **~25% fewer** | **Web · Embedded · PLC** |

</div>

---

## 🎯 What I Do

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🖥️ Backend & Full-Stack</h3>
      <ul>
        <li>ASP.NET Core and RESTful APIs in C#</li>
        <li>SQL Server tuning, T-SQL, stored procedures, SSRS</li>
        <li>Unit and integration testing</li>
        <li>Azure DevOps CI/CD pipelines</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>🔌 Embedded & IoT</h3>
      <ul>
        <li>Embedded C and MicroPython firmware</li>
        <li>I2C, UART, SPI sensor drivers</li>
        <li>LoRa, Wi-Fi, and MQTT connectivity</li>
        <li>Pico W, ESP32, STM32, KiCad PCB design</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>🏭 Automation & Hardware</h3>
      <ul>
        <li>PLC programming in ladder logic</li>
        <li>LabVIEW HMI and hardware interfacing</li>
        <li>Circuit design and Multisim simulation</li>
        <li>Wireshark and serial/TCP-IP debugging</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,c,py,js,php,html,css,nodejs,react,vue,jquery&perline=12" alt="Languages and frameworks" />
</p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=mysql,postgres,azure,docker,git,github,visualstudio,vscode,postman,raspberrypi&perline=10" alt="Databases and tools" />
</p>

<div align="center">

<img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" />
<img src="https://img.shields.io/badge/Entity_Framework-512BD4?style=flat-square&logo=dotnet&logoColor=white" />
<img src="https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white" />
<img src="https://img.shields.io/badge/MicroPython-2B2728?style=flat-square&logo=micropython&logoColor=white" />
<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" />
<img src="https://img.shields.io/badge/LoRa-0A66C2?style=flat-square" />
<img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" />
<img src="https://img.shields.io/badge/PLC_Ladder_Logic-F59E0B?style=flat-square" />
<img src="https://img.shields.io/badge/LabVIEW-FFDB00?style=flat-square&logoColor=black" />
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white" />
<img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Google_Maps_API-4285F4?style=flat-square&logo=googlemaps&logoColor=white" />

</div>

---

## 🚀 Featured Projects

### 🛣️ [Smart Road Condition Monitor](https://github.com/sandipbohara1/SmartRoadMonitor)
*Capstone project, 2-person team. An end-to-end IoT road-safety platform that detects ice, snow, and dry asphalt in real time, measuring actual road conditions that weather APIs can't.*

```mermaid
flowchart LR
    A["🌡️ Pico 2 W Sensor Node<br/>IR · DHT22 · Spectral"] -- "LoRa 915 MHz" --> B["📡 LoRa-to-Wi-Fi Gateway<br/>Pico W"]
    B -- "HTTP POST (JSON)" --> C["⚙️ ASP.NET Core API<br/>risk classification"]
    C --> D[("🗄️ SQL Server<br/>EF Core")]
    D --> E["🗺️ Dashboard<br/>Chart.js · Google Maps"]
```

- **Firmware:** MicroPython on a Pico 2 W reading an MLX90614 IR sensor, DHT22, and AS7343 spectral sensor over two I2C buses, with a custom I2C driver adapter layer
- **Signal processing:** Turns raw spectral channels into VIS mean, NIR/green ratio, and whiteness index features for surface classification
- **Backend:** ASP.NET Core Minimal API with device CRUD, sensor ingestion, and server-side Low/Medium/High risk calculation instead of trusting the device
- **Frontend:** Live charts, location and time filters, ice/snow alert popups, and safe-route suggestions with the Google Maps Directions Service

<img src="https://img.shields.io/badge/MicroPython-2B2728?style=flat-square" /> <img src="https://img.shields.io/badge/LoRa-0A66C2?style=flat-square" /> <img src="https://img.shields.io/badge/ASP.NET_Core-5C2D91?style=flat-square" /> <img src="https://img.shields.io/badge/EF_Core-512BD4?style=flat-square" /> <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square" /> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logoColor=black" />

<br/>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>👥 <a href="https://github.com/sandipbohara1/WorkSphere">WorkSphere</a></h3>
      <p>Employee management and direct messaging platform built with security first.</p>
      <ul>
        <li>bcrypt hashing, sessions, protected routes, and input sanitization</li>
        <li>RBAC with privilege ranks that prevent privilege escalation</li>
        <li>MySQL stored procedures and transactions with rollback</li>
        <li>RESTful messaging API with prepared statements against SQL injection</li>
        <li>Messenger-style UI: send, edit, and unsend with AJAX polling</li>
      </ul>
      <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square" />
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square" />
      <img src="https://img.shields.io/badge/jQuery-0769AD?style=flat-square" />
      <img src="https://img.shields.io/badge/AJAX-555555?style=flat-square" />
    </td>
    <td width="50%" valign="top">
      <h3>🎯 <a href="https://github.com/sandipbohara1/NumGuess">NumGuess</a></h3>
      <p>Multiplayer-style number guessing game over raw TCP sockets.</p>
      <ul>
        <li>C# async/await server with non-blocking connection handling</li>
        <li>Structured JSON messaging with System.Text.Json</li>
        <li>Listener restarts automatically after disconnects</li>
        <li>Python client proving cross-language interoperability</li>
      </ul>
      <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square" />
      <img src="https://img.shields.io/badge/WinForms-0078D4?style=flat-square" />
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square" />
      <img src="https://img.shields.io/badge/TCP_Sockets-555555?style=flat-square" />
    </td>
  </tr>
</table>

---

## 💼 Experience

<details open>
<summary><b>Web Developer</b> · Point Zero · <i>Jan 2022 – Mar 2026</i></summary>
<br/>

- Cut backend **API latency by ~30%** by profiling and tuning SQL Server queries, T-SQL stored procedures, and indexes, including high-throughput IoT payload ingestion
- Reduced **production defects by ~25%** through full-stack root cause analysis across UI, API, and database layers
- Refactored ASP.NET Core services and REST APIs, added structured logging and centralized exception handling
- Automated builds and deployments with **Azure DevOps CI/CD**, expanded unit and integration test coverage, and enforced Git branching with peer reviews
- Gathered requirements, documented technical design, ran UAT, and built SSRS reports for business users

</details>

<details>
<summary><b>Administrator</b> · Kitimat Taxi · <i>Jun 2026 – Present</i></summary>
<br/>

- Leading the company's digital transformation from paper-based dispatch to a real-time digital dispatch system
- Gathered requirements through stakeholder interviews, evaluated software options, and ran a phased rollout with end-user training

</details>

<details>
<summary><b>Front-End Developer Intern</b> · Karma Point · <i>May 2021 – Jan 2022</i></summary>
<br/>

- Built responsive, mobile-first pages with HTML5, CSS3 (Flexbox/Grid), and JavaScript, integrated REST APIs with Fetch/AJAX, and fixed cross-browser issues

</details>

---

## 🎓 Education & Certifications

- 🎓 **Computer Engineering Technology Diploma**, NAIT, *Dean's Honor List*
- 🐳 **Docker Foundations Professional Certificate**, Docker, Inc.
- 🤖 **Career Essentials in Generative AI**, Microsoft & LinkedIn

---

## 🤝 Let's Connect

I enjoy projects where hardware meets software. If you're building something like that, I'd like to hear about it.

<p align="center">
  <a href="https://github.com/sandipbohara1"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/sandip-bohara/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:sandipbohara2059@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:2c5364,100:0f2027&section=footer" alt="footer" />
</div>
