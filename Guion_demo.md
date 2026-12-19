# Guion del video demo de InforumGo

Video demo de 7:00, sin audio: esto es lo que digo mientras se proyecta. Cada fila es un tramo, una cosa que se ve, con su tiempo de inicio y fin.

## Acto 1 · Así lo usa tu cliente

| Tiempo | En pantalla | Lo que digo |
|---|---|---|
| 0:00–0:03 | Portada de InforumGo | Esto es InforumGo, desarrollado para Grupo Inforum. |
| 0:03–0:14 | Sofía (empleada) inicia sesión y ve su panel | Empecemos con una empleada. Sofía inicia sesión y en su panel ve sus días de vacaciones disponibles, sus solicitudes y los anuncios. |
| 0:14–0:42 | Sofía solicita vacaciones | Ella solicita vacaciones. El sistema cuenta solo los días hábiles: no toma en cuenta sábados, domingos ni feriados. Exige dos días de anticipación y, si la fecha choca con un feriado como Navidad, no la deja enviar. Corrige las fechas, del 7 al 11 de enero, y el sistema calcula tres días hábiles. |
| 0:42–0:49 | Correo que recibe el jefe | En ese momento el jefe recibe un correo con el resumen y un botón para revisarla. |
| 0:49–1:06 | Carlos (jefe) aprueba y consulta a su equipo | Carlos, jefe de Consultoría, la aprueba en dos clics y deja un comentario. Solo ve las solicitudes de su departamento. Aquí también consulta el saldo de cada persona de su equipo y los días que están por vencer. |
| 1:06–1:11 | Correo de respuesta a Sofía | Y Sofía recibe la respuesta por correo. |
| 1:11–1:21 | Calendario de ausencias | El calendario de ausencias muestra, por colores, quién está de vacaciones, con permiso o incapacidad, y los feriados. |
| 1:21–2:22 | Laura (Recursos Humanos): cuenta de vacaciones, asignaciones y días compensatorios | Ahora Recursos Humanos. Laura administra la cuenta de vacaciones: puede rebajar días, por ejemplo los que alguien tomó antes de usar InforumGo, y cada rebaja queda en un historial con quién la hizo y cuándo. También puede asignar vacaciones directamente: quedan aprobadas al instante y se descuentan del saldo. Y registra días compensatorios: cuando alguien trabaja un feriado, se anota para que luego lo cambie por un día de descanso. |
| 2:22–2:32 | Anuncios y eventos | Los anuncios pueden ser eventos, como la posada navideña. El empleado confirma su asistencia y recibe un recordatorio un día antes. |
| 2:32–3:48 | Gabriela (área comercial): clientes, agenda, plantillas, envíos y tablero | El sistema también cubre el área comercial. Gabriela tiene la cartera de clientes, que puede importar desde Excel. En la ficha de cada cliente registra cada contacto, sea correo, llamada o WhatsApp, y eso actualiza su estado. La agenda de seguimientos le avisa qué clientes llevan días sin atención. Crea plantillas de correo con campos que se llenan solos, como el nombre de la empresa, y hace envíos masivos: elige la plantilla y los clientes, y lo envía de inmediato o lo programa. Cada cliente recibe su correo personalizado. Al final, el tablero comercial resume los clientes contactados por mes, por estado y por sector. |
| 3:48–4:18 | Administrador: roles y permisos | Por último, el administrador controla los roles y permisos. Hay más de noventa permisos agrupados por módulo, y cada rol tiene solo los que necesita. Al crear o editar un rol se marcan los permisos, y el menú de cada usuario se adapta: cada quien ve solo lo que le corresponde. |

## Acto 2 · Por dentro

| Tiempo | En pantalla | Lo que digo |
|---|---|---|
| 4:18–4:20 | Tarjeta: ¿Cómo funciona por dentro? | Ahora veamos cómo funciona por dentro. |
| 4:20–4:33 | Operación · La arquitectura: diagrama y dónde corre | El frontend en Angular está publicado en Firebase y llama a una API en Node.js alojada en Render. La base de datos es MySQL en Aiven. Los archivos van a Cloudinary y los correos salen por Resend. |
| 4:33–4:51 | Código y entrega continua · El repositorio en GitHub: carpetas e historial de commits | Todo el código está versionado en GitHub, en dos repositorios: el backend, organizado en rutas, modelos, middleware y utilidades, y el frontend en Angular. Cada cambio queda registrado como un commit con su historial. |
| 4:51–5:16 | Seguridad · Contraseñas cifradas, token con vencimiento, permisos por rol, CORS y SSL en el código | En seguridad: las contraseñas se guardan cifradas con bcrypt. Al iniciar sesión se entrega un token que vence en ocho horas. Cada petición revisa que el token sea válido y que el usuario tenga el permiso; por ejemplo, para aprobar vacaciones. Solo nuestros dominios pueden llamar a la API y la base de datos se conecta con SSL. |
| 5:16–5:31 | Operación · La base de datos: diagrama de 30 tablas y la solicitud registrada | La base de datos tiene treinta tablas relacionadas. Con esta consulta vemos la solicitud de Sofía: aprobada por Carlos, con la fecha de revisión. Lo que hicimos en el acto uno quedó registrado. |
| 5:31–5:48 | Integración y APIs · Una llamada real a la API (pestaña Red del navegador) | Así se comunican el frontend y el backend: es una API REST. Al aprobar, el navegador envía una petición con el token y los datos de la aprobación, y el servidor responde en formato JSON. Enseguida pide la lista actualizada. |
| 5:48–6:06 | Integración y APIs · Integraciones con Resend y Cloudinary | Los correos se envían con Resend a través de su API, y si hay un fallo momentáneo se reintenta. Los comprobantes de incapacidad se suben a Cloudinary: solo PDF o imágenes de hasta cinco megas, guardados en privado y abiertos con un enlace firmado. |
| 6:06–6:20 | Operación · Los registros de Render (tareas programadas) y los despliegues en Firebase | En producción, los registros de Render muestran las tareas automáticas: vacaciones cada día a las siete, y anuncios y envíos cada cinco minutos. Cada commit se despliega solo. |
| 6:20–6:22 | Tarjeta: Saldo negativo | Para cerrar, un cambio real. |
| 6:22–6:57 | Código y entrega continua · Un cambio de punta a punta: código, pruebas automáticas corriendo en verde, commit, despliegue y resultado en la app | El requerimiento: si se asignan más días de los disponibles, el saldo queda en negativo y se descuenta del siguiente período. Cambié el cálculo en el backend y el aviso en el frontend. Dieciséis pruebas automatizadas pasan en verde. Render desplegó el commit y el frontend se publicó en Firebase. El resultado: Carlos le asigna diez días a Diego, que tiene nueve y medio; el sistema le advierte y su saldo queda en menos medio día, en rojo. |
| 6:57–7:00 | Cierre | Esto es InforumGo. Muchas gracias. |
