# **Conclusions**

## **Conclusions and recommendations.**

**Conclusiones**

* El equipo entregó StockIA como tres productos enlazados y desplegados en la nube: la Landing Page y la Web Application en Vercel, y el RESTful API en Render con su base de datos MySQL en AWS RDS. La Web Application dejó de depender de la Fake API y hoy consume los servicios reales del API.
* La arquitectura basada en Domain-Driven Design, con ocho Bounded Contexts organizados en las capas Domain, Application, Infrastructure e Interfaces, permitió que cada integrante desarrollara su contexto en paralelo y lo integrara mediante facades, sin bloquear el avance de los demás.
* El componente de inteligencia artificial quedó operativo: el pronóstico de demanda se entrena en Python con un HistGradientBoostingRegressor, se ejecuta en el API en formato ONNX y considera feriados, quincenas y clima. Así, las recomendaciones de compra se apoyan en datos y no en la intuición del administrador.
* La integración con Stripe convirtió el modelo de negocio en un flujo de cobro real, con Checkout, portal de facturación y webhooks firmados. Los planes Essential, Starter y Professional tienen límites y funciones verificables, y StockIA nunca almacena los datos de la tarjeta.
* La validación con usuarios del segmento objetivo y la evaluación heurística identificaron 8 problemas de usabilidad. El equipo los incorporó como trabajo planificado del Sprint 4, lo que confirma que validar con usuarios cambió el producto y no fue solo un trámite.
* La práctica constante de Scrum en cuatro sprints, junto con GitFlow, Conventional Commits, Pull Requests revisados e integración continua con GitHub Actions, dio al equipo un ritmo de entrega ordenado y una trazabilidad clara entre las User Stories en Jira, el código y el informe.

---

**Recomendaciones**

* Medir las métricas de éxito del Lean UX Problem Statement con restaurantes reales: reducción de 40 % de las discrepancias de inventario en 60 días, 75 % de órdenes de compra generadas desde las recomendaciones y 85 % de uso semanal del dashboard. Hasta ahora el producto se validó con entrevistas, pero no se ha medido su impacto en operación.
* Reentrenar el modelo de Machine Learning con datos reales de ventas, porque el modelo actual se entrenó con datos sintéticos. Conviene programar un reentrenamiento periódico y registrar la precisión de cada versión.
* Incorporar pruebas automatizadas en el pipeline de integración continua: pruebas unitarias e de integración en el API, sobre todo en pagos, planes y webhooks, y pruebas end-to-end de los flujos críticos de la Web Application, para prevenir regresiones en los siguientes despliegues.
* Antes de cobrar a clientes reales, completar lo necesario para pasar Stripe a modo producción: términos y condiciones y política de privacidad aceptados en el registro, monitoreo de los webhooks y alertas ante pagos fallidos.
* Retomar las funcionalidades que quedaron en el Product Backlog, como las notificaciones reales por correo o mensajería y la integración de sensores IoT, priorizándolas según la retroalimentación de los primeros restaurantes que usen la plataforma.

## **Video About-the-Team**

El video *About-the-Team* muestra cómo trabajó el equipo **DataBit** durante el desarrollo de **StockIA**. Primero recorre el proceso: identificar el problema del desperdicio de insumos en restaurantes, validar necesidades mediante entrevistas y la construcción del user persona, y diseñar la solución web. Luego explica la organización del equipo: trabajo con **Scrum**, historias de usuario en **Jira**, reuniones de seguimiento por **Google Meet** y control de versiones en **GitHub**, donde el proyecto ya va en su segunda versión, con alrededor de 300 commits de los cinco integrantes y más de 15 pull requests integrados.

También presenta la retrospectiva: las mejoras a partir del feedback recibido (segmento objetivo unificado, user stories alineadas al negocio, requisitos no funcionales medibles y modelo de dominio por bounded context) y el siguiente reto del equipo, administrar mejor los tiempos antes de cada entrega. Al final, cada integrante cuenta en su testimonio sus aportes, logros y competencias desarrolladas.

#### Pauta de secuencias de contenido (timing)

| Inicio | Contenido |
|---|---|
| 00:00:00 | Testimonio 1: Martin Alejandro Asmat Alminco |
| 00:01:10 | Testimonio 2: Leyla Alisson Ortiz Laura |
| 00:02:26 | Testimonio 3: Alonso Enrique Higa Kohatsu |
| 00:03:29 | Testimonio 4: Aldo Jesus Huaman Oscco |
| 00:04:29 | Testimonio 5: Kiara Lucia Tuesta Girón |
| 00:05:27 | Cierre |

**Duración total:** 00:05:35

**Evidencia visual**

<div align=center>

![Video About-the-Team de DataBit](../assets//conclusions/about_the_team.png)

*video about the team*

[Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20231h067_upc_edu_pe/IQBm7XsBLkRfR5SvqDdF99u4AdbW0kEE8HY4a4DRhlWPkTs?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=QLjjby)

</div>
