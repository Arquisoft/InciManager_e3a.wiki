# Acta nº1 (09/03/2018)

Participantes:
- Saúl
- Amelia
- Pelayo
- Francisco

Los motivos de la reunión eran los siguientes:
- Concordar la forma de la base de datos, es decir, qué tablas crear, la relación entre ellas y los atributos tanto de las relaciones como de las propias tablas.
- Ponerse de acuerdo en qué información y en qué formato nos llegan con las incidencias desde los agentes. Además de acordar los prototipos de las vistas que implementaremos en este módulo.
- Definición y reparto de tareas tanto de nuestro módulo como del e3b (escogiendo la parte de poder monitorizar incidencias cada segundo, poder ver las incidencias en un mapa y, por supuesto, que se pueda acceder con user/password).

Respecto a este último punto, hemos concordado hacer issues al estilo de historias de usuario. A la espera de que cada uno de nosotros introduzcamos las mismas, estas son las tareas y su reparto:
- Poder chequear alta de un usuario en el sistema (Fran)
- Poder chequear el usuario que se inicia sesión tiene permisos. (Fran)
- Poder enviar incidencias a inciManager por Servidor Rest. (Amelia)
- Poder guardar incidencias en kafka (asignando un estado a estas y guardadoras antes en la base de datos). (Amelia)
- Poder acceder al sistema con user/password. (Pelayo)
- Realización de fragmentos de navegación de la interface de todo el módulo, así como del footer. (Pelayo)
- Poder ver sus incidencias enviadas y hacer seguimiento. (Saúl)
- Poder buscar incidencias por abiertas, en proceso, etc ... (Saúl)

Hemos acordado también que cada uno hará, en principio, las pruebas de lo que implemente.
La parte adquirida del otro grupo queda pendiente de repartir a la espera de una reunión con ellos.
(13/03/2018) Sobre la reunión con el otro grupo, el lunes 12 no se realiza, faltaba ÁlvaroC, hablamos de hacerla el martes 13, pero después de preguntarles si nos reuníamos hoy o no, deciden que no hace falta, que han hablado entre ellos dos y que si tienen alguna duda nos avisan.

# Acta nº2 (19/03/2018)

Participantes:
- Saúl
- Amelia
- Pelayo
- Francisco

Revisamos lo que tenemos implementado hasta ahora. 
Nos falta añadir la posibilidad de que un agente (no sensor) se loguee en el sistema para dar de alta una incidencia.
Falla buscar un agente en la BD por su usuario y contraseña por temas de encriptación de contraseña.
Surgen dudas sobre modelo de datos y bd que trataremos en próxima reunión.

Se avisa a Álvaro Glez. y Álvaro Cabrero de que en este repositorio hay un modelo de datos inicial que puden coger para su módulo, lo que facilitará la futura integración.

# Acta nº3 (21/03/2018)

Participantes:
- Saúl
- Amelia
- Pelayo
- Francisco

A petición de Fran se hace reunión para tratar el tema del modelo de dominio, BD e intregración del módulo Agentes con InciManager.
Se acuerda intentar hacer ya esa integración para poder llamar a Agentes para verificar si un agente está dado de alta en el sistema.
Se acuerda trabajar con la Entidad Agente (TAGENTES) en lugar de Loader que tenía el módulo Agents.
Se hace reparto de tareas por issues.


# Acta nº4 (26/03/2018)

Participantes:
- Saúl
- Amelia
- Pelayo
- Francisco

Después de la revisión con Labra (en la que nos ha indicado que debemos hacer pruebas urgentemente). Para compensar la diferencias entre los dos proyectos nos vamos a repartir el trabajo de la siguiente manera:
- Pelayo: hacer pruebas unitarias y selenium
- Francisco y Saúl: realizar funcionalidades de Dashboard
- Amelia: sistema kafka de Dashboard y conectarlo con kafka