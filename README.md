# Hi there! I'm Nguyen Minh Tu 👋
### Software Engineer | Fullstack Developer | Machine Learning Enthusiast

<p align="left">
  <a href="https://linkedin.com/in/minhtunguyen02" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:nguyenminh02tu@gmail.com" target="_blank">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

## 💫 About Me
* 🎓 **Education**: Final-year **Information Systems** student at **Posts and Telecommunications Institute of Technology (PTIT)** (Ho Chi Minh City, Vietnam).
* 🏆 **GPA**: **3.42/4.0** | 3-time recipient of the **Academic Merit-Based Scholarship**.
* 🎯 **Career Interests**: Seeking opportunities as a **Software Engineer / Fullstack Developer / Machine Learning Intern**.
* 🔍 **Research**: Conducted research on **Imbalanced Image Classification**, studying data augmentation, resampling methods, and loss functions to reduce misclassification of minority classes.
* 🗣️ **English**: TOEIC 655.

---

## 🛠️ Tech Stack & Tooling

### 💻 Languages & Core
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=flat-square&logo=javascript&logoColor=%23F7DF1E)
![TypeScript](https://img.shields.io/badge/typescript-%23007acc.svg?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-00758F?style=flat-square&logo=sqlite&logoColor=white)

### 🎨 Frontend & Mobile Development
![React](https://img.shields.io/badge/react-%2320232a.svg?style=flat-square&logo=react&logoColor=%2361DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/expo-000020?style=flat-square&logo=expo&logoColor=white)
![Vue.js](https://img.shields.io/badge/vuejs-%2335495e.svg?style=flat-square&logo=vuedotjs&logoColor=%234FC08D)
![Next.js](https://img.shields.io/badge/Next.js-black?style=flat-square&logo=nextdotjs&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=flat-square&logo=tailwind-css&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square)

### ⚙️ Backend & API Development
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=flat-square&logo=node.dot.js&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=flat-square&logo=express&logoColor=%2361DAFB)
![NestJS](https://img.shields.io/badge/nestjs-%23E0234E.svg?style=flat-square&logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-3982CC?style=flat-square&logo=Prisma&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-0052CC?style=flat-square&logo=postman&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-black?style=flat-square&logo=JSON%20web%20tokens)

### 🗄️ Databases & Cloud
![PostgreSQL](https://img.shields.io/badge/postgresql-%23316192.svg?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=flat-square&logo=mongodb&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoft-sql-server&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/firebase-%23039BE5.svg?style=flat-square&logo=firebase)

### 🐋 DevOps, Tools & Infrastructure
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=flat-square&logo=git&logoColor=white)
![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=flat-square&logo=figma&logoColor=white)
![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=flat-square&logo=vercel&logoColor=white)
![Fly.io](https://img.shields.io/badge/Fly.io-40285D?style=flat-square&logo=flydotio&logoColor=white)

### 🧠 Machine Learning & CV
![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=flat-square&logo=PyTorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/opencv-%23white.svg?style=flat-square&logo=opencv&logoColor=white)

---

## 🚀 Featured Projects

### 📚 **STUDYDOCS – Digital Document Marketplace**
*A full-stack, secure marketplace for digital documents featuring atomic transactions and automatic document conversion.*
* **Tech Stack**: `React`, `NestJS`, `Prisma ORM`, `PostgreSQL`, `Docker`, `Gotenberg`, `Supabase Cloud`, `Fly.io`
* **Key Achievements**:
  * Developed a full-stack digital document marketplace with **23 NestJS modules**, **28 PostgreSQL tables**, and **40+ React routes** supporting **4 user roles with RBAC**.
  * Implemented a **double-entry accounting ledger system** with **5 wallet types**, ensuring financial consistency through atomic database transactions and debit-credit balance validation.
  * Integrated **VNPay payment gateway** with HMAC-SHA512 signature verification, IPN webhook handling, and idempotent transaction processing for wallet top-ups and document purchases.
  * Built a document processing pipeline: file upload with SHA256 deduplication, DOCX/PPTX/XLSX-to-PDF conversion via Gotenberg, and watermarked preview generation using pdf-lib.
  * Engineered real-time notifications via **Socket.IO** with JWT-authenticated WebSocket connections and role-based broadcasting.
  * Containerized with **Docker** multi-stage builds; deployed backend and Gotenberg services on Fly.io, frontend on Vercel, and PostgreSQL database on Supabase Cloud.

### 🎫 **Metro HCMC – Digital Ticketing Platform**
*A mobile and backend application for digital ticketing, featuring real-time validations, GPS routing, and state machine validation.*
* **Tech Stack**: `React Native`, `Expo`, `Node.js`, `Express.js`, `PostgreSQL`, `PayOS`
* **Key Achievements**:
  * Built a QR-based ticket scanner app from scratch with **expo-camera** and authored **PostgreSQL stored procedures** implementing a ticket lifecycle state machine with validation logging.
  * Integrated **PayOS payment gateway** with HMAC-SHA256 webhook verification, deep-link mobile redirects, and idempotent payment confirmation handling.
  * Developed end-to-end ticket purchasing flow and interactive metro map with **GPS nearest-station detection** in a **React Native** mobile app.
  * Implemented backend **REST APIs** and **node-cron** batch jobs for ticket creation, payment processing, scanner validation, and automated pass lifecycle management.

---

## 📊 GitHub Analytics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=MinhTuNguyen02&show_icons=true&theme=tokyonight&count_private=true" alt="Nguyen Minh Tu's GitHub Stats" height="180px" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=MinhTuNguyen02&layout=compact&theme=tokyonight" alt="Top Languages" height="180px" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=MinhTuNguyen02&theme=tokyonight" alt="GitHub Streak" />
</p>

---

## 📬 Connect with me

* 📧 Email: [nguyenminh02tu@gmail.com](mailto:nguyenminh02tu@gmail.com)
* 💼 LinkedIn: [linkedin.com/in/minhtunguyen02](https://linkedin.com/in/minhtunguyen02)
* 🐙 GitHub: [github.com/MinhTuNguyen02](https://github.com/MinhTuNguyen02)

<p align="center">
  <img src="https://komarev.com/normal-badge/?username=MinhTuNguyen02&color=blue" alt="Profile Views" />
</p>
