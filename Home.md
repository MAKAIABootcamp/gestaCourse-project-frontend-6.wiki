# **Bienvenidos a Gestacourse**

> GestaCourse es una aplicación web cuyo propósito es facilitar y mejorar la gestión de la oferta académica, así como la simplificación en el proceso de inscripción a los cursos ofertados por las diversas entidades educativas
> 
> Ya que, normalmente al inscribirse en cursos en línea con procesos de admisión, las personas deben esperar un tiempo determinado sin conocer el desarrollo interno del proceso, lo que genera incertidumbre sobre el resultado. Por esta razón, se propone la creación de una plataforma en línea donde los usuarios puedan explorar una variedad de cursos, realizar su inscripción directamente en la misma página sin depender de herramientas externas como Google Form, entre otras.
> 
>De igual manera, el usuario debe crear una cuenta, la cual le permitirá recibir información constante sobre el estado de su proceso de admisión. Y una vez inscrito, el estudiante podrá utilizar su cuenta para acceder a la plataforma, donde podrá recibir avisos importantes y gestionar otros aspectos relevantes en sus procesos de formación.

## **Clientes Potenciales**

> * Todas instituciones educativas cuyo propósito sea el de realizar cursos de forma virtual.

## **Product Market Fit**

**1. Determinar quién es el usuario o cliente.**
> * Usuario/Cliente: Estudiantes y/o profesionales interesados en inscribirse en cursos de programación en línea.

**2. Identificar qué problemas o necesidades puede tener el usuario o cliente.**
> * Necesidades: Acceso fácil y conveniente a información sobre cursos. Un proceso claro y transparente de inscripción en línea.
> * Problemas: Falta de una plataforma centralizada que brinde una experiencia sin problemas para la inscripción en cursos.

**3. Definir una posible solución o una propuesta de valor.**
> * Solución: Desarrollar una plataforma web intuitiva y fácil de usar que permita a los usuarios explorar cursos, obtener información detallada y completar el proceso de inscripción de manera eficiente.

**4. Especificar las características mínimas del producto mínimo viable (MVP).**
> * Catálogo de cursos en línea con descripciones detalladas.
> * Proceso de inscripción simplificado con formularios claros.
> * Opción de registro e inicio de sesión.
> * Perfiles de usuario para realizar un seguimiento de inscripciones y progreso en los cursos.

**5. Desarrollar un producto mínimo viable.**
> * Crear una plataforma web con el catálogo de cursos y un formulario de inscripción simple.
> * Implementar perfiles de usuario básicos para el seguimiento de inscripciones.
> * Implementación de Registro e inicio de sesión

## **Búsqueda de soluciones similares**

> 1. Blackboard: Ofrece soluciones integrales para la gestión académica, incluyendo planificación de cursos, herramientas de colaboración y sistemas de aprendizaje en línea.
> 2. Canvas by Instructure: Proporciona una plataforma de gestión del aprendizaje (LMS) utilizada por muchas instituciones educativas para la creación y administración de cursos.
> 3. Moodle: Una plataforma de código abierto que permite a los educadores crear cursos en línea personalizados y gestionar interacciones con los estudiantes.
> 4. edX: Una plataforma de cursos en línea masivos y abiertos (MOOC) que colabora con universidades y organizaciones para ofrecer cursos en línea.
> 5. Coursera for Business: Ofrece cursos en línea y programas de aprendizaje para empresas, con opciones de personalización para las necesidades corporativas.

## **Mejoras potenciales que la solución propuesta puede implementar**

> 1. Facilitación de la Oferta Académica: Nuestra aplicación web está diseñada para simplificar todo el proceso de gestión de cursos, desde la planificación hasta la ejecución. Facilitamos la creación de programas académicos, la asignación de recursos y la programación de clases, brindando una experiencia integral.
> 2. Colaboración Eficiente: Fomentamos la colaboración entre los diferentes departamentos académicos, permitiendo una comunicación fluida y una planificación coordinada. La transparencia en el flujo de trabajo es clave para maximizar la eficiencia y garantizar una oferta académica cohesionada.
> 3. Personalización Adaptativa: Reconocemos la diversidad de instituciones académicas y sus necesidades únicas. GestaCourse ofrece una plataforma personalizable que se ajusta a los requisitos específicos de cada institución, asegurando una experiencia adaptada a medida.
> 4. Herramientas de Análisis: Implementamos herramientas analíticas poderosas que permiten a las instituciones evaluar el rendimiento de sus programas académicos. Desde la participación estudiantil hasta la eficiencia operativa, proporcionamos datos significativos para respaldar la toma de decisiones informada

## **Features para el MVP de GestaCourse**

> * El aplicativo deberá tener un menú de navegación en el cual se pueda desplazar por las páginas como lo son: Ofertas e Inscripciones, Acerca de Nosotros e Ingresar (Login). Si el usuario tiene la sesión iniciada en el aplicativo, se deberá reemplazar el texto “Ingresar” por el nombre del usuario y un icono con la foto de perfil del usuario. Este icono con el nombre y la foto de perfil del usuario también deberá tener un menú desplegable en el cual se deberán mostrar 3 opciones.
> > 1. Perfil: Este deberá redirigir al usuario a la sección del perfil del usuario.
> > 2. Mis Cursos: Este deberá redirigir al usuario a la sección de mis cursos o dashboard del usuario.
> > 3. Cerrar Sesión: Este deberá cerrar la sesión del usuario y una vez se cierre debe redirigirlo al home.
>
> * El aplicativo deberá tener una sección llamada “Ofertas e Inscripciones” donde:
> > * Se pueden visualizar todas ofertas de cursos de las diferentes entidades educativas que tengan cupo disponible.
> > * Estas Ofertas de Cursos se visualicen en tarjetas donde se vea la siguiente información:
> > > 1. Imagen referente a la oferta del curso.
> > > 2. Entidad Educativa que oferta el curso.
> > > 3. Costo del Curso.
> > > 4. Fecha de Inicio del Curso.
> > > 5. Fecha de Fin del Curso.
> > * Las tarjetas donde se visualizan cada curso ofertado deberán tener dos botones “Más detalle” y “Inscribirse”. En el botón “Más detalle” se debe redireccionar a los usuarios a otra página donde se mire el detalle completo del curso ofertado. En el botón “Inscribirse” se debe redireccionar al usuario en caso de no estar logueado a la página de iniciar sesión y en caso de estar logueado lo redirigirá al formulario de inscripción de curso.
> > * Se pueden filtrar las diferentes ofertas ingresando por medio de un input una palabra o letra que esté contenida en el nombre de la oferta o la entidad educativa. Este filtro deberá ser interactivo, sin necesidad de botones.
>
> * El aplicativo deberá tener una página donde se vea el detalle completo del curso ofertado como: Presentación del curso, Público objetivo, Horario, Cupos y Valor del Curso. También que tenga el botón de inscribirse, el cual tiene que redireccionar en caso de no estar logueado a la página de iniciar sesión y en caso de estar logueado lo redirigirá al formulario de inscripción de curso.
>
> * El aplicativo deberá tener una sección llamada “Acerca de Nosotros” donde se debe mostrar la información como: ¿Quiénes Somos?, Visión y Misión. En la parte donde se vea la información de ¿Quiénes somos?, deberá tener un botón para “ver más” en caso de que el texto sea muy extenso.
>
> * El aplicativo deberá tener una sección llamada “Inicio de Sesión” donde le permite iniciar sesión al usuario ingresando su email y contraseña, o por medio de una cuenta de Google. También deberá tener un link de redireccionamiento que diga “¿Olvidaste tu contraseña? Haz clic aquí.”, el cual lo deberá redireccionar a la página donde pueda recuperar su cuenta, y otro link de redireccionamiento que diga “¿No tienes cuenta? Regístrate”, el cual deberá redireccionar al formulario de registro en la plataforma. Si el usuario inicia sesión está lo debe redireccionar al dashboard del usuario.
>
> * El aplicativo deberá tener una sección donde el usuario pueda recuperar su contraseña ingresando su dirección de correo electrónico.
>
> * El aplicativo deberá tener un formulario por el cual el usuario pueda crear una cuenta. Este formulario deberá solicitar al usuario los siguientes usuarios:
> > 1. Nombres
> > 2. Apellidos
> > 3. Tipo de identificación
> > 4. Número de Identificación
> > 5. Correo Electrónico
> > 6. Número de teléfono
> > 7. Contraseña
> >
> > También deberá pedirle al usuario que confirme su contraseña y deberá aparecer un icono de confirmación en verde al lado del input una vez ambas contraseñas sean iguales. Una vez enviado el formulario este debe redireccionarlo al inicio de sesión del aplicativo.
>
> * El aplicativo deberá tener un formulario por el cual el usuario se pueda inscribir a un curso ofertado y que tenga cupos disponibles, en este formulario se le pedirá información adicional al usuario según lo requiera la entidad educativa. También una vez enviado el formulario de inscripción debe aparecer un pop up con el mensaje “Se inscribe correctamente en el curso” y este lo redireccionará al dashboard del usuario. El acceso a este formulario solo se permitirá si y sólo si el usuario tiene una sesión abierta y da clic en el botón “Inscribirse” en la sección de algún curso.
>
> * El aplicativo deberá tener una sección llamada “Mis Cursos” o “Dashboard” donde el usuario podrá ver el estado de la solicitud de sus cursos y cancelar su solicitud en caso de requerir, esta cancelación solo se podrá realizar en los tiempos establecidos por la entidad educativa. También en caso de que sean varios los cursos en los cuales el usuario se haya inscrito, el aplicativo deberá permitir la paginación de la información de los cursos. En caso de que haga la cancelación del curso el aplicativo deberá emitir un mensaje de confirmación de la solicitud.
>
> * El aplicativo deberá tener una sección llamada “Mi Perfil” o “Perfil” donde el usuario podrá modificar su información personal y podrá subir una foto de perfil, y tendrá un botón de guardar el cual emitirá un mensaje de confirmación de la solicitud de guardado de la información modificada.
>
> * El aplicativo deberá tener distintos roles de usuario los cual son: 
> > 1. Estudiante o Aspirante
> > 2. Administrador de Cursos
>
> * El aplicativo deberá tener una sección de gestión de cursos, el cual será un CRUD al cual solo tendrá acceso el Administrador de los Cursos. En este CRUD el administrador podrá actualizar, visualizar, ingresar y modificar los diferentes cursos de las diferentes entidades educativas. Al momento de visualizar la información este deberá tener la opción de paginación para poder visualizar todos los cursos, la información deberá mostrarse en forma de tabla y cada curso que se visualice deberá tener dos botones, uno para editar un curso y el otro para eliminar un curso. En la parte superior de tabla donde se muestran los cursos deberá tener buscador en el cual se pueda hacer un filtrado de los cursos y un botón con un texto “Añadir” el cual debe permitir al administrador añadir un curso. En caso de no existir cursos la tabla deberá mostrar un mensaje que diga “Ningún dato disponible en esta tabla”.
>
> * El aplicativo deberá tener una sección de añadir curso, al cual solo se podrá acceder desde el dashboard del usuario administrador mediante el botón “añadir”. En esta sección deberá aparecer un formulario en el cual se ingresa la información del curso nuevo, la información que se debe ingresar es la siguiente.
> > 1. Nombre del Curso
> > 2. Descripción del Curso
> > 3. Tipo de Pago
> > 4. Unidad Académica
> > 5. Imagen relacionada al curso
> > 6. Población Objetivo
> > 7. Categoría
> > 8. Costo o Inversión
> > 9. Fecha de Inicio y fecha de fin
> > 10. Resolución
> > 11. Tipo de Curso
> > 12. Intensidad horaria
> > 13. Fecha de cierre de inscripciones
> > 14. Límite de Cursos
> > 15. Docente
> > 
> > Este formulario deberá tener dos botones, uno de cancelar la creación del curso y otro de guardar el curso. Con cualquiera de las dos acciones deberá emitir un popup de confirmación para la acción. En caso de que el usuario confirme la cancelación de la creación del curso deberá dirigirlo nuevamente al dashboard de gestión de cursos y en caso de que decida confirmar la creación del curso deberá salir una alerta de que se creó correctamente y deberá redirigirlo al dashboard de gestión de cursos.
>
> * El aplicativo deberá tener otra sección donde se pueda editar la información del curso creado, a esta sección sólo podrá tener acceso el administrador de los cursos. En esta sección el usuario podrá editar absolutamente toda la información del curso. Este formulario deberá tener dos botones, uno de cancelación de la edición del curso y otro de guardar la modificación del curso. Con cualquiera de las dos acciones deberá emitir un popup de confirmación para la acción. En caso de que el usuario confirme la cancelación de la modificación del curso deberá dirigirlo nuevamente al dashboard de gestión de cursos y en caso de que decida confirmar la modificación del curso deberá salir una alerta de que se editó correctamente y deberá redirigirlo al dashboard de gestión de cursos.
>
> * El aplicativo no deberá permitir la eliminación de cursos si existen estudiantes inscritos a estos y que el curso ya haya iniciado, en caso de que el usuario administrador quiere eliminar el curso y estas condiciones se cumplan, el aplicativo debe mostrar un mensaje de alerta donde describa dicha información. En caso de querer eliminar un curso no iniciado, el aplicativo deberá mostrar un mensaje de confirmación para proceder a eliminar el curso.

## **Prototipo de alta fidelidad**

[Link de Prototipo de Alta Fidelidad](https://drive.google.com/file/d/1Q84s3R-u8tSDjg4OnmF3FMwUQeLH-oad/view?usp=sharing)
