CHANGELOG
=========

Este documento es un registro de los cambios más relevantes hechos a la plataforma
en las distintas versiones de la misma.

8.2.2 (2026-12-18)
------------------
* fix: El informe del tutor laboral de FCT mostraba caracteres corruptos en el día y el año de la fecha y en el nombre de la firma cuando se habían rellenado los «otros aspectos» de la valoración

8.2.1 (2026-12-06)
------------------
* chore(security): Actualizadas las dependencias a sus últimas versiones compatibles (Symfony 7.4.25, Twig 3.31, Symfony UX 2.36.3, Doctrine...) para corregir los 54 avisos de seguridad que detectaba `composer audit`, entre ellos dos de gravedad alta en `symfony/http-client` y `symfony/security-http`

8.2.0 (2026-11-18)
------------------
* feat: Nueva variable de entorno `APP_PERSON_SEARCH_PARTIAL` (por defecto `false`, como hasta ahora) que permite buscar personas en los selectores (tutores laborales de FCT, FP dual y FFEOE, gerentes de empresas...) por parte del nombre, de los apellidos o del identificador, en cualquier orden y sin distinguir mayúsculas; sigue ofreciendo crear una persona nueva
* feat(ux): El cuadro de búsqueda de personas indica qué hay que escribir: el identificador (DNI/NIE), el usuario o el correo completos, o parte del nombre, apellidos o identificador si la búsqueda parcial está activada

8.1.1 (2026-11-17)
------------------
* fix: La pantalla de exportación de empresas mostraba sin traducir el título del aviso de elementos omitidos
* fix(ux): Los desplegables de los últimos campos de una tarjeta de formulario ya no quedan recortados por el contenedor al abrirse

8.1.0 (2026-11-17)
------------------
* feat: El listado de empresas registradas tiene un botón «Exportar a Excel» que genera el libro (empresas, centros de trabajo y empleados) en el formato que importa nexo-fp; los centros educativos (CIF de 8 dígitos) se exportan con el CIF S4111001F y su código de centro. Una pantalla previa pregunta si se incluyen como empleados los tutores laborales de los acuerdos de FCT y los convenios de FP dual y FFEOE (de todos los cursos o de uno). Se omiten, avisando en la hoja «Avisos», las empresas con un CIF que nexo-fp rechazaría y los tutores sin DNI/NIE válido
* chore: Nueva dependencia openspout/openspout (versión 4, compatible con PHP 8.2 y superiores) para generar el libro Excel

8.0.5 (2026-11-17)
------------------
* fix: Los selectores con búsqueda remota (tutor laboral por defecto de los acuerdos de FCT, tutores laborales de FP dual y FFEOE, responsable de empresa, etc.) no devolvían resultados y se quedaban con el indicador de carga girando; además, si la búsqueda falla, el indicador se detiene

8.0.4 (2026-11-06)
------------------
* feat: Nueva variable de entorno `APP_TIMEZONE` (por defecto `Europe/Madrid`) que fija la zona horaria de la aplicación en la web y en la consola, sin depender del `php.ini` ni del sistema; si se deja vacía se usa la de PHP
* fix: Las fechas con hora leídas de la base de datos (guardada en UTC) se devuelven en la zona horaria de la aplicación, de modo que también salen en hora local las que se formatean en PHP (correos, informes, CSV); al guardar ya no se altera la zona horaria del objeto de la entidad

8.0.3 (2026-11-05)
------------------
* fix(ux): La barra lateral muestra el logo de la aplicación junto al nombre (el icono de ÁTICA FP si no hay logo configurado)
* perf: Se eliminan más consultas N+1 medidas con los datos reales de un centro: listados del centro (grupos, cursos, enseñanzas, materias, encuestas, cursos académicos), empresas, convocatorias de FCT, planes de formación y programas formativos de FFEOE y FP dual, y formularios de proyecto y evaluación de FP dual; el formulario de proyecto de FP dual pasa de 227 a 37 consultas y el de plan de formación de FFEOE de 172 a 40
* perf: Los informes en PDF (asistencia de FFEOE y FCT, visitas de FCT, evaluación de FFEOE y centros de FP dual) cargan de una vez las actividades, el alumnado y los criterios que muestran
* perf: El permiso de acceso a FFEOE calcula una sola vez por petición las relaciones de la persona con las estancias (antes las repetía en cada permiso)
* chore: La prueba que detecta consultas repetidas cubre más pantallas

8.0.2 (2026-11-03)
------------------
* perf: Se eliminan las consultas N+1 en los listados y formularios de alumnado, profesorado, materias, grupos y estancias de la FFEOE: las personas, asignaciones docentes y estancias se cargan junto a la lista en lugar de una consulta por fila
* perf: Los listados dinámicos calculan sus filtros una vez por renderizado y la lista de centros del usuario se calcula una vez por petición
* chore: Una prueba nueva detecta las consultas repetidas en las pantallas con listas

8.0.1 (2026-11-03)
------------------
* fix: Los avisos muestran los saltos de línea como saltos reales en lugar de «<br />»
* fix: El botón «Nuevo...» de los listados apunta a su formulario
* fix: Los campos de fecha y hora se ven en móviles táctiles (iOS no dibujaba su marco)
* fix: Un valor de fecha no válido en la base de datos lanza la excepción de conversión de Doctrine en lugar de un error de clase inexistente
* ci: Los tests instalan las librerías de JavaScript y compilan Tailwind antes de ejecutarse, con más memoria, y el análisis estático pasa de nuevo

8.0.0 (2026-11-02)
------------------
* feat: Nueva interfaz en toda la aplicación (Tailwind CSS, menú lateral, listados y formularios dinámicos, selectores con búsqueda y editor de texto enriquecido Quill); se retiran Bootstrap, jQuery, Select2, Font Awesome y CKEditor
* feat: La página de inicio pasa a ser un escritorio con un saludo según la hora y el género del perfil y un panel de seguimiento por módulo (FFEOE, FCT y FP dual) con contadores acotados a lo que cada perfil puede ver
* feat: Los menús de sección muestran la descripción de cada opción en la propia tarjeta y «Datos personales» se abre desde «Mi perfil», en la barra lateral
* feat: Migas de pan más cortas (inicio > sección > subsección), con los datos de contexto como subtítulo del título
* feat: Nuevas pantallas de acceso (con panel de marca, campos con etiqueta y botón para ver la contraseña) y de error 403, 404 y 500
* feat: Nuevo icono de la aplicación
* feat: Los menús de FFEOE, FCT y FP dual siguen ese orden, igual que el escritorio
* feat: El calendario de FFEOE muestra solo de lunes a viernes si el plan de formación es de 5 días, salvo que haya jornadas en fin de semana
* feat: Los informes en PDF usan por defecto el tipo de letra Source Sans Pro
* feat: Al subir una plantilla de informe se comprueba que el PDF se pueda leer y que tenga una sola página, porque se repite como fondo de todas las hojas del informe
* chore: Los assets pasan de Webpack Encore a AssetMapper: ya no se necesita Node.js (ver UPGRADE-8.0.md)
* chore: Migración a Symfony 7.4 manteniendo PHP 8.2
* fix: En los campos de contraseña de los móviles se muestran puntos en lugar de un símbolo raro
* docs: El manual de usuario describe la interfaz nueva y se regeneran sus capturas

7.7.0 (2026-10-31)
------------------
* feat: Permitir exportar estado de estancias de FFEOE en formato CSV
* fix: En FP dual vuelve a aparecer en el menú la entrada «Reuniones de tutorización», sin la cual no se podían registrar reuniones desde la aplicación
* fix: Una convocatoria de FCT bloqueada ya no puede ser modificada por la jefatura de departamento (ni la convocatoria, ni su programa formativo, ni sus convenios, ni eliminarla), y se corrige el permiso de los convenios, que estaba invertido
* fix: El «Plan de formación bloqueado» de la FFEOE ya es efectivo y, en FP dual, un proyecto bloqueado ya no puede ser modificado por la jefatura de departamento (ni el proyecto, ni su programa formativo ni sus empresas): lo consulta en solo lectura, y solo lo modifican la administración del centro (y la coordinación en FP dual)
* fix: La jefatura de departamento, la coordinación de FP dual y la gestión de la FFEOE pueden registrar, modificar y eliminar los gastos de desplazamiento de cualquier docente en FCT, FP dual y FFEOE, el responsable económico de la FFEOE ya puede registrarlos, y quien no es el docente ni gestiona ya no puede registrar gastos a nombre de otro
* fix: Al abrir una visita o un contacto de otro docente, la jefatura de departamento ve en el desplegable «Docente» a quien lo registró y puede guardar sin perder el autor
* fix: En la formación en empresa (FFEOE) el responsable económico ya no ve el apartado «Seguimiento» (vacío) ni obtiene un error al abrir «Encuestas», el alumnado ya no abre el listado de valoración y ni el alumnado ni la tutoría laboral abren el listado de evaluación por grupo, a los que su menú no da acceso
* fix: En la formación en empresa (FFEOE) el profesorado que da clase en el grupo ya puede consultar el resumen de evaluación de sus estancias (antes veía un listado vacío) y deja de ofrecérsele el apartado «Seguimiento»
* fix (security): Solucionado un problema por el que no se comprobaba el rol de administrador en la gestión de usuarios
* fix (security): Se elimina el contenido peligroso del texto enriquecido de las encuestas y de los informes de visitas antes de mostrarlo
* fix (security): Limitado el número de intentos de inicio de sesión fallidos y protegido el formulario de entrada con token CSRF
* fix: Ya no se produce un error al consultar las rutas de desplazamiento sin indicar un término de búsqueda
* fix (security): Los permisos que se guardan temporalmente en caché ya no se comparten entre usuarios distintos
* fix: Ya no se produce un error al gestionar una enseñanza cuyo departamento no tiene jefe
* fix (security): Un usuario de una organización ya no puede acceder a datos de otra organización modificando los identificadores de la dirección web
* fix: El responsable económico ya puede consultar los gastos de desplazamiento de la FFE
* fix (security): Un administrador de una organización ya no puede borrar visitas ni comentarios de valoración de otra organización en la FFE y en la FP dual
* fix: Ya no se produce un error al vaciar un campo obligatorio en un formulario de edición, sino que se muestra el error de validación
* fix: Ya no se produce un error al dar de alta una empresa sin rellenar sus datos obligatorios
* fix: Ya no se produce un error al intentar crear una reunión de FP dual sin ser profesorado del curso académico
* fix: La eliminación de usuarios ya no incluye al usuario que la realiza aunque se envíe la petición directamente
* fix (security): Toda la aplicación exige haber iniciado sesión por defecto y la administración global exige ser administrador global, con independencia de las comprobaciones de cada pantalla
* fix (security): La cookie de sesión se marca explícitamente como no accesible desde JavaScript
* fix: La descarga de las plantillas de informe ya no interrumpe el proceso del servidor al terminar
* fix (security): La contraseña de la base de datos ya no se muestra en la lista de procesos ni en los mensajes de error al hacer o restaurar copias de seguridad, y una contraseña vacía ya no deja la operación esperando una entrada por teclado
* feat: Los datos de demostración de la prueba rápida con Docker incluyen dos centros con datos de FCT, FP dual y FFE y usuarios de ejemplo para cada rol
* fix: Las personas con el rol de administrador local ya pueden entrar en la aplicación aunque no sean profesorado ni alumnado del centro que administran
* fix (security): El restablecimiento de la contraseña ya no revela qué direcciones de correo tienen cuenta, y se limita el número de solicitudes por dirección IP
* fix: El enlace de confirmación del cambio de correo electrónico ya funciona sin haber iniciado sesión, igual que el de restablecer la contraseña
* fix (security): La API del seguimiento diario de FCT ya no permite modificar jornadas bloqueadas ni justificar faltas a quien no puede bloquear, y una consulta denegada ya no crea la jornada
* fix: El tutor laboral ya puede marcar la asistencia de las jornadas de FCT sin necesitar permiso para bloquearlas
* fix: Ya no se pueden guardar en el seguimiento diario de FCT horas de actividad negativas o superiores a un día
* fix: El tutor laboral ya puede marcar la asistencia de las jornadas de FP dual sin necesitar permiso para bloquearlas
* fix (security): Las jornadas de un proyecto de FP dual cerrado ya no se pueden modificar desde el seguimiento diario
* fix (security): Ya no se pueden consultar las jornadas de cualquier alumno de la FFE a través de las operaciones del seguimiento diario sin tener acceso a su estancia
* fix: El gestor de la FFE ya puede bloquear jornadas, pasar lista y evaluar en las estancias de su grupo
* fix: Ya no se produce un error al importar ficheros con filas incompletas, líneas en blanco, cursos con un formato inesperado o calendarios con fechas no válidas
* fix: La importación de profesorado valida todo el fichero antes de guardar nada y muestra un aviso en lugar de importar a medias cuando hay filas con datos vacíos o con formato no válido
* fix (security): Los comentarios de evaluación de la FP dual y de la FFE y las asignaciones docentes ya no se pueden borrar abriendo un enlace, sino solo confirmando el borrado en la pantalla correspondiente
* fix: Ya no se genera un aviso interno al comprobar el permiso para borrar un comentario de evaluación de la FFE
* fix: Tras añadir un comentario a una actividad de la valoración de la FFE se vuelve a la pantalla de comentarios, como en FP dual
* fix: Ya no se produce un error al crear o abrir una reunión de FP dual siendo tutor de grupo, jefe de departamento, coordinador o profesorado
* fix (security): Ya no se pueden borrar preguntas de una encuesta que tiene respuestas usando la pantalla de otra encuesta
* fix: Ya no se produce un error al fallar el inicio de sesión cuando la petición incluye una cabecera de autenticación HTTP Basic
* fix (security): Añadir y borrar jornadas del calendario de un acuerdo de FP dual queda restringido al gestor de FP dual y al jefe de departamento, igual que consultarlo
* fix: Las horas de una jornada de FP dual no pueden superar las 24 horas
* fix: El coordinador de FP dual ya puede crear acuerdos (el formulario aparecía solo en lectura) y el jefe de departamento ya puede abrir el formulario de alta
* fix (security): La API de seguimiento de convenios de FCT ya no devuelve las contraseñas cifradas ni los datos de restablecimiento de contraseña de las personas del convenio
* fix (security): La exportación a CSV del seguimiento de la FFE ya no permite que un nombre que empiece por = + - o @ se ejecute como fórmula al abrirlo en una hoja de cálculo
* fix (security): Borrar competencias de una enseñanza queda restringido a quien administra la organización, igual que consultarlas y modificarlas (antes también podían el jefe de departamento y el coordinador de FP dual)
* fix: El gestor de un grupo de la FFE ya puede crear y modificar las actividades del programa formativo, además de listarlas, descargarlas y borrarlas
* fix: El jefe de departamento ya puede gestionar y borrar los contactos de FP dual y de la FFE de sus enseñanzas, como las visitas de FCT
* fix (security): Un administrador de un centro ya no puede borrar profesorado de otro centro enviando sus identificadores en el borrado de profesorado
* fix: Al guardar la matrícula de un alumno se vuelve al listado de matrículas, no al de profesorado
* fix: Ya no se produce un error al mostrar el resultado de la importación de usuarios PASEN cuando alguno ya lo tiene otra persona
* fix: La importación de materias ya no cuenta varias veces como existente una materia que aparece en varias filas del fichero
* fix (security): Un administrador o responsable económico de una organización ya no puede borrar los itinerarios de desplazamiento de otra organización enviando sus identificadores
* fix: El coordinador de la FFE ya puede crear y modificar las sedes de las empresas, además de listarlas y borrarlas
* fix: Ya se puede buscar en el listado de valores de una escala de calificación (antes daba un error)
* fix: Ya no se produce un error al guardar una reunión de FP dual, una visita de FCT o un contacto de FP dual o de la FFE con una fecha no válida o vacía, sino que se muestra el error de validación
* fix: El comando periódico ya no falla cuando un proyecto de FP dual tiene encuestas de alumnado o de empresa configuradas, y los avisos de encuestas sin contestar se envían con la fecha límite bien escrita
* fix: El informe final de FCT ya no muestra el botón de guardar cuando no se puede modificar, en lugar de confirmar un guardado que no se realiza
* fix: El informe de la encuesta de empresas de la FFE ya se puede obtener para cursos académicos con identificador de más de una cifra
* fix: Corregidas las restricciones de los parámetros de 20 direcciones web (nombres mal escritos o sobrantes) que no validaban nada
* fix: Ya se pueden borrar los acuerdos de FP dual que tienen comentarios de evaluación
* fix: El jefe de departamento ya puede obtener el informe de la encuesta de centro de FP dual, como en FCT y en la FFE
* fix: Ya no se produce un error al borrar o copiar acuerdos con identificadores que no existen en FCT y en FP dual
* fix: Al importar competencias, resultados de aprendizaje, criterios y actividades desde texto con saltos de línea de Windows ya no se guarda un salto de línea al final de cada descripción
* fix: El botón de guardar y el token de seguridad de los formularios de encuestas de FCT, FP dual y FFE quedan ahora dentro del formulario
* fix: El jefe de departamento ya puede abrir el formulario de nueva convocatoria de FCT sin que se produzca un error
* fix (security): El jefe de departamento solo puede crear convocatorias de FCT para materias de las enseñanzas de su departamento
* fix (security): En la encuesta de centro de FCT, FP dual y FFE, cada tutor docente solo puede contestar la suya; en nombre de otro solo puede hacerlo quien gestiona la convocatoria, el proyecto o el programa
* fix (security): En la encuesta de centro de la FFE, el profesorado indicado debe ser tutor docente del programa, como ya ocurría en FCT y FP dual
* fix: Ya no se produce un error al buscar en el listado de informes de contactos por centro de trabajo de FP dual, y los listados de informes de contactos solo incluyen tutores docentes de los acuerdos de sus grupos
* fix (security): En FP dual, el informe de resultados de un alumno solo lo ve el profesorado que da clase en su grupo, además de la administración, la coordinación, la jefatura del departamento y la tutoría del grupo
* fix: Ya no se produce un error al borrar gastos de desplazamiento de FCT, FP dual o FFE sin haber seleccionado ninguno
* fix: En los informes de contactos de FP dual, la coordinación ve todo el profesorado y los centros de los proyectos que gestiona, y la jefatura de departamento los de sus enseñanzas, aunque no impartan clase en esos grupos
* fix: La encuesta de centro de FP dual funciona como en FCT y la FFE: la jefatura de departamento accede al listado y ve a los tutores docentes de sus enseñanzas, y la coordinación los de sus proyectos
* fix: Ya no se produce un error al buscar en los listados de informes de FCT ni en el de informes por proyecto de FP dual
* fix: El jefe de departamento ya ve el apartado de informes de FP dual en el menú y puede abrir su índice, como en FCT y la FFE
* fix: Ya no se produce un error al enviar sin empresa el formulario de estancias de la FFE
* fix: Al crear estancias de la FFE por lotes ya no se duplica la estancia de un alumno que ya está en ese centro de trabajo
* fix (security): La migración segura de la base de datos borra ya la copia de seguridad al terminar, salvo que se indique --keep-backup, en lugar de dejarla siempre guardada
* fix: El botón de volver de la encuesta de centro de FCT, FP dual y FFE vuelve ahora al listado del curso académico correcto
* fix: Ya no se puede guardar un curso académico cuya fecha de fin no es posterior a la de inicio
* fix (security): En FP dual, el alumnado de un proyecto y su borrado solo los gestiona quien puede gestionar ese proyecto, no cualquier coordinador o jefe de departamento del centro
* fix: En FCT, la tutoría laboral ya no puede abrir el listado de encuestas del alumnado, que tampoco aparece en su menú
* fix: El responsable económico ya no ve en su menú las escalas de valoración ni las encuestas de FCT, a las que no tiene acceso
* fix: Las preguntas de encuesta de tipo «Número del 0 al 10» no mostraban ninguna opción de respuesta y no se podían contestar
* fix (security): Las personas dadas de alta desde los acuerdos y las empresas (tutorías laborales, gerentes) deben cambiar su contraseña inicial en el primer acceso, y registrarlas sin identificador ya no produce un error
* fix: En FP dual, el responsable económico accede ahora a los gastos de desplazamiento desde el menú, y la tutoría laboral y el profesorado del grupo ya no pueden abrir el listado de encuestas del alumnado, que tampoco aparece en su menú
* fix: En FP dual, el alumnado y el profesorado del grupo ya no pueden abrir el listado de encuestas de empresa, que tampoco aparece en su menú, y las tutorías docentes lo tienen en el suyo
* fix: En FP dual, el profesorado que solo da clase ya no ve una entrada de «Encuestas» vacía en su menú

7.6.3 (2026-05-06)
------------------
* fix: El resumen de desplazamientos de la FFE calcula el kilometraje correcto
* fix: Los tutores duales docentes y de grupo pueden acceder a las encuestas de satisfacción de alumnado
* fix: Arreglado un problema a la hora añadir comentarios en una valoración del desempeño de la FFE

7.6.2 (2026-05-03)
------------------
* fix: Ya se pueden eliminar desplazamientos en la FFE
* fix: Los tutores duales de empresa de la FFE pueden acceder a las encuestas de los tutores de empresa

7.6.1 (2026-03-16)
------------------
* fix (security): Mejorada la solución del problema de seguridad para cubrir todos los casos

7.6.0 (2026-03-16)
------------------
* fix (security): Solucionado un problema de seguridad que permitía a usuarios no autorizados acceder a datos de otros usuarios

7.5.1 (2025-06-24)
------------------
* fix: Solucionado un problema por el que los estudiantes de FFE no podían acceder a las encuestas
* fix: Desactivar cumplimentación de encuestas de otros cursos académicos
* fix: Mostrar correctamente el número de horas en el informe del tutor laboral de FCT
* fix: Solucionado problema al mostrar el resumen de evaluación de FP dual tras la inclusión de decimales
* fix: Solucionado problema al mostrar el resumen de actividades de FCT
* fix: Arreglada errata al comprobar los accesos de los registros de desplazamientos de FFE

7.5.0 (2025-06-05)
------------------
* feat: Implementada gestión de dietas de desplazamiento en la FFE
* fix: Mostrar los planes de formación inicial en los informes de encuesta a las jefaturas de FP

* _ATENCIÓN: Hay actualización de la base de datos_

7.4.1 (2025-06-04)
------------------
* feat: Generación de informes de encuestas de satisfacción de FFE

7.4.0 (2025-06-04)
------------------
* feat: El modelo de datos soporta ahora encuestas de satisfacción para la FFE
* feat: Implementación inicial de encuestas de satisfacción del alumnado de FFE
* feat: Implementación inicial de encuestas de satisfacción de tutor dual de empresa de FFE
* feat: Las calificaciones numéricas de escala de valoración pueden tener hasta 2 decimales
* feat: Soporte interno para escalas de valoración del desempeño negativas

_ATENCIÓN: Hay actualización de la base de datos_

7.3.5 (2025-04-06)
------------------
* chore: Concretar mensaje de error si se accede a un plan de formación con niveles sin RAs definidos
* fix: Impedir que se dejen en blanco las horas de una actividad formativa en el seguimiento FCT
* feat: Ahora se pueden marcar jornadas con ausencias justificadas directamente desde el calendario (FCT)
* fix: Evitar lanzar excepción cuando un usuario intenta acceder pero no pertenece al curso académico actual

7.3.4 (2025-03-25)
------------------
* fix: Mostrar número de horas correcto al cumplimentar una jornada de FCT
* chore: Mostrar informe del tutor laboral de FCT en otra ventana/pestaña
* feat: Permitir agregar hasta dos aspectos más opcionales en el informe del tutor laboral de FCT

7.3.3 (2025-03-23)
------------------
* feat: Permitir generar informe de valoración del desempeño y de evaluación si se añaden observaciones
* fix: Ahora los estudiantes salen en el listado de contactos en su último día
* fix: Mostrar correctamente el número de horas al eliminar jornadas de FCT
* fix: Eliminar actividades formativas repetidas al cumplimentar de nuevo una jornada de FCT

7.3.2 (2025-03-19)
------------------
* fix: Volver del resumen de evaluación de FFE lleva al sitio correcto
* fix: Mostrar número de página correcto en el informe semanal de seguimiento de la FFE

7.3.1 (2025-03-16)
------------------
* feat: Impedir cambiar la fecha de una jornada que coincida con otra existente
* feat: Ignorar actividades del plan de formación inicial importadas no asociadas a CEs
* feat: Pantallas iniciales de informes de evaluación en FFE
* feat: Informe resumen individual de evaluación en FFE
* feat: Añadidas estadísticas en el informe resumen de evaluación individual
* fix: No mostrar promedios si no hay datos
* fix: Considerar el caso de que al importar usuarios PASEN haya personas antiguas con el mismo usuario
* feat: Mostrar resumen de evaluación sin necesidad de generar un informe en FFE

7.3.0 (2025-03-13)
------------------
* feat: Impedir cambiar la fecha de una jornada que coincida con otra existente
* feat: Permitir jornadas de FCT con un número no entero de horas

_ATENCIÓN: Hay actualización de la base de datos_

7.2.9 (2025-02-25)
------------------
* feat: Implementado el informe de valoración del desempeño del tutor dual de empresa (FFE)
* chore: Abrir el informe de valoración del desempeño en una nueva ventana
* chore: Incluir icono en las notificaciones de resultado de la operación
* feat: Generar un nombre de informe descargable que sea más fácil de organizar
* fix: No considerar tramos incompletos a la hora de calcular la duración de la jornada
* feat: Generación del informe de acreditación de asistencia de la FFE

7.2.8 (2025-02-19)
------------------
* feat: Ordenar contactos de FFE de más recientes a más antiguos
* fix: Permitir visualizar detalles de las visitas relacionadas con los estudiantes tutorizados de FFE
* chore: Mostrar correctamente el docente del contacto en la vista de solo lectura
* feat: Gestionar la validación de los tramos de entrada/salida también en el módulo de FP dual
* feat: Ahora se pueden marcar jornadas con ausencias justificadas directamente desde el calendario (FFE)
* chore: Marcar una ausencia en una jornada elimina los tramos horarios si se especificaron (FFE)

7.2.7 (2025-02-18)
------------------
* fix: Arreglada la paginación de la valoración del desempeño en la FFE
* chore: Añadida advertencia sobre actualizaciones de versiones 6.x en el README.md
* fix: La zona horaria no influye a la hora de listar el alumnado de un contacto en la FFE
* feat: Mostrar advertencia si se especifican tramos horarios en una jornada y no coincide con el total asignado
* chore: Listar siempre "apellidos, nombre" en las estancias y ordenar correctamente

7.2.6 (2025-02-15)
------------------
* fix: Mostrar un error más comprensible si se intenta registrar una empresa ya existe
* feat: Indicar si una empresa ya ha sido incorporada a un plan de formación en el formulario de inclusión
* fix: Ordenar estadísticas de actividades formativas correctamente
* fix: El filtrado de planes de formación inicial ahora funciona correctamente
* fix: Crear convenios de colaboración de FP dual antiguos requiere especificar el tutor laboral

7.2.5 (2025-02-08)
------------------
* chore: Ordenar de forma natural las actividades formativas en el plan de formación inicial
* fix: Arreglada la paginación del listado de seguimiento de actividad en la FFE

7.2.4 (2025-02-05)
------------------
* fix: Solucionado un problema que impedía crear planes de formación a las jefaturas de FP
* fix: Permitir a los tutores de grupo de FP dual buscar tutores duales de centro y las empresas
* fix: Bloquear de forma efectiva las actividades formativas valoradas en la FFE

7.2.3 (2025-02-01)
------------------
* chore: Actualizados componentes a la última versión
* fix: Eliminada selección de la plantilla de informe del tutor en FFE
* fix: Mostrar correctamente actividades formativas marcadas en la barra de estadísticas

7.2.2 (2025-01-28)
------------------
* fix: Mostrar el módulo profesional en el informe de plan de formación inicial
* fix: Solucionado un problema de permisos al generar el informe semanal de seguimiento de la FFE
* fix: Solucionado un problema al crear planes de formación nuevos

7.2.1 (2025-01-22)
------------------
* fix: Mostrar horas correcta al cumplimentar una jornada de FFE
* fix: Solucionado un problema de permisos al acceder a la encuesta de tutor docente de FCT
* feat: Marcar una jornada con una falta de asistencia bloquea automáticamente la jornada
* fix: Eliminar correctamente los niveles cuando se quitan de un plan de formación inicial
* feat: Generación de informe con el plan de formación inicial en la FFE

7.2.0 (2025-01-20)
------------------
* chore: Mejorada presentación de las actividades en la valoración del desempeño
* feat: Implementación inicial del registro de contactos con empresas en FFE
* feat: Mostrar información sobre el estudiante en los planes de formación individuales

_ATENCIÓN: Hay actualización de la base de datos y de recursos de frontend_

7.1.2 (2025-01-17)
------------------
* feat: Mostrar concreciones de actividad ordenadas por código en el seguimiento dual
* fix: Arreglado listado de estancias de FFE para la valoración del desempeño

7.1.1 (2025-01-15)
------------------
* fix: Corregido enlace incorrecto al cambiar de día en el seguimiento de FP dual

7.1.0 (2025-01-14)
------------------
* fix: Solucionado un problema al acceder a los planes de formación inicial
* fix: Solucionado enlace de próxima jornada y jornada anterior en el seguimiento de FP dual
* feat: Los tutores duales de grupo pueden modificar los planes de formación, pero no añadir o quitar niveles y asignar otros tutores
* feat: Mostrar faltas de asistencia en la ficha semanal de seguimiento (FCT, dual y FFE)
* feat: Permitir añadir logos personalizados modificando APP_LOGO y APP_LOGO_NAVBAR

7.0.0 (2024-12-24)
------------------
* chore: Actualización de los componentes internos
* feat: Se muestra información útil adicional en las secciones de importación de datos
* feat: Modificado el sistema de extensiones para un soporte inicial de módulos desactivables
* feat: Permitir activar o desactivar módulos desde la interfaz de administración de un curso académico
* chore: Eliminar importación obsoleta de programas formativos desde un CSV
* fix: No eliminar las concreciones marcadas en una jornada bloqueada si se intenta asignarle una falta de asistencia
* fix: Bloqueada actualización de CKEditor4 a la versión 4.22.1 porque las posteriores son con licencia comercial
* feat: Nuevo módulo para la gestión de la fase de formación en empresa
* feat: Las escalas de valoración del desempeño ahora se establecen a nivel de centro educativo, permitiendo su reutilización
* feat: Añadidos comandos para realizar copias de seguridad y restauraciones de la base de datos desde la consola
* feat: Posibilidad de realizar una copia de seguridad antes de ejecutar una migración, restaurando los datos en caso de error
* feat: El calendario de la fase de formación en empresa permite especificar hasta dos decimales en la asignación de horas
* feat: Se puede importar el plan de formación inicial desde un fichero exportado de Séneca

6.2.2 (2024-10-02)
------------------
* fix: Incorporados cambios de la rama 7.x.x para importar correctamente las enseñanzas nuevas de FP

6.2.1 (2024-07-28)
------------------
* feat: Mostrar correo electrónico del estudiante en la sección de información del tutor
* chore: Permitir a los estudiantes ver información del convenio o acuerdo de colaboración en el calendario
* feat: Soporte para detectar como FP los cursos de especialización de la nueva legislación
* fix: Solucionado un problema al mostrar la información del registro de actividades de FCT
* fix: Arreglado el problema que impedía al tutor docente cumplimentar la encuesta de FCT del laboral

6.2.0 (2024-04-23)
------------------
* chore: Mostrar información del estudiante en el desplegable de información del convenio
* feat: Aportar más información sobre estado de las concreciones en la barra desplegable de seguimiento
* fix: Solucionar un problema con las estadísticas si se ha deshabilitado una concreción valorada
* fix: Mostrar valoración de una concreción aunque haya sido deshabilitada
* fix: En los informes de acreditación de asistencia incluir solamente las jornadas bloqueadas
* fix: Si una concreción se ha trabajado y deshabilitado, no mostrarla como no valorada
* chore: Simplificar lógica de estado de la concreción en el listado de seguimiento
* feat: Las concreciones ya valoradas no pueden ser deshabilitadas

6.1.4 (2024-04-02)
------------------
* fix: Considerar los C.F.G.B. como enseñanzas de FP al importar los grupos
* chore: Actualizado mensaje de establecimiento de nueva contraseña
* chore: Actualizados componentes de frontend para evitar problemas al instalarlos

6.1.3 (2024-03-15)
------------------
* fix: Solucionado un problema al registrar acuerdos de colaboración de la FCT
* fix: Solucionado un problema al crear proyectos nuevos de dual y convocatorias de FCT
* chore: Actualizados componentes a la última versión

6.1.2 (2024-03-12)
------------------
* fix: Mostrar versión actualizada
* chore: Mostrar desplegable de selección de centros si hay menos de 8 en vez de menos de 6
* fix: Mostrar encuesta bloqueada para el tutor laboral de FCT si la convocatoria está bloqueada
* chore: Mostrar un candado si la convocatoria de FCT está bloqueada
* chore: Mostrar el candado en algunos listados más
* fix: Mostrar encuestas como bloqueadas si el proyecto de FP dual lo está
* chore: Mostrar un candado si el proyecto de FP dual está bloqueado
* feat: El administrador global puede cambiar los códigos internos de Séneca de departamentos
* fix: Arreglado un problema al mostrar las encuestas del responsable de seguimiento de la FP dual

6.1.1 (2024-02-07)
------------------
* fix: Ajustada migración para funcionar en MariaDB < 10.5.2

6.1.0 (2024-02-06)
------------------
* fix: Solucionada generación de informe de satisfacción de tutor laboral de FCT
* feat: El administrador global puede cambiar los códigos internos de Séneca de materias, cursos y enseñanzas
* feat: Permitir al profesorado del grupo revisar la valoración del desempeño de su alumnado de FP dual

6.0.0 (2023-12-21)
------------------
### CAMBIOS EN LA BASE DE DATOS
* feat: Eliminar centros de trabajo al eliminar una empresa
* chore: Renombrada entidad Visit por Contact en la FCT
* feat: Añadido a la base de datos el seguimiento de las dietas de desplazamiento en FP dual
* feat: Añadida a la base de datos la posibilidad de bloquear convenios y acuerdos
* feat: Gestión de dietas de desplazamiento en la FP dual
* feat: Implementada la lógica de bloqueo de convocatorias de FCT y proyectos de FP dual

5.6.3 (2023-07-07)
------------------
* fix: Los informes de encuestas de tutores laborales de FCT ya se generan correctamente

5.6.2 (2023-06-23)
------------------
* feat: Añadir número de horas realizadas en el informe de acreditación de asistencia

5.6.1 (2023-06-11)
------------------
* feat: Listar los niveles de desempeño y su descripción en la pantalla de evaluación
* fix: El listado de contactos con empresas de FP dual ahora pagina correctamente

5.6.0 (2023-05-09)
------------------
* feat: Eliminar un proyecto de FP dual elimina automáticamente toda su información
* feat: Eliminar una convocatoria de FCT elimina automáticamente toda su información
* chore: Listar correctamente centros educativos a eliminar
* chore: Mostrar el número de versión en el pie de página de la pantalla de entrada
* fix: Arreglado problema al ordenar las preguntas de una encuesta

5.5.0 (2023-05-03)
------------------
* fix: Eliminar una jornada de un calendario de FCT elimina todas las actividades del estudiante
* fix: Solucionado un problema al eliminar un convenio de FP dual
* feat: Navegación entre jornadas de seguimiento de FP dual
* feat: Navegación entre jornadas de seguimiento de FCT
* feat: Permitir visualizar información del convenio en el calendario de seguimiento de FP dual
* feat: Permitir visualizar información del acuerdo en el calendario de seguimiento de FCT
* fix: Arreglar navegación entre jornadas cuando hay zonas horarias

5.4.5 (2023-03-23)
------------------
* fix: Ahora se pueden añadir estudiantes nuevos a un acuerdo de colaboración de FCT ya existente
* feat: Es posible copiar un programa formativo de FCT desde las concreciones de un proyecto de FP dual
* chore: Listar los grupos de alumnado en el listado de niveles
* chore: Listar los niveles en el listado de enseñanzas
* fix: Arreglado problema por el que ciertos acuerdos de colaboración no se listaban en las dietas de desplazamiento
* fix: Solucionado un problema con la paginación de los acuerdos de la FCT de una convocatoria

5.4.4 (2023-03-14)
------------------
* feat: Incorporada la posibilidad de ignorar los días no lectivos al añadir jornadas a un calendario

5.4.3 (2023-03-08)
------------------
* feat: Cuando se importa alumnado, buscar la unidad también por nombre, no solo por código
* fix: Solucionado un problema al eliminar elementos en las escalas de valoración de concreciones

5.4.2 (2023-02-10)
------------------
* feat: Mostrar concreciones deshabilitadas en las estadísticas de seguimiento y en el resumen de evaluación
* feat: Ahora borrar algunos elementos intenta eliminar también otros datos asociados (materias, enseñanzas, etc.)
* fix: Arreglado la copia incorrecta de RAs en los programas formativos de FP dual
* fix: Arreglada la eliminación de acuerdos de colaboración de FCT con sus datos asociados

5.4.1 (2023-02-08)
------------------
* fix: Solucionado un problema que impedía marcar todas las actividades de un convenio al modificarlo

5.4.0 (2023-02-07)
------------------
* fix: Solucionado problema con ciertos accesos si una enseñanza de dual no tiene asignado departamento
* fix: Arreglado un problema al añadir concreciones a un convenio de FP dual
* feat: Ahora se pueden seleccionar o deseleccionar todas las concreciones en los convenios de FP dual
* feat: Ahora se pueden seleccionar o deseleccionar todas las actividades en los acuerdos de FCT

5.3.0 (2023-01-09)
------------------
* fix: Solucionado el error de generación de documentos PDF muy complejos
* feat: Ahora se pueden añadir comentarios a las concreciones de un convenio concreto y desactivar elementos
* fix: Arreglado el problema de acceso al seguimiento por parte del equipo educativo del estudiante de dual

5.2.2 (2022-11-28)
------------------
* fix: Modificada una consulta de encuestas de satisfacción de responsable laboral para evitar un error del ORM
* fix: Solucionado un problema al trabajar con las convocatorias de la FCT
* fix: Mejorada la lógica de detección de importación de profesorado ya existente
* fix: Autenticar en local si no tiene éxito la autenticación por Séneca
* fix: Solucionado un fallo al intentar importar los RAs y CEs de módulos no registrados previamente

5.2.1 (2022-07-03)
------------------
* fix: Solucionado informe de actividades de la FCT si un estudiante participa en más de una convocatoria
* fix: Solucionado otro error con el informe
* fix: Mostrar correctamente el listado de desplazamientos de FCT
* style: Eliminada animación innecesaria al cargar las páginas
* fix: Mostrar correctamente las estadísticas de encuestas cumplimentadas en FCT y dual

5.2.0 (2022-06-13)
------------------
* feat: Implementadas encuestas de la FCT
* feat: Se pueden generar informes de las encuestas de FCT
* fix: Copiar las horas por defecto de entrada y salida del acuerdo en las jornadas nuevas de FCT
* fix: Solucionado un problema que impedía acceder a usuarios relacionados solamente con la FP dual
* fix: Solucionado el problema de acceso de los responsables laborales adicionales a las encuestas de FCT
* fix: Los tutores docentes también pueden cumplimentar las encuestas del tutor laboral de FCT

5.1.0 (2022-05-23)
------------------
* chore: No mostrar más de 5 centros educativos en el desplegable de cambio de centro
* fix: Corregido un problema al listar convenios de colaboración con ciertos perfiles
* chore: Renombrar visitas a empresas de FP dual por contacto con empresas
* feat: Ahora se puede especificar el tipo de contacto con la empresa en la FP dual
* feat: El centro puede configurar los tipos de contacto permitidos en cada curso académico
* feat: En el listado de contactos se puede filtrar por tipos de contacto
* fix: Arreglado el filtrado de convocatorias de FCT
* fix: Solucionado informe de reuniones de tutorización de FP dual
* fix: Solucionado informe de asistencia de FP dual
* fix: Solucionados los informes de evaluación y de programa formativo de FP dual
* fix: A los usuarios que autentican externamente no se les obliga a cambiar la contraseña
* feat: Mostrar errores más descriptivos cuando hay un problema con la importación de ficheros CSV
* chore: Optimizada consulta de listado de acuerdos de FCT
* fix: Los responsables de FP dual pueden acceder al resumen de evaluación de todo el alumnado
* fix: Solucionado error al modificar encuestas sin fecha de comienzo o finalización
* feat: Permitir añadir información adicional al evaluar el desempeño de un estudiante de dual
* feat: Incluir más tipos de preguntas en las encuestas (números del 0-5 y 0-10)
* feat: Mostrar el número de convenio de FP dual en el listado del proyecto
* feat: Generación de un informe de contactos para responsables de seguimiento de FP dual
* feat: Mejorado el flujo de trabajo del informe de contactos de responsables de seguimiento
* feat: Generación de un informe de contactos para centros de trabajo de la FP dual
* fix: Solucionado un problema potencial con la apertura de informes en pestañas nuevas
* feat: Permitir añadir formato a la información de un contacto de FP dual

5.0.0 (2022-04-20)
------------------
* fix: Solucionar problema con la importación de profesorado
* fix: Problema con el informe de asistencia arreglado
* fix: Arregladas las plantillas de informes de encuestas de FP dual
* fix: Comprobar correctamente las encuestas si no están definidas
* fix: Si se intenta forzar un cambio de contraseña no válido, redirigir
* fix: Solucionado otro problema con una plantilla no actualizada
* fix: Intento de solucionar la copia del calendario
* fix: Solucionado problema con la administración de las organizaciones
* feat: Eliminada separación entre personas y usuarios para simplificar la gestión
* chore: Aplicado RectorPHP para actualizar el código
* chore: Eliminado formulario y controlador no usados en la gestión de FCT
* chore: Limpieza de código
* feat: Nuevo informe de resumen de programa formativo de FP dual
* fix: Arregladas estadísticas de actividades en la FCT
* feat: Búsqueda de personas por correo electrónico o identificador
* fix: Asignar usuarios automáticamente al importar alumnado
* feat: Autenticación segura con Séneca. Se permite autenticar alumnado y padres
* fix: Se evita un error cuando se bloquean jornadas pero no hay ninguna actividad realizada
* fix: Mostrar mensaje correcto cuando no hay jornadas bloqueadas en la FCT
* chore: Usar la fecha de fin del acuerdo en el informe de registro de actividades de la FCT
* feat: Mostrar otras actividades anotadas en el registro de actividades de la FCT
* feat: Un administrador puede impersonar un usuario que no haya cambiado la contraseña
* feat: Un acuerdo de FCT puede ser seguido por un tutor docente y laboral adicional opcional
* feat: Importación de usuarios PASEN para el alumnado, habilitando la autenticación por Séneca
* feat: Ahora se pueden modificar los datos del profesorado del centro
* feat: Se pueden incorporar nuevos docentes en un curso académico manualmente
* fix: Solucionado problema al modificar usuarios
* fix: Arreglado un problema con la copia de los programas formativos de los proyectos de FP dual
* feat: Creación de usuarios administradores y centros educativos desde la consola de comandos
* fix: Arreglada validación del perfil de usuario
* fix: Arreglado problema con la creación de acuerdos y convenios
* feat: Permitir elegir cualquier acuerdo de colaboración al copiar calendario de FCT
* feat: Opción de crear una instancia Docker con datos de demostración
* feat: Un convenio de FP dual puede ser seguido por responsables de seguimiento opcionales
* fix: Solucionar un problema al añadir un nuevo responsable o tutor laboral
* feat: Importar resultados de aprendizaje y criterios de evaluación desde Séneca
* fix: Corregido un error de permisos para permitir el despliegue en Docker para Windows
* feat: Incluido un desplegable de cambio rápido de centro educativo
* fix: Mostrar el fichero seleccionado en los formularios que permiten subir ficheros
* fix: Arregladas algunas traducciones que se modificaron de forma no intencionada
* feat: Las encuestas de FP dual se realizan únicamente una vez por curso académico y proyecto
* fix: Los tutores docentes adicionales pueden ahora registrar visitas a estudiantes correctamente
* style: Mejorada la navegación por los menús cuando se usan pantallas pequeñas
* fix: Mostrar correctamente los resultados de las encuestas de FP dual al no indicar curso académico
* feat: Permitir forzar la sobreescritura de los nombres de usuario al importar estudiantes

4.1.0 (2022-02-13)
------------------
* docs: Mejoradas las instrucciones de actualización
* fix: Ajustar .env para que el entorno por defecto sea producción y el motor de bases de datos, MySQL
* fix: Mostrar la fecha del token de cambio de correo electrónico en la zona horaria correcta
* style: Ajustes realizados al CSS principal y eliminación de estilos no utilizados
* chore: Actualizar npm a la última versión en Docker
* fix: Mostrar todos los profesores de FP dual en la lista cuando un responsable crea una visita
* fix: Mostrar correctamente los proyectos al registrar una visita de FP dual
* style: Ajustar el tamaño de los campos del formulario de entrada
* fix: Arreglar selección de grupos y docentes al registrar una visita de FP dual
* fix: Incluir siempre en la lista de profesorado visitante a los responsables de seguimiento de FP dual
* fix: Desactivar el defer en los scripts para permitir la carga de personas en los formularios
* fix: Ajustado script de Docker para arrancar en producción
* fix: Arreglado error 500 que ocurría al intentar generar informes
* fix: Solucionado un problema de incompatibilidad con Twig 2.0
* fix: Eliminado uso obsoleto del codificador de contraseñas
* feat: Permitir abrir informes en una nueva pestaña/ventana
* fix: Solucionado problema con el informe de asistencia de FP dual

4.0.1 (2022-01-20)
------------------
* docs: Añadidas instrucciones críticas para actualizar la configuración

4.0.0 (2022-01-20)
------------------
* chore: La API devuelve los días del calendario de FCT que aún no se ha cumplimentado
* fix: Devolver el 'id' correcto de la jornada de trabajo en la API de seguimiento de la FCT
* feat: Desde la API se puede modificar la hora de inicio/fin de la jornada laboral en la FCT
* fix: Mostrar siempre el alumnado de FP dual al responsable del seguimiento
* chore: Actualizar código a la versión 8.* de MPDF y del componente de migraciones
* chore: Actualizar dependencias para PHP >=7.2 y NodeJS >=16
* chore: Arreglar mensajes "deprecated" para preparar la migración a Symfony 4.4
* feat: Actualizado el estilo de la interfaz para plegar el menú lateral
* feat: Modificada la configuración de Docker para ejecutar la aplicación con los últimos cambios
* docs: Actualizado CHANGELOG, README y UPGRADE con los cambios más relevantes

3.5.4 (2021-05-26)
------------------
* fix: Intento de arreglar la autenticación con Séneca si la contraseña tiene caracteres extraños
* chore: Actualizada la API (v2) para facilitar la implantación de una aplicación Android
* chore: Calcular porcentaje en el registro de actividades de FCT sobre las horas reales del calendario
* fix: Solucionado un problema al llamar a un método
* fix: Arreglado el cambio de hora cuando se registraba un desplazamiento en la FCT

3.5.3 (2021-04-07)
------------------
* fix: Arreglada activación de estudiantes matriculados

3.5.2 (2021-03-21)
------------------
* fix: Arreglado un problema al guardar el acuerdo

3.5.1 (2021-03-21)
------------------
* fix: Solucionado un problema al registrar una visita en dual
* fix: Ahora se pueden asignar antiguos estudiantes como tutores laborales en la FCT

3.5.0 (2020-10-20)
------------------
* feat: Copiar programa formativo desde otro proyecto de FP dual
* feat: Permitir incluir las empresas colaboradoras al copiar desde otro proyecto
* feat: Solo permitir evaluar el desempeño en las concreciones que han sido marcadas como hechas

3.4.0 (2020-09-22)
------------------
* chore: Las visitas se listan ahora agrupadas por docente
* fix: Eliminar los datos asociados al borrar convenios de FP dual
* fix: Solucionado el problema de filtrar por tutor docente en el seguimiento
* fix: Evitar preguntar cuando un usuario tiene varias pertenencias a la misma organización
* fix: Impedir acceder a las visitas de otros tutores docentes
* feat: Generar informe de visitas del tutor docente de FCT
* chore: Mostrar el botón del informe de visitas solamente si hay alguna
* fix: Aplicar las plantillas PDF correctamente a partir de la segunda página
* fix: Permitir que el jefe de departamento pueda consultar las visitas
* fix: Solucionado problema con la actualización del informe del tutor/a de FCT
* chore: Quitar etiquetas de versión si están vacías
* chore: Mostrar actividades no completadas en calendario de FCT
* chore: Dejar la antigua encuesta de seguimiento de FP dual como satisfacción de centro
* fix: Solucionados problemas con los informes de encuestas de FP dual
* fix: Mostrar correctamente el mensaje cuando se pide informe y no hay encuesta asignada
* fix: El último día se puede marcar que se ha visitado al estudiante en la FCT
* chore: Permitir generar el informe de visitas de FCT aunque no haya
* feat: Generar informe de dietas de desplazamiento en la FCT
* feat: Permitir copiar la información de las materias de un curso académico a otro
* feat: El programa formativo de FCT se puede copiar desde otra convocatoria de la misma enseñanza

3.3.0 (2020-06-08)
------------------
* fix: Solucionado un problema de permisos al acceder al seguimiento de la FCT
* fix: No contar de forma múltiple las dietas que visiten más de un acuerdo
* chore: Mostrar solo los días con actividades en el informe de acreditación de asistencia
* fix: Solucionado un problema de redirección en algunas rutas
* feat: Mostrar estadísticas de actividades en el calendario de seguimiento de FCT
* feat: Generar registro de actividades de seguimiento de la FCT
* fix: Solucionado problema con un enlace que dirige al calendario de seguimiento de FCT
* fix: Modificado el listado de tutores en el registro de actividades
* feat: API provisional para el seguimiento de actividades de la FCT
* chore: Mejorado aspecto del registro de actividades de FCT

3.2.0 (2020-04-27)
------------------
* feat: Registro de desplazamientos para la FCT
* feat: Nuevo rol de responsable económico (secretario/a del centro educativo)
* fix: Solucionar orden de fechas en el informe semanal
* chore: Mostrar los criterios de evaluación del programa formativo de forma detallada
* fix: Evitar que se envíe el formulario al registrar un itinerario
* fix: Solucionado problema al eliminar resultados de aprendizaje
* fix: Corregido error al crear una nueva convocatoria de FCT si no se es administrador
* fix: Solucionado problema al generarse el botón "Ir a hoy" en el seguimiento de la FCT
* chore: Ordenar los resultados de aprendizaje por código en los programas formativos
* chore: Ordenar los criterios de evaluación por código en los programas formativos
* fix: Eliminar un acuerdo de colaboración afecta ahora también a su calendario
* fix: Mostrar correctamente el alumnado al especificar la sede visitada

3.1.0 (2020-03-09)
------------------
* feat: Gestión de las visitas a centros de trabajo de la FCT
* fix: Cambiar la fecha de una visita actualiza el listado de alumnado
* fix: Mostrar tutor laboral en la firma del programa formativo de la FCT
* feat: Un acuerdo de colaboración puede ahora tener múltiples estudiantes

3.0.0 (2020-03-04)
------------------
* feat: Soporte inicial del seguimiento de Formación en Centros de Trabajo (FCT)
* feat: Gestión de los acuerdos de colaboración de FCT
* feat: Gestión de los calendarios de los acuerdos de colaboración
* feat: Ahora se pueden especificar los criterios de evaluación de los RA
* feat: Gestión de las actividades del programa formativo
* feat: Listado de los acuerdos para realizar el seguimiento
* feat: Seguimiento de actividades en el calendario
* feat: Los formularios que permiten importar masivamente pueden ahora exportar
* feat: Cumplimentación del informe del tutor/a laboral
* feat: Generación del informe del tutor/a laboral
* feat: Generación del programa formativo individualizado de la FCT
* feat: Eliminada opción de cabecera y pie de página del centro educativo
* feat: Implementadas plantillas predeterminadas (vertical y apaisada) por curso académico
* feat: Permitir dar de alta múltiples acuerdos de colaboración

2.2.3 (2020-02-24)
------------------
* fix: Solucionado un problema al modificar o dar de alta un nuevo convenio

2.2.2 (2020-02-21)
------------------
* fix: Confirmar que se tiene permiso para bloquear jornadas
* fix: Arreglado el registro de nuevas personas por DNI/NIE

2.2.1 (2020-02-21)
------------------
* chore: Ajustado texto de faltas de asistencia para clarificar significado
* fix: Afinados permisos del tutor de grupo a la hora de bloquear/desbloquear

2.2.0 (2020-02-21)
------------------
* chore: Los gerentes de empresas y sedes se seleccionan mediante DNI
* fix: Solucionado un problema con las encuestas de empresa y coordinación
* feat: Gestión de plantillas de informes en PDF
* feat: Hay una sección en las jornadas para indicar actividades adicionales realizadas
* feat: Bloqueo/desbloqueo de semanas completas y considerar semanas de 7 días
* feat: Generación de un informe semanal de actividades realizadas

2.1.0 (2020-01-30)
------------------
* feat: La configuración de evaluación de concreciones se realiza ahora por proyecto, no por curso académico

2.0.5 (2020-01-16)
------------------
* feat: Los docentes de un grupo de FP dual pueden ver las actividades de seguimiento

2.0.4 (2019-12-27)
------------------
* feat: Mostrar todos los datos del convenio al copiar un calendario
* fix: Corregido cambio de fecha al copiar un calendario
* fix: Un proyecto debe tener al menos un grupo de alumnado asociado
* fix: Listado corregido a la hora de eliminar una empresa

2.0.3 (2019-11-20)
------------------
* fix: Solucionado un problema cuando el coordinador de proyecto crea un convenio

2.0.2 (2019-11-18)
------------------
* fix: Restringir el número de horas de una jornada a un mínimo de cero
* fix: Solucionado problema al guardar una valoración del desempeño
* fix: Solucionado problema al guardar una encuesta
* fix: Mostrar convenios del responsable laboral

2.0.1 (2019-11-18)
------------------
* fix: Importar la encuesta de satisfacción del centro desde la versión 1
* fix: Eliminado rol global de coordinador/a de FP
* fix: Arreglado un problema en el formulario al mostrar los datos de un docente

2.0.0 (2019-11-18)
------------------
* feat: ¡IMPORTANTE! Soporte de FP dual basado en proyectos, no en cursos académicos
* feat: Las visitas a los centros de trabajo pueden estar asociadas a proyectos y/o estudiantes en alternancia
* feat: Existe el rol de responsable de seguimiento de un convenio
* feat: Existe el coordinador/a de un proyecto de FP dual
* feat: No es necesario seleccionar las enseñanzas/grupos/módulos de FP dual
* feat: No es necesario que exista una materia para importar actividades
* feat: Se pueden copiar encuestas a la hora de crearlas
* feat: Encuesta de responsable de seguimiento por curso académico y proyecto
* feat: Las preguntas de las encuestas usan editor HTML
* feat: Todos los informes se generan por proyecto
* feat: La mayoría de los listados pueden filtrarse por curso académico
* feat: Separación del alumnado de un proyecto por grupos
* fix: Permitir paginación cuando se filtra un listado
* chore: Renombrada sección de programas formativos de empresa
* fix: Solucionado error producido por la ausencia de jornadas en el seguimiento
* chore: Separados los menús de los bloques de educación y dual del core
* chore: Mejorada la navegabilidad al modificar una visita
* feat: Los centros de trabajo no dependen del curso académico

1.5.3 (2019-11-17)
------------------
* fix: Solucionado error al mostrar un calendario sin jornadas
* fix: Ahora aparecen los estudiantes al generar convenios nuevos

1.5.2 (2019-10-29)
------------------
* fix: Solucionados diversos problemas en la creación de los contenedores con Docker

1.5.1 (2019-06-13)
------------------
* feat: Incluir estadísticas generales en el informe de asistencia

1.5.0 (2019-06-13)
------------------
* feat: Creada sección de generación de informes
* feat: Listar los acuerdos del mismo estudiante ordenados por fecha de comienzo
* feat: Generación del informe de satisfacción de alumnado en la FP dual
* feat: Generación del informe de satisfacción de empresas en la FP dual
* feat: Generación del informe de satisfacción del seguimiento de FP dual
* feat: Generación del informe de acreditación de asistencia del alumnado
* feat: Generación del informe de reuniones de tutorización
* feat: Generación del informe resumen de asistencia del alumnado
* feat: Generación del informe resumen de evaluación
* feat: Personalización del encabezado y pie de página de los informes

1.4.0 (2019-06-10)
------------------
* fix: Mostrar correctamente los días de ausencia
* core: Actualizados componentes a la última versión
* feat: Soporte inicial de encuestas
* feat: Encuestas de alumnado, empresa y profesorado de dual
* feat: Añadir un texto fijo como tipo de respuesta en una encuesta
* feat: Registro de eventos de auditoría para las encuestas
* fix: Al eliminar las respuestas de una encuesta se actualiza correctamente su estado
* feat: La encuesta de profesorado es solo para quien hace seguimiento
* fix: Restringir las encuestas de seguimiento al usuario propio
* feat: Aviso de encuestas no cumplimentadas en plazo
* feat: La encuesta de satisfacción de seguimiento se aplica al curso académico

1.3.0 (2019-04-07)
------------------
* UX: Eliminada duplicidad de enlaces para salir de la aplicación
* fix: Impedir que el script de Docker falle en Windows
* fix: Permitir actualizar concreciones bloqueadas a los responsables
* feat: Permitir actualizar concreciones a los responsables tras la evaluación
* security: Actualizadas dependencias por seguridad
* fix: Solucionado un problema con la copia de calendarios
* fix: Solucionado error al añadir jornadas en el calendario
* fix: La búsqueda en las visitas incluye también las observaciones
* fix: Corregido un error al modificar fechas en las visitas/reuniones
* fix: Solucionada errata al mostrar organizaciones

1.2.0 (2019-01-28)
------------------
* feat: Tareas de mantenimiento periódicas desde la línea de comandos
* feat: Añadido registro de eventos para auditoría

1.1.x (2019-01-24)
------------------
* UX: Mejorada la pantalla de evaluación del convenio
* fix: Solucionado un problema al restablecer la contraseña vía correo electrónico

1.1.0 (2019-01-22)
------------------
* feat: Auditoría de cambios en la base de datos
* UX: Mostrar estadísticas en el calendario del convenio mediante una barra de progreso desplegable
* feat: Se ha incluido una configuración para permitir el despliegue en Docker de la aplicación
* perf: Se ha optimizado el número de consultas a la base de datos
* UX: Las sedes se gestionan ahora desde el formulario de empresas
* feat: Importación masiva de resultados de aprendizaje mediante un cuadro de texto

1.0 (2019-01-15)
----------------
* Primera versión lista para producción
