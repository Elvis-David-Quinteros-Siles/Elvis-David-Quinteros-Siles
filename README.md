<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,100:161b22&height=160&text=Elvis%20Quinteros&fontSize=46&fontColor=e6edf3&fontAlignY=42&desc=Ingeniero%20de%20Sistemas%20%E2%80%94%20Backend%20%C2%B7%20Distributed%20Systems%20%C2%B7%20DevSecOps%20%C2%B7%20AI&descSize=15&descAlignY=70&descColor=8b949e" width="100%" alt="Elvis Quinteros" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/elvis-david-quinteros-siles-2939a6225"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=e6edf3" alt="LinkedIn" /></a>
  <a href="mailto:dquinteros630@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=e6edf3" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Diplomado-DevSecOps-0d1117?style=for-the-badge&logo=securityscorecard&logoColor=e6edf3" alt="Diplomado DevSecOps" />
  <img src="https://img.shields.io/badge/Santa_Cruz-Bolivia-0d1117?style=for-the-badge" alt="Bolivia" />
</p>

<br/>

<h2 align="center">Los sistemas distribuidos no fallan en el diagrama.<br/>Fallan en producción, con usuarios reales y a la peor hora.</h2>

<p align="center"><b>Mi trabajo es diseñarlos para que eso no ocurra.</b></p>

<br/>

<p align="center">
  <b>Ingeniero de Sistemas</b> &nbsp;·&nbsp; <b>Diplomado en DevSecOps</b> &nbsp;·&nbsp; <b>Software Engineer en DTIC — UAGRM</b>
</p>

<br/>

Construyo las plataformas que sostienen la operación diaria de la **Universidad Autónoma Gabriel René Moreno**, una de las instituciones más grandes de Bolivia. Es un entorno donde un error no es un *bug* más: es un trámite detenido, un docente sin acceso o un proceso académico que no avanza.

Ese contexto me enseñó a pensar distinto. Antes de preguntar *cómo lo programo*, pregunto *qué pasa cuando falle*: si se cae un servicio, si un mensaje llega dos veces, si alguien intenta entrar por donde no debe. La arquitectura que propongo nace de esas respuestas.

<br/>

## Lo que aporto a un equipo

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Arquitectura que resiste el crecimiento</h4>
      Diseño con <b>DDD</b> y <b>microservicios</b> para que cada parte del sistema evolucione sin arrastrar al resto. Menos acoplamiento y menos miedo a cada despliegue.
    </td>
    <td width="50%" valign="top">
      <h4>Consistencia sin transacciones globales</h4>
      <b>Saga</b>, <b>Transactional Outbox</b> y consumidores idempotentes sobre <b>Apache Kafka</b>: los datos cuadran aunque la red, los servicios o los mensajes fallen.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Seguridad como requisito, no como parche</h4>
      Con formación especializada en <b>DevSecOps</b>, integro los controles de seguridad dentro del pipeline. Lo que no los supera no llega a producción.
    </td>
    <td width="50%" valign="top">
      <h4>IA con ingeniería de verdad</h4>
      Construyo <b>agentes de IA</b> conectados a backends reales, con los mismos estándares de confiabilidad, trazabilidad y seguridad que exijo a cualquier servicio crítico.
    </td>
  </tr>
</table>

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

## Arquitectura de referencia

Así se ve un flujo bien diseñado: la escritura es transaccional, los eventos se publican sin pérdidas, los servicios se coordinan con Saga y la lectura escala por su cuenta.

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

## Decisiones que no negocio

> **El negocio dibuja los límites; la base de datos los respeta.**
> Cada servicio nace de un *bounded context*, no de una tabla.

> **Un evento perdido es un dato corrupto que nadie ve venir.**
> Estado y evento se guardan en la misma transacción. Los consumidores son idempotentes, porque la entrega *at-least-once* es la regla, no la excepción.

> **Leer y escribir son problemas distintos.**
> Con CQRS, cada lado se modela, optimiza y escala según su propia carga.

> **En un sistema distribuido no existe el rollback.**
> Existe la compensación. Cada paso de una Saga sabe deshacerse, y elijo coreografía u orquestación según cuánto control y visibilidad exige el flujo.

> **Lo que no es seguro no está terminado.**
> El análisis de código, dependencias, imágenes y secretos forma parte de la definición de *listo*.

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

<h3 align="center">¿Tu sistema necesita crecer sin romperse?</h3>

<p align="center">
  Arquitectura distribuida, plataformas seguras o agentes de IA en producción: si es un problema difícil, me interesa.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/TU-USUARIO-LINKEDIN"><img src="https://img.shields.io/badge/Hablemos_en_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Hablemos en LinkedIn" /></a>
  <a href="mailto:TU-CORREO@ejemplo.com"><img src="https://img.shields.io/badge/Escríbeme-1f2937?style=for-the-badge&logo=gmail&logoColor=white" alt="Escríbeme" /></a>
</p>
