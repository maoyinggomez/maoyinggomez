<img width="2172" height="724" alt="Código abstracto en azul medianoche" src="https://github.com/user-attachments/assets/9035943d-cd65-4a06-8553-917e106a5143" />

## Hola, soy Mao Ying

Desarrolladora de software en formación en la Universidad del Valle. Trabajo en el sector de celulares desde 2019 y desde 2023 tengo mi propio negocio, [CELUPRO](https://celupro.co), en Sevilla, Valle del Cauca. Me interesa construir herramientas útiles con datos abiertos e IA, sobre todo para municipios pequeños.

**Python · JavaScript · SQL · Flask · Git**

### Proyectos

- **[YANA](https://github.com/maoyinggomez/YANA)**: plataforma para hacer seguimiento a los apoyos que reciben los comerciantes informales afectados por el sismo, del registro a la entrega, con tablero público. GovTech Hackathon 2026. [Ver demo](https://yana-y008.onrender.com/index.html) · Más detalles abajo.
- **[Contratos a la Vista](https://github.com/maoyinggomez/ContratosalaVista)**: explorador de contratos públicos de SECOP II por municipio, año y valor, con enlace a la fuente oficial y descarga de evidencia. Proyecto en equipo. [Ver demo](https://maoyinggomez.github.io/ContratosalaVista/)
- **CELUPRO V2** (código privado): sistema web para gestionar un taller de reparación de celulares. Desarrollé la mayor parte de la versión de CELUPRO que uso en mi negocio. Después inicié CELUPRO V2 con mi equipo de la Universidad del Valle, con más funciones. Más detalles abajo.
- **[celupro.co](https://celupro.co)**: sitio web de mi negocio.

### YANA: cada apoyo, con prueba de que llegó

Proyecto para el **GovTech Hackathon 2026** (track Transparencia), reto [«Apoyos que se pueden seguir»](https://hack.usecroma.com/retos/apoyos-que-se-pueden-seguir) de MinTIC. [Código](https://github.com/maoyinggomez/YANA) · [Demo](https://yana-y008.onrender.com/index.html)

**El problema.** Tras el sismo del 10 de agosto de 2026, los comerciantes informales de Manizales, Pereira y Cali dependen de apoyos de las alcaldías, la nación y el sector privado. Los registros de cada ciudad no se cruzan, hay ayudas duplicadas o que no llegan a quien vive del rebusque diario, y nadie puede verificar quién recibió qué, cuánto y cuándo.

**Lo que resuelve YANA:**

- **Pedir el apoyo sin barreras**: formulario de 3 pasos o chat, desde un celular de gama baja y con poca señal, con voz y sin matrícula mercantil ni cuenta bancaria. Ayuda por WhatsApp para quien no sabe usar el celular.
- **Registro único de las tres ciudades**: une los archivos de Cali, Pereira y Manizales y avisa de posibles duplicados **antes** de aprobar. La alerta no rechaza a nadie: una persona revisa y decide, con motivo.
- **Seguimiento con un código**: el comerciante recibe un código y consulta en qué va su solicitud (solicitud, aprobación, entrega).
- **Prueba de entrega y «¿Le llegó?»**: la entrega deja una prueba y quien recibe confirma si le llegó. Si las versiones no coinciden, se abre un caso que decide un tercero.
- **Tablero público**: cifras por ciudad, mapa y directorio de entregas (qué, cuánto, cuándo y dónde), con descarga en CSV y reporte anónimo de irregularidades.
- **Datos abiertos reales**: cruza contratos de SECOP I y II desde la API de datos.gov.co (1.650 registros, 817 repetidos quitados, 833 contratos únicos) y cifras de informalidad y desempleo de la GEIH del DANE.
- **Privacidad (Ley 1581 y Ley 1712)**: documento guardado solo como huella HMAC, nombre y celular cifrados, nada personal en lo público y grupos de menos de 5 ocultos.
- **IA con respaldo**: Claude entiende lo que la persona escribe o dicta y resume casos, pero nunca decide ni recibe datos personales.

**Tecnologías:** Python, FastAPI, SQLite, JavaScript sin frameworks, API Socrata de datos.gov.co, Claude y Render. 148 pruebas automáticas.

![Portada de YANA con el mapa de apoyos por ciudad](img/yana-portada.png)

![Chat «Mi apoyo» para pedir y consultar el apoyo](img/yana-chat.png)

![Cuentas transparentes: contratos y cifras oficiales](img/yana-tablero.png)

![Directorio público de contratos y entregas sin duplicados](img/yana-apoyos.png)

*Las personas, solicitudes y entregas de la demo son ficticias. Los contratos de SECOP y las cifras del DANE son reales.*

### CELUPRO V2: sistema de gestión para talleres de celulares

Es la evolución, hecha en la Universidad del Valle, del sistema que uso en mi negocio. El código es privado. Esto es lo que hace:

- **Ingreso de equipos**: cliente, marca y modelo, IMEI, checklist físico y fallas reportadas con cotización.
- **Diagnóstico y repuestos**: el técnico registra el diagnóstico, los repuestos y el estado del equipo.
- **Entrega y garantías**: cierre de la orden y reingreso en garantía.
- **Usuarios y roles**: inicio de sesión con JWT y permisos por rol (administrador, recepción, técnico).
- **Impresión térmica**: tickets y comprobantes en impresora POS (ESC/POS) con cola de impresión.
- **Clientes, inventario y finanzas**: métricas de ganancias y ventas mensuales en el dashboard.
- **Respaldo**: copia y restauración de la base de datos.

**Tecnologías:** Python 3.11, Flask, Flask-JWT-Extended, SQLite, JavaScript, Chart.js, Gunicorn y Render.

![Dashboard de administrador de CELUPRO V2](img/dashboard.png)

![Formulario de nuevo ingreso técnico](img/nuevo-ingreso.png)

*Capturas tomadas con una base de datos de prueba, sin datos de clientes.*

### Contacto

[LinkedIn](https://www.linkedin.com/in/maoyinggomez) · [Correo](mailto:maoying1614@gmail.com)
