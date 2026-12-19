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

<a id="projects-overview"></a>
## ⚡ Projects at a Glance

<sub>Click any workflow to jump to that project.</sub>

<a href="#smart-road"><img src="./assets/nav-smartroad.svg" alt="Smart Road Condition Monitor workflow" width="100%" /></a>
<a href="#worksphere"><img src="./assets/nav-worksphere.svg" alt="WorkSphere workflow" width="100%" /></a>
<a href="#numguess"><img src="./assets/nav-numguess.svg" alt="NumGuess workflow" width="100%" /></a>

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

<a id="smart-road"></a>
### 🛣️ Smart Road Condition Monitor

*Capstone project, 2-person team. An end-to-end IoT road-safety platform that detects ice, snow, and dry asphalt in real time, measuring actual road conditions that weather APIs can't.*

<img src="./assets/flow-smartroad.svg" alt="Smart Road Condition Monitor detailed workflow" width="100%" />

- **Firmware:** wrote the MicroPython sensor node and an I2C adapter layer connecting `machine.I2C` to the AS7343 library, reading the MLX90614 directly from its registers
- **Backend:** ASP.NET Core Minimal API with server-side classification, so surface type and risk are recalculated instead of trusting the device
- **Data:** SQL Server schema (Devices, SensorData, Admins) accessed through EF Core and LINQ
- **Validated** end to end with recorded ice, snow, and asphalt runs, from sensor through LoRa and database to dashboard and map alerts

<img src="https://img.shields.io/badge/MicroPython-2B2728?style=flat-square" /> <img src="https://img.shields.io/badge/LoRa-0A66C2?style=flat-square" /> <img src="https://img.shields.io/badge/ASP.NET_Core-5C2D91?style=flat-square" /> <img src="https://img.shields.io/badge/EF_Core-512BD4?style=flat-square" /> <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square" /> <img src="https://img.shields.io/badge/Google_Maps-4285F4?style=flat-square" />

<p>
  <a href="https://github.com/sandipbohara1/SmartRoadMonitor"><img src="https://img.shields.io/badge/View_Repository-3DDC84?style=for-the-badge&logo=github&logoColor=black" alt="View SmartRoadMonitor repository" /></a>
  <a href="#projects-overview"><img src="https://img.shields.io/badge/%E2%86%91_Back_to_Overview-30363D?style=for-the-badge" alt="Back to overview" /></a>
</p>

<br/>

<a id="worksphere"></a>
### 👥 WorkSphere

*Employee management and direct messaging platform where authentication and access control come first.*

<img src="./assets/flow-worksphere.svg" alt="WorkSphere detailed workflow" width="100%" />

- **Security:** bcrypt hashing, session authentication, protected routes, and input sanitization
- **RBAC:** numeric privilege ranks mean users can never assign a role higher than their own
- **Data integrity:** MySQL stored procedures with transactions and rollback, and roles still assigned to users can't be deleted
- **Messaging:** a RESTful API with `.htaccess` routing and prepared statements against SQL injection

<img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square" /> <img src="https://img.shields.io/badge/jQuery-0769AD?style=flat-square" /> <img src="https://img.shields.io/badge/AJAX-555555?style=flat-square" /> <img src="https://img.shields.io/badge/RBAC-2E7D32?style=flat-square" />

<p>
  <a href="https://github.com/sandipbohara1/WorkSphere"><img src="https://img.shields.io/badge/View_Repository-5B9DFF?style=for-the-badge&logo=github&logoColor=white" alt="View WorkSphere repository" /></a>
  <a href="#projects-overview"><img src="https://img.shields.io/badge/%E2%86%91_Back_to_Overview-30363D?style=for-the-badge" alt="Back to overview" /></a>
</p>

<br/>

<a id="numguess"></a>
### 🎯 NumGuess

*Client-server number guessing game over raw TCP sockets, built to prove two languages can share one protocol.*

<img src="./assets/flow-numguess.svg" alt="NumGuess detailed workflow" width="100%" />

- **Server:** C# / .NET with async/await, so connections never block, and a listener that restarts after disconnects
- **Protocol:** structured JSON messages using System.Text.Json
- **Interoperability:** an independently built Python 3 client talks to the C# server across two runtimes

<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square" /> <img src="https://img.shields.io/badge/WinForms-0078D4?style=flat-square" /> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square" /> <img src="https://img.shields.io/badge/TCP_Sockets-555555?style=flat-square" />

<p>
  <a href="https://github.com/sandipbohara1/NumGuess"><img src="https://img.shields.io/badge/View_Repository-B084F5?style=for-the-badge&logo=github&logoColor=white" alt="View NumGuess repository" /></a>
  <a href="#projects-overview"><img src="https://img.shields.io/badge/%E2%86%91_Back_to_Overview-30363D?style=for-the-badge" alt="Back to overview" /></a>
</p>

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
