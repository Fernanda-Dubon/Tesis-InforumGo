# Guion del video demo de InforumGo

Video demo de 7:00, sin audio: esto es lo que digo mientras se proyecta. Cada fila es un tramo, una cosa que se ve, con su tiempo de inicio y fin.

## Acto 1 · Así lo usa tu cliente

| Tiempo | En pantalla | Lo que digo |
|---|---|---|
| 0:00–0:08 | Portada de InforumGo | Esto es InforumGo, la plataforma que desarrollé para gestionar el personal de Grupo Inforum. |
| 0:08–0:20 | Sofía (empleada) inicia sesión y ve su panel | Sofía, una empleada, inicia sesión y en su panel ve sus días de vacaciones disponibles, sus solicitudes y los anuncios. |
| 0:20–0:45 | Sofía solicita vacaciones | Solicita vacaciones. El sistema cuenta solo días hábiles, exige dos días de anticipación y, si la fecha choca con un feriado como Navidad, no la deja enviar. Corrige las fechas, del 7 al 11 de enero, y el sistema calcula tres días hábiles. |
| 0:45–0:54 | Correo que recibe el jefe | El jefe recibe al instante un correo con el resumen y un botón para revisarla. |
| 0:54–1:12 | Carlos (jefe) aprueba y consulta a su equipo | Carlos, jefe de Consultoría, la aprueba en dos clics y deja un comentario. Solo ve las solicitudes de su departamento y aquí consulta el saldo de cada persona de su equipo. |
| 1:12–1:20 | Correo de respuesta a Sofía | Sofía recibe la respuesta por correo y su saldo de vacaciones se actualiza solo. |
| 1:20–1:29 | Calendario de ausencias | El calendario muestra, por colores, quién está de vacaciones, con permiso o incapacidad, y los feriados. |
| 1:29–1:59 | Laura (Recursos Humanos): cuenta de vacaciones, asignaciones y días compensatorios | Laura, de Recursos Humanos, administra la cuenta de vacaciones: rebaja días, por ejemplo los que alguien tomó antes de usar InforumGo, y cada rebaja queda en un historial con quién la hizo y cuándo. También asigna vacaciones, que quedan aprobadas al instante, y registra días compensatorios cuando alguien trabaja un feriado. |
| 1:59–2:09 | Anuncios y eventos | Los anuncios pueden ser eventos: el empleado confirma su asistencia y recibe un recordatorio un día antes. |
| 2:09–2:59 | Gabriela (área comercial): clientes, agenda, plantillas, envíos y tablero | En el área comercial, Gabriela tiene la cartera de clientes, que puede importar desde Excel. En la ficha de cada cliente registra cada contacto, por correo, llamada o WhatsApp, y la agenda le avisa qué clientes llevan días sin atención. Crea plantillas con campos que se llenan solos, como el nombre de la empresa, y hace envíos masivos, inmediatos o programados, sin repetir la misma plantilla al mismo cliente. El tablero comercial resume los clientes contactados por mes, por estado y por sector. |
| 2:59–3:20 | Administrador: roles y permisos | El administrador controla los roles: hay más de noventa permisos agrupados por módulo y cada rol tiene solo los que necesita. El menú de cada usuario se adapta: cada quien ve solo lo que le corresponde. |

## Acto 2 · Por dentro

| Tiempo | En pantalla | Lo que digo |
|---|---|---|
| 3:20–3:27 | Tarjeta: ¿Cómo funciona por dentro? | Eso es lo que ve el cliente; ahora veamos cómo funciona InforumGo por dentro. |
| 3:27–3:42 | Código y entrega continua · El repositorio en GitHub: rama main e historial de commits | Todo el código está en el repositorio de GitHub: el backend en Node.js y el frontend en Angular. Cada cambio queda en el historial de commits, con su autor y su fecha. |
| 3:42–3:56 | Código y entrega continua · El pipeline de integración y entrega continuas en verde (GitHub Actions) | En cada push, el pipeline de integración continua de GitHub Actions instala el proyecto y corre las pruebas. Si algo falla, se pone en rojo antes de llegar a producción. |
| 3:56–4:10 | Código y entrega continua · Las pruebas automáticas corriendo: 153 en verde | Estas son las pruebas automáticas corriendo: ciento cincuenta y tres, todas en verde. Prueban el cálculo del saldo, las cancelaciones, las asignaciones y la seguridad del inicio de sesión. |
| 4:10–4:20 | Código y entrega continua · Entrega continua: Render despliega el commit | La entrega es continua: cuando el commit llega a main, Render despliega el backend automáticamente y el frontend se publica en Firebase. |
| 4:20–4:41 | Seguridad · Los permisos por rol: alguien sin permiso, bloqueado | Seguridad. Los permisos van por rol. Sofía es empleada y no tiene el permiso de roles: si entra a esa dirección, el sistema la regresa a su panel, y si llama directo a la API, el servidor responde 403, no tienes permiso. |
| 4:41–4:50 | Seguridad · Los headers de seguridad del sitio | El sitio y la API envían headers de seguridad: Content-Security-Policy, X-Frame-Options, que impide mostrarlo dentro de otro sitio, y nosniff. |
| 4:50–5:07 | Seguridad · Un ataque bloqueado: fuerza bruta e inyección SQL | Un ataque bloqueado: si alguien prueba contraseñas por fuerza bruta, al quinto intento fallido el sistema bloquea ese correo quince minutos. Y una inyección SQL en el correo no entra, porque todas las consultas usan parámetros. |
| 5:07–5:18 | Seguridad · Los secretos fuera del código: .gitignore y .env.example | Los secretos están fuera del código: el archivo .env no se sube al repositorio y en producción las claves viven como variables de entorno. |
| 5:18–5:26 | Seguridad · Contraseñas cifradas y sesión con vencimiento | Las contraseñas se guardan cifradas con bcrypt y la sesión es un token que vence en ocho horas. |
| 5:26–5:36 | Integración y APIs · La API documentada (docs/API.md) | Integración y APIs. La API está documentada en el repositorio: cada módulo con sus rutas, cómo autenticarse, ejemplos y códigos de respuesta. |
| 5:36–5:47 | Integración y APIs · Una llamada real a la API (pestaña Red) | Esta es una llamada real a la API: al aprobar, el navegador envía la petición con el token y el servidor responde en JSON. |
| 5:47–5:56 | Integración y APIs · Integraciones con Resend y Cloudinary | Además se integra por API con Resend, que envía los correos, y con Cloudinary, que guarda los comprobantes en privado. |
| 5:56–6:09 | Operación · La arquitectura: diagrama y dónde corre | Operación. La arquitectura: el frontend en Angular corre en Firebase, la API en Node.js en Render y la base de datos MySQL en Aiven, conectada con SSL. |
| 6:09–6:17 | Operación · Los respaldos de la base de datos (Aiven) | Los respaldos: Aiven guarda copias automáticas de la base de datos, y desde aquí se puede restaurar una. |
| 6:17–6:29 | Operación · El monitoreo y las bitácoras de errores (Render) | El monitoreo: las bitácoras de Render muestran cada tarea automática y cualquier error, y la ruta de salud confirma que la API está en línea. |
| 6:29–6:38 | Operación · La base de datos: la solicitud quedó registrada | En la base de datos está la solicitud de Sofía, aprobada por Carlos: lo del acto uno quedó registrado. |
| 6:38–6:54 | Un cambio de punta a punta: saldo negativo | Para cerrar, un cambio real: si se asignan más días de los disponibles, el saldo queda en negativo. Código, pruebas en verde, commit y despliegue: Diego queda con menos medio día, en rojo. |
| 6:54–7:00 | Cierre | Esto es InforumGo: una plataforma probada, segura y lista para usarse. Muchas gracias. |
