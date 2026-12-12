# Guion del video demo de InforumGo

Lo que se dice mientras se proyecta el video demo (7:00, sin audio). Una fila por cada cosa que se ve, con su minuto de inicio y su duración. El texto está medido para leerse con calma (unas 130 palabras por minuto).

## Acto 1 · Así lo usa tu cliente

| Minuto | Duración | En pantalla | Lo que digo |
|---|---|---|---|
| 0:00 | 3 s | Portada de InforumGo | Esto es InforumGo, desarrollado para Grupo Inforum. |
| 0:03 | 9 s | Sofía (empleada) inicia sesión y ve su panel | Sofía, una empleada, inicia sesión y en su panel ve sus días de vacaciones disponibles, sus solicitudes y los anuncios. |
| 0:12 | 24 s | Sofía solicita vacaciones | Solicita vacaciones. El sistema cuenta solo días hábiles, exige dos días de anticipación y, si la fecha choca con un feriado como Navidad, no la deja enviar. Corrige las fechas, del 7 al 11 de enero, y el sistema calcula tres días hábiles. |
| 0:36 | 6 s | Correo que recibe el jefe | El jefe recibe al instante un correo con el resumen y un botón para revisarla. |
| 0:42 | 15 s | Carlos (jefe) aprueba y consulta a su equipo | Carlos, jefe de Consultoría, la aprueba en dos clics y deja un comentario. Solo ve las solicitudes de su departamento y aquí consulta el saldo de cada persona de su equipo. |
| 0:57 | 4 s | Correo de respuesta a Sofía | Sofía recibe la respuesta por correo. |
| 1:01 | 9 s | Calendario de ausencias | El calendario muestra, por colores, quién está de vacaciones, con permiso o incapacidad, y los feriados. |
| 1:10 | 45 s | Laura (Recursos Humanos) | Laura, de Recursos Humanos, administra la cuenta de vacaciones: rebaja días, por ejemplo los que alguien tomó antes de usar InforumGo, y cada rebaja queda en un historial con quién la hizo y cuándo. También asigna vacaciones, que quedan aprobadas al instante, y registra días compensatorios cuando alguien trabaja un feriado. |
| 1:55 | 8 s | Anuncios y eventos | Los anuncios pueden ser eventos: el empleado confirma su asistencia y recibe un recordatorio un día antes. |
| 2:03 | 54 s | Gabriela (área comercial) | En el área comercial, Gabriela tiene la cartera de clientes, que puede importar desde Excel. En la ficha de cada cliente registra cada contacto, por correo, llamada o WhatsApp, y la agenda le avisa qué clientes llevan días sin atención. Crea plantillas con campos que se llenan solos, como el nombre de la empresa, y hace envíos masivos, inmediatos o programados, sin repetir la misma plantilla al mismo cliente. El tablero comercial resume los clientes contactados por mes, por estado y por sector. |
| 2:57 | 23 s | Administrador: roles y permisos | El administrador controla los roles: hay más de noventa permisos agrupados por módulo y cada rol tiene solo los que necesita. El menú de cada usuario se adapta: cada quien ve solo lo que le corresponde. |

## Acto 2 · Por dentro

| Minuto | Duración | En pantalla | Lo que digo |
|---|---|---|---|
| 3:20 | 2 s | Tarjeta: ¿Cómo funciona por dentro? | Ahora veamos cómo funciona por dentro. |
| 3:22 | 14 s | Código · Repositorio en GitHub: ramas e historial de commits | Todo el código está en GitHub, en dos repositorios: el backend en Node.js y el frontend en Angular. Cada cambio queda registrado como un commit, con su autor, su fecha y su historial. |
| 3:36 | 14 s | Código · Pipeline de GitHub Actions en verde | En cada push, GitHub Actions corre el pipeline de integración continua: instala el proyecto y ejecuta las pruebas. Si algo falla, el pipeline se pone en rojo antes de llegar a producción. |
| 3:50 | 14 s | Código · Pruebas automáticas corriendo (153 en verde) | Estas son las pruebas automáticas: ciento cincuenta y tres, todas en verde. Prueban el cálculo del saldo, las cancelaciones, las asignaciones y la seguridad del inicio de sesión, sin tocar la base de datos real. |
| 4:04 | 12 s | Código · Entrega continua: Render y Firebase publican el commit | Y la entrega es continua: cuando el commit llega a main, Render despliega el backend solo y el frontend se publica en Firebase. |
| 4:16 | 16 s | Seguridad · Usuario sin permiso bloqueado | Seguridad. Sofía es empleada y no tiene el permiso de roles. Si escribe la dirección de esa pantalla, el sistema la regresa a su panel; y si llama directo a la API, el servidor responde 403: no tienes permiso. |
| 4:32 | 14 s | Seguridad · Contraseñas y sesión en el código | Las contraseñas se guardan cifradas con bcrypt, la sesión es un token que vence en ocho horas y cada ruta revisa el permiso del rol. Solo nuestros dominios pueden llamar a la API. |
| 4:46 | 12 s | Seguridad · Headers de seguridad del sitio | El sitio y la API envían headers de seguridad: la política de contenido, la que impide mostrarlo dentro de otro sitio y la que evita que el navegador adivine el tipo de archivo. |
| 4:58 | 18 s | Seguridad · Ataque bloqueado: fuerza bruta e inyección SQL | Un ataque: si alguien prueba contraseñas una tras otra, al quinto intento fallido el sistema bloquea ese correo quince minutos. Y si escribe una inyección SQL en el correo, no entra, porque todas las consultas usan parámetros. |
| 5:16 | 10 s | Seguridad · Secretos fuera del código | Las claves no están en el código: el archivo .env está excluido del repositorio y en producción viven como variables de entorno. |
| 5:26 | 12 s | APIs · API documentada | La API está documentada en el repositorio: cada módulo con sus rutas, cómo autenticarse, ejemplos de petición y los códigos de respuesta. |
| 5:38 | 14 s | APIs · Una llamada real en la pestaña Red | Esta es una llamada real: al aprobar, el navegador envía la petición con el token y los datos de la aprobación, y el servidor responde en JSON. |
| 5:52 | 14 s | APIs · Integraciones: Resend y Cloudinary | Se integra con dos servicios por su API: Resend envía los correos y reintenta si falla, y Cloudinary guarda los comprobantes de incapacidad en privado, con enlace firmado. |
| 6:06 | 14 s | Operación · Arquitectura: diagrama y dónde corre | La arquitectura: el frontend en Angular corre en Firebase, la API en Node.js en Render y la base de datos MySQL en Aiven, conectada con SSL. |
| 6:20 | 10 s | Operación · Base de datos: la solicitud quedó registrada | La base de datos tiene treinta tablas relacionadas. Aquí está la solicitud de Sofía, aprobada por Carlos: lo del acto uno quedó registrado. |
| 6:30 | 12 s | Operación · Bitácoras de Render | En producción, las bitácoras de Render muestran las tareas automáticas, como las vacaciones cada día a las siete, y cualquier error que ocurra. |
| 6:42 | 15 s | Un cambio de punta a punta: saldo negativo | Para cerrar, un cambio real: si se asignan más días de los disponibles, el saldo queda en negativo. Código, pruebas en verde, commit y despliegue: Diego queda con menos medio día, en rojo. |
| 6:57 | 3 s | Cierre | Esto es InforumGo. Muchas gracias. |
