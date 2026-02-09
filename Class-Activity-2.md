#  **20 Requisitos funcionales**
 

### **Gestión de Usuarios**

Registro de Usuarios: El sistema debe permitir el registro de tres tipos de roles: Estudiante, Empresa y Administrador Universitario. 

Autenticación y Seguridad: El sistema debe gestionar el inicio de sesión mediante el sistema de autenticación nativo de Django. 

Perfil del Estudiante: El estudiante debe poder cargar su CV, listar habilidades técnicas (Stack), nivel de idiomas y áreas de interés. 

Perfil de Empresa: La empresa debe poder crear un perfil corporativo con descripción, ubicación y enlace a su sitio web. 

Verificación de Cuenta: El sistema debe permitir a la universidad validar que los estudiantes registrados pertenecen activamente a la institución. 

### **Gestión de Vacantes y Aplicaciones**

Publicación de Ofertas: Las empresas deben poder crear, editar y cerrar ofertas de prácticas especificando requisitos y habilidades deseadas. 

Buscador Avanzado: El sistema debe permitir a los estudiantes buscar prácticas mediante filtros (ubicación, remuneración, modalidad, y habilidades). 

Gestión de Aplicaciones: El estudiante debe poder aplicar a una vacante con un solo clic y ver el estado de su postulación (Pendiente, En revisión, Rechazado, Seleccionado). 

Notificaciones Automatizadas: El sistema debe enviar correos electrónicos automáticos cuando un estudiante sea preseleccionado para una entrevista. 

Carga de Documentos: El sistema debe permitir la subida y almacenamiento seguro de documentos legales de convenio de prácticas en formato PDF. 

### **Sistema de Recomendaciones  **

Matching de Habilidades: El sistema debe calcular un porcentaje de compatibilidad entre el perfil del estudiante y los requisitos de la vacante. 

Sugerencias Personalizadas: El sistema debe mostrar en el feed del estudiante las 5 mejores ofertas basadas en sus habilidades técnicas registradas. 

Recomendación de Candidatos: Las empresas deben recibir una lista de "Candidatos Sugeridos" para sus vacantes activas basada en el análisis de datos. 

Alertas de Perfil Incompleto: El sistema debe recomendar al estudiante qué habilidades añadir a su perfil para mejorar su compatibilidad con las ofertas actuales. 

### **Análisis de Datos y Dashboards **

Visualización de Métricas (Empresa): El sistema debe mostrar a la empresa gráficos sobre cuántas personas han visto su oferta y cuántas han aplicado. 

Dashboard de Universidad: Los administradores deben ver reportes en tiempo real sobre la tasa de colocación de estudiantes por carrera. 

Reporte de Habilidades Demandadas: El sistema debe generar un informe de las "Top 10 habilidades más buscadas" por las empresas en el último mes. 

Seguimiento de Desempeño: Los coordinadores deben poder registrar y visualizar las calificaciones o evaluaciones finales de los practicantes. 

### **Administración y Mantenimiento:**

Panel Administrativo (Django Admin): El administrador debe tener acceso al panel interno de Django para gestionar bases de datos de forma directa si es necesario. 

Exportación de Datos: El sistema debe permitir descargar reportes de aplicaciones y colocaciones en formatos Excel o CSV para auditorías universitarias. 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

# ## ### **MoSCoW **

### ** M - Must Have **

Estos son los requisitos críticos sin los cuales el proyecto no tendría sentido. 

Registro de Usuarios: Roles para Estudiante, Empresa y Administrador. 

Autenticación: Inicio de sesión y seguridad nativa de Django. 

Perfil del Estudiante: Carga de CV y habilidades técnicas (Stack). 

Publicación de Ofertas: Creación y edición de vacantes por parte de empresas. 

Gestión de Aplicaciones: Botón para aplicar y visualización de estados (Pendiente/Rechazado). 

Panel Administrativo: Uso del Django Admin para gestión de la base de datos. 

### ** S - Should Have **
 

Requisitos de alta prioridad que añaden mucho valor, pero el sistema puede arrancar sin ellos. 

Matching de Habilidades: Algoritmo que calcula la compatibilidad (%) entre perfil y vacante. 

Perfil de Empresa: Información detallada y enlaces corporativos. 

Verificación de Cuenta: Validación institucional de estudiantes. 

Notificaciones: Correos automáticos sobre el estado de la aplicación. 

Carga de Documentos: Subida de convenios en PDF. 

Buscador Avanzado: Filtros por ubicación, remuneración y modalidad. 

### ** C - Could Have ** 

Características que mejoran la experiencia (el "extra") si hay tiempo y recursos. 

Sugerencias Personalizadas: Feed de "Las 5 mejores ofertas para ti" basado en datos. 

Recomendación de Candidatos: Listado de talentos sugeridos para las empresas. 

Dashboard de Universidad: Gráficos de analítica sobre tasas de colocación por carrera. 

Alertas de Perfil: Sugerencias al estudiante para mejorar su perfil según la demanda. 

Visualización de Métricas (Empresa): Gráficos de vistas y aplicaciones por vacante. 

### ** W - Won’t Have 0 **

Requisitos que se dejan para el futuro para no sobrecargar el proyecto inicial. 

Exportación de Datos: Descarga de reportes en Excel/CSV. 

Reporte de Habilidades Demandadas: Análisis histórico de las "Top 10" habilidades. 

Seguimiento de Desempeño: Calificación final del practicante dentro de la plata 

### ** Integrantes:**

Juan Pablo Posso 

Juan Esteban Villada 

Juan José Restrepo 

Tomás Ospina 

Juan Camilo Gómez 

 