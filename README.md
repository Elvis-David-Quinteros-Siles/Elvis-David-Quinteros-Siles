<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,100:161b22&height=160&text=Elvis%20Quinteros&fontSize=46&fontColor=e6edf3&fontAlignY=42&desc=Ingeniero%20de%20Sistemas%20%E2%80%94%20Backend%20%C2%B7%20Distributed%20Systems%20%C2%B7%20DevSecOps%20%C2%B7%20AI&descSize=15&descAlignY=70&descColor=8b949e" width="100%" alt="Elvis Quinteros" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/TU-USUARIO-LINKEDIN"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=e6edf3" alt="LinkedIn" /></a>
  <a href="mailto:TU-CORREO@ejemplo.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=e6edf3" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Diplomado-DevSecOps-0d1117?style=for-the-badge&logo=securityscorecard&logoColor=e6edf3" alt="Diplomado DevSecOps" />
  <img src="https://img.shields.io/badge/Santa_Cruz-Bolivia-0d1117?style=for-the-badge" alt="Bolivia" />
</p>

<br/>

<h3 align="center">Diseño sistemas que siguen siendo correctos cuando todo lo demás falla.</h3>

<br/>

Soy **Ingeniero de Sistemas** con **Diplomado en DevSecOps**. Trabajo como ingeniero de software en la **DTIC de la Universidad Autónoma Gabriel René Moreno**, construyendo y manteniendo plataformas que soportan la operación de toda la institución.

Me especializo en **backend y arquitectura distribuida**: dominios bien delimitados, servicios que se comunican por eventos, consistencia sin transacciones globales y pipelines donde la seguridad es una condición para desplegar, no un trámite. Hoy aplico esa misma base de ingeniería a la construcción de **agentes de IA** listos para producción.

<br/>

```yaml
engineer:
  name:        Elvis David Quinteros Siles
  title:       Ingeniero de Sistemas
  credentials: [Diplomado en DevSecOps]
  role:        Software Engineer @ DTIC · UAGRM

  core:
    backend:      [Python, Django, GraphQL]
    data:         [PostgreSQL]
    messaging:    [Apache Kafka]
    frontend:     [React]
    devsecops:    [Docker, CI/CD, Linux]

  architecture:   [DDD, Event-Driven, CQRS, Saga, Transactional Outbox, Microservices]
  current_focus:  AI agents on event-driven backends
```

<br/>

## Arquitectura

Referencia del tipo de sistemas que diseño: escritura transaccional, publicación confiable de eventos, coordinación por Saga y modelos de lectura independientes.

```mermaid
flowchart LR
    C(["Cliente"])
    API["API Django"]
    K{{"Apache Kafka"}}

    subgraph WRITE["Command side"]
        DB[("PostgreSQL")]
        OB[("Outbox")]
    end

    subgraph SAGA["Saga"]
        PAY["Pagos"]
        INV["Inventario"]
    end

    subgraph READ["Query side"]
        PROJ["Proyeccion"]
        RM[("Read model")]
    end

    C -->|"GraphQL"| API
    API -->|"comando"| DB
    DB -.-|"misma transaccion"| OB
    OB -->|"relay"| K
    K --> PAY
    K --> INV
    PAY -.->|"compensacion"| K
    INV -.->|"compensacion"| K
    K --> PROJ
    PROJ --> RM
    RM -->|"consulta"| API
```

<br/>

## Principios de ingeniería

**El dominio define la arquitectura.** Los límites de cada servicio salen de los *bounded contexts* del negocio, no del esquema de la base de datos.

**Ningún evento se pierde.** El estado y el evento se guardan en la misma transacción (*Transactional Outbox*). Los consumidores son idempotentes porque la entrega *at-least-once* es la realidad, no la excepción.

**Leer y escribir son problemas distintos.** Con CQRS, cada lado se modela y escala según su propia carga.

**No existe el rollback distribuido.** Cada paso de una Saga tiene su compensación, y elijo coreografía u orquestación según el acoplamiento y la visibilidad que necesita el flujo.

**La seguridad se integra desde el diseño.** Análisis de código, dependencias, imágenes y secretos dentro del pipeline: si no pasa los controles, no se despliega.

<br/>

## Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=python,django,graphql,postgres,kafka,react,docker,githubactions,linux,git&theme=dark" alt="Stack" />
</p>

<br/>

## Actividad

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=Elvis-David-Quinteros-Siles&show_icons=true&count_private=true&hide_border=true&bg_color=0d1117&title_color=e6edf3&icon_color=8b949e&text_color=8b949e" alt="Estadísticas" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Elvis-David-Quinteros-Siles&layout=compact&hide_border=true&bg_color=0d1117&title_color=e6edf3&text_color=8b949e" alt="Lenguajes" />
</p>

<br/>

---

<p align="center">
  <sub>Abierto a conversar sobre arquitectura distribuida, plataformas seguras y agentes de IA en producción.</sub>
</p>
