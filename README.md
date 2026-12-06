<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:14477E,100:2BC0E4&height=220&section=header&text=NexoLaboral&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Trabajadores%20y%20contratos%20sin%20papeleo&descSize=17&descAlignY=60&animation=fadeIn" width="100%" alt="NexoLaboral"/>

## 🧾 Trabajadores y contratos sin papeleo

![Python](https://img.shields.io/badge/Python-14477E?style=for-the-badge) ![FastAPI](https://img.shields.io/badge/FastAPI-14477E?style=for-the-badge) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14477E?style=for-the-badge) ![Docker](https://img.shields.io/badge/Docker-14477E?style=for-the-badge) ![Nginx](https://img.shields.io/badge/Nginx-14477E?style=for-the-badge) ![JavaScript](https://img.shields.io/badge/JavaScript-14477E?style=for-the-badge)

![Rol](https://img.shields.io/badge/Proyecto%20individual-2BC0E4?style=flat-square) ![Código](https://img.shields.io/badge/C%C3%B3digo-privado-0F2027?style=flat-square&logo=github)

</div>

---

## 📌 Qué es
> Sistema web para reclutadores: gestiona trabajadores, recibe CVs en PDF o DOCX, genera contratos desde plantillas e importa datos desde Excel.

## ✨ Funciones
| | Función |
|:-:|---|
| ⚡ | Carga de CVs (PDF/DOCX) |
| ⚡ | Contratos automáticos con plantillas |
| ⚡ | Importación masiva desde Excel |
| ⚡ | Despliegue con Docker y HTTPS |

## 🏗️ Arquitectura
```mermaid
flowchart LR
  U[Reclutador] --> N[Nginx]
  N --> F[Frontend]
  N --> A[API FastAPI]
  A --> DB[(PostgreSQL)]
  A --> M[(MinIO)]
  classDef n fill:#14477E,stroke:#2BC0E4,color:#fff
  class A,DB,F,M,N,U n
```

> 🔒 El código es privado. Este repositorio solo muestra el proyecto: no contiene código fuente, credenciales ni datos personales.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:14477E,100:2BC0E4&height=120&section=footer" width="100%" alt=""/>
