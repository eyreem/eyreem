<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/hero.svg">
  <img src="./assets/dark/hero.svg" alt="Meryem Mahamou, Low-Level &amp; Full-Stack Developer at 1337 Benguerir, open to software engineering internships" width="100%">
</picture>

I work across the stack: C and C++ close to the system, Docker for infrastructure, React and TypeScript for the web, and AI engineering with agents and tool calling.

<p>
  <a href="https://meryem-mahamou.vercel.app"><img src="./assets/button-portfolio.svg" alt="Portfolio" height="38"></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/meryem-mahamou-55b824372/"><img src="./assets/button-linkedin.svg" alt="LinkedIn" height="38"></a>
  &nbsp;
  <a href="mailto:meryemmahamou1@gmail.com"><img src="./assets/button-email.svg" alt="Email" height="38"></a>
</p>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/title-about.svg">
  <img src="./assets/dark/title-about.svg" alt="About Me" width="100%">
</picture>

I'm a **full-stack developer** and software engineering student at **1337 (42 Network)**, passionate about web development, artificial intelligence, and building digital products that solve real-world problems.

I enjoy turning ideas into **complete web applications**, from designing responsive and intuitive user interfaces to developing backend services, building APIs, and designing databases. I care about **clean code**, performance, scalability, and user experience.

**AI** is an important part of my development workflow. I use AI tools to explore ideas, plan features, speed up development, debug problems, and improve code quality. I'm also interested in **integrating AI into web applications** to create smarter and more useful products.

My background in **low-level programming**, particularly in **C and C++**, has given me a strong understanding of memory management, system processes, and problem-solving. This foundation helps me understand the technologies I use beyond frameworks and libraries.

I'm always exploring new technologies, learning through **hands-on projects**, and **looking for opportunities** to work with teams that value curiosity, creativity, and continuous improvement.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/title-skills.svg">
  <img src="./assets/dark/title-skills.svg" alt="Technical Skills and Competencies" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/skills-map.svg">
  <img src="./assets/dark/skills-map.svg" alt="Skills map: networking connects low-level, DevOps, front-end and back-end development" width="100%">
</picture>

| Area | Tools |
| --- | --- |
| **Low-level** | `C` `C++` |
| **DevOps and virtualization** | `Linux` `Docker` `NGINX` `Bash`<br>Shell scripting, virtualization, containerization and infrastructure management |
| **Networking and protocols** | `TCP/IP` `HTTP`<br>Computer networking, protocol fundamentals, network architecture and communication |
| **Front end** | `HTML` `CSS` `JavaScript` `TypeScript` `React` `React Router` `Next.js` `Bootstrap` `Tailwind CSS` |
| **Back end and databases** | `Express` `Fastify` `PostgreSQL` |
| **Also used in projects** | `NestJS` `Prisma` `SQLite` `Vitest` `Playwright` `Git` `GitHub` |

**Learning now:** how React works, HTTP, SQL transactions, and database design.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/title-projects.svg">
  <img src="./assets/dark/title-projects.svg" alt="1337 Curriculum and Application Projects" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/project-bookit.svg">
  <img src="./assets/dark/project-bookit.svg" alt="BookIt, campus room booking platform: a student picks a free slot and confirms the booking" width="100%">
</picture>

My team of four built [BookIt Campus](https://github.com/eyreem/ft_trancedance_team) for ft_transcendence. Students can book rooms and study seats. Staff can manage rooms, accounts and bookings.

- **Front end:** I built the admin pages and worked on shared components and styles.
- **Coordination:** I coordinated the project and helped the team plan tasks and deadlines.
- **Database:** Assia and I designed the database and worked on the booking rules.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/bookit-system.svg">
  <img src="./assets/dark/bookit-system.svg" alt="How one request travels: React UI, Caddy, NestJS API, and PostgreSQL through Prisma, with Socket.IO and monitoring. My work is highlighted: admin pages and shared styles, and the booking rules and database with Assia." width="100%">
</picture>

<details>
<summary><b>How I made the admin tables fit on phones</b></summary>
<br>

One long email address could push the Edit button off the screen. I changed our shared table styles so long text wraps and the buttons stay in view.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/bookit-mobile-table.svg">
  <img src="./assets/dark/bookit-mobile-table.svg" alt="Before, a long email address hides the Edit button. After, the address wraps and the button stays in view." width="100%">
</picture>

</details>

<br>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/project-coreserve.svg">
  <img src="./assets/dark/project-coreserve.svg" alt="CoreServe, custom HTTP server: a client's requests reach a non-blocking HTTP/1.1 server that works with files and CGI" width="100%">
</picture>

A non-blocking HTTP/1.1 server written in C++98.

- Handles many socket connections with I/O multiplexing
- Supports chunked requests, file uploads and CGI
- Reads an Nginx-like configuration with multiple hosts

<details>
<summary><b>How the server picks a site</b></summary>
<br>

One server can host several sites. It reads the `Host` header of each request to choose which one answers.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/coreserve-hosts.svg">
  <img src="./assets/dark/coreserve-hosts.svg" alt="A request with the header Host: photos.example goes to the photos site, not the docs site" width="100%">
</picture>

</details>

<br>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/project-containerforge.svg">
  <img src="./assets/dark/project-containerforge.svg" alt="ContainerForge, containerized infrastructure: a client reaches NGINX over TLS; NGINX, WordPress and MariaDB share a private Docker network, with a volume for the database" width="100%">
</picture>

- Several services run with Docker Compose, on custom Alpine Linux images
- NGINX with TLSv1.3 serves WordPress on PHP-FPM, backed by MariaDB
- A dedicated bridge network and persistent volumes

<br>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/project-agentlab.svg">
  <img src="./assets/dark/project-agentlab.svg" alt="AGENT//LAB, AI agent engineering practice lab: a mission runs a broken agent in a browser simulation, then tests score it" width="100%">
</picture>

A platform where developers learn AI agent engineering by fixing broken agents: 14 lessons, 6 missions and 11 interactive tools.

- React and TypeScript front end with a deterministic in-browser simulation
- Four interface languages, including right-to-left Arabic
- Optional Fastify and SQLite server, packaged with Docker, tested with Vitest and Playwright

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/title-education.svg">
  <img src="./assets/dark/title-education.svg" alt="Education and Engineering Foundations" width="100%">
</picture>

- **1337 Benguerir (42 Network):** two-year common core in computer science
- **Faculty of Sciences, Moulay Ismail University:** first year, physics and chemistry of matter
- **IFMEREE:** specialized technician diploma in solar energy
- **Moulay Ali Cherif High School:** baccalaureate in physical and chemical sciences

**Spoken languages:** Arabic (native), English and French.

<br>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="./assets/light/footer.svg">
  <img src="./assets/dark/footer.svg" alt="Let's connect and build together" width="100%">
</picture>

<p align="center">
  <a href="https://meryem-mahamou.vercel.app"><img src="./assets/button-portfolio.svg" alt="Portfolio" height="38"></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/meryem-mahamou-55b824372/"><img src="./assets/button-linkedin.svg" alt="LinkedIn" height="38"></a>
  &nbsp;
  <a href="mailto:meryemmahamou1@gmail.com"><img src="./assets/button-email.svg" alt="Email" height="38"></a>
</p>
