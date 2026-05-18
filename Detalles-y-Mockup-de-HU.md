# MASCOTAS
Encargado: Santiago Rincon
## HU01

| Elemento | Descripción |
|----------|------------|
| Nombre de la historia de usuario | Crear cuenta |
| Resumen de la historia de usuario | Como usuario quiero crear una cuenta para acceder al sistema |
| Criterios de aceptación | 1. El sistema permite ingresar nombre, correo y contraseña.<br>2. El correo debe ser único en el sistema.<br>3. La contraseña debe tener mínimo 8 caracteres.<br>4. Todos los campos son obligatorios.<br>5. El sistema registra al usuario correctamente.<br>6. Se muestra mensaje de registro exitoso. |
| Mockup | <img width="292" height="426" alt="image" src="https://github.com/user-attachments/assets/fd7346fb-adeb-4d80-9f25-1b49bac8525b" /> |

  

## HU02

| Elemento | Descripción |
|----------|------------|
| Nombre de la historia de usuario | Consultar mascota |
| Resumen de la historia de usuario | Como usuario quiero consultar la información de mi mascota |
| Criterios de aceptación | 1. El sistema muestra la lista de mascotas registradas.<br>2. El usuario puede seleccionar una mascota.<br>3. Se muestra información como nombre, edad, raza y estado.<br>4. Si no hay mascotas, se muestra un mensaje informativo.<br>5. La información se carga correctamente. |
| Mockup |<img width="315" height="505" alt="image" src="https://github.com/user-attachments/assets/87e579b8-b17f-4654-b163-47fba454b80a" /> |


## HU03

| Elemento | Descripción |
|----------|------------|
| Nombre de la historia de usuario | Registrar mascota |
| Resumen de la historia de usuario | Como usuario quiero registrar una mascota para guardar su información en el sistema |
| Criterios de aceptación | 1. El sistema permite ingresar nombre, edad, raza y tipo de mascota.<br>2. Todos los campos son obligatorios.<br>3. El usuario puede guardar la información.<br>4. La mascota queda registrada correctamente.<br>5. Se muestra mensaje de registro exitoso. |
| Mockup | <img width="324" height="490" alt="image" src="https://github.com/user-attachments/assets/22bbe1fa-3d3e-475a-9775-2c92f63de9fc" /> |


Encargado: Daniel Cruz
## HU04

| Elemento | Descripción |
|----------|------------|
| Nombre de la historia de usuario | Crear evento de vida |
| Resumen de la historia de usuario | Como usuario quiero crear un evento de vida para registrar un evento importante en la vida de la mascota |
| Criterios de aceptación | 1. El sistema permite seleccionar el tipo de evento (adopción, esterilización, fractura u otro).<br>2. El usuario debe ingresar una fecha obligatoria.<br>3. El usuario debe seleccionar la mascota asociada.<br>4. El sistema permite ingresar una descripción opcional.<br>5. El usuario puede adjuntar un archivo o imagen.<br>6. Todos los campos obligatorios deben validarse antes de guardar.<br>7. El sistema registra el evento correctamente.<br>8. Se muestra mensaje de confirmación al guardar. |
| Mockup |<img width="469" height="843" alt="RegistroEvento" src="https://github.com/user-attachments/assets/2ec60e09-2ce3-4758-b749-fcecb6526867" /> |


## HU05

| Elemento | Descripción |
|----------|------------|
| Nombre de la historia de usuario | Consultar eventos de vida |
| Resumen de la historia de usuario | Como usuario quiero ver los eventos de vida de una mascota para consultar momentos importantes de la misma |
| Criterios de aceptación | 1. El sistema muestra una lista de eventos de vida registrados.<br>2. Cada evento muestra nombre de la mascota, tipo de evento y fecha.<br>3. Los eventos se presentan en tarjetas.<br>4. El usuario puede seleccionar un evento para ver más detalles.<br>5. Existe un botón "+" para agregar nuevos eventos.<br>6. Si no hay eventos registrados, se muestra un mensaje informativo.<br>7. Los eventos se ordenan por fecha descendente. |
| Mockup |<img width="473" height="663" alt="EventosVida" src="https://github.com/user-attachments/assets/9df1f12c-5a6c-45ae-9ae2-b434f85e669c" />|


## HU06

| Elemento | Descripción |
|----------|------------|
| Nombre de la historia de usuario | Crear record médico |
| Resumen de la historia de usuario | Como veterinario quiero crear un record médico para dejar constancia de una revisión o tratamiento de la mascota |
| Criterios de aceptación | 1. El veterinario debe seleccionar la mascota.<br>2. Debe seleccionar el tipo de record (consulta, vacuna, cirugía, etc.).<br>3. Debe ingresar la fecha del registro.<br>4. El campo diagnóstico es obligatorio.<br>5. El campo tratamiento es obligatorio.<br>6. El sistema permite ingresar datos adicionales como peso.<br>7. El veterinario puede registrar su nombre.<br>8. Se pueden adjuntar archivos o resultados médicos.<br>9. El sistema valida los campos obligatorios.<br>10. El record se guarda correctamente y se confirma al usuario. |
| Mockup |<img width="466" height="681" alt="RegistroRecord" src="https://github.com/user-attachments/assets/1b060a7c-3e79-4a7e-8b2f-f5c8ace63044" />|


## HU07

| Elemento | Descripción |
|----------|------------|
| Nombre de la historia de usuario | Consultar records médicos |
| Resumen de la historia de usuario | Como veterinario quiero ver los records médicos de una mascota para hacer seguimiento de su proceso médico |
| Criterios de aceptación | 1. El sistema muestra una lista de records médicos.<br>2. Cada record incluye mascota, tipo, fecha y diagnóstico resumido.<br>3. Los records se muestran en tarjetas.<br>4. El usuario puede seleccionar un record para ver el detalle completo.<br>5. Existe un botón "+" para agregar nuevos records.<br>6. Si no hay registros, se muestra un mensaje informativo.<br>7. Los records se ordenan por fecha descendente. |
| Mockup | <img width="449" height="805" alt="Records" src="https://github.com/user-attachments/assets/fff992a3-7e74-46e0-8b81-b026104870e5" /> |

Encargado: Daniel Martínez 

## HU08

| Elemento | Descripción |
|----------|------------|
| Nombre de la historia de usuario | Solicitar adopción |
| Resumen de la historia de usuario | Como adoptante quiero crear una solicitud de adopción para iniciar el proceso de integrar una mascota a mi familia. |
| Criterios de aceptación | 1. El sistema permite al usuario seleccionar la mascota que desea adoptar.<br>2. El sistema requiere ingresar el tipo de vivienda (ej. Casa, Apartamento) y si actualmente tiene otras mascotas.<br>3. Los campos de tipo de vivienda y posesión de mascotas son obligatorios.<br>4. No se permite crear la solicitud si el usuario ya tiene un proceso de adopción activo para la misma mascota.<br>5. El sistema registra la solicitud y la enlaza correctamente con el adoptante.<br>6. Se muestra un mensaje de confirmación de "Solicitud enviada exitosamente". |
| Mockup | <img width="292" height="426" alt="mockup-hu08" src="https://github.com/user-attachments/assets/d1198ee7-0922-4a00-b99f-3625645858dd" /> |


## HU09

| Elemento | Descripción |
|----------|------------|
| Nombre de la historia de usuario | Crear evento de refugio |
| Resumen de la historia de usuario | Como administrador quiero registrar un evento (ej. jornada de adopción) para atraer posibles adoptantes al refugio. |
| Criterios de aceptación | 1. El sistema permite ingresar el nombre del evento, la fecha programada y el tipo de evento.<br>2. El sistema permite asociar el evento a un refugio (`Shelter`) existente.<br>3. La fecha del evento no puede ser una fecha en el pasado.<br>4. Todos los campos (nombre, fecha, tipo y refugio) son obligatorios.<br>5. El sistema guarda el evento y lo refleja en la lista de eventos del refugio.<br>6. Se muestra un mensaje indicando que el evento fue creado exitosamente. |
| Mockup | <img width="292" height="426" alt="mockup-hu09" src="https://github.com/user-attachments/assets/a2110f5f-cd4d-4f20-a7dd-06653b0d5f92" /> |
## HU10

| Elemento | Descripción |
|----------|------------|
| Nombre de la historia de usuario | Registrar convivencia de prueba |
| Resumen de la historia de usuario | Como veterinario quiero registrar una convivencia de prueba para evaluar la adaptación de la mascota en su posible nuevo hogar. |
| Criterios de aceptación | 1. El sistema permite enlazar la convivencia de prueba con un proceso de adopción existente y un veterinario responsable.<br>2. El sistema permite establecer una fecha de inicio y una fecha de fin proyectada para la prueba.<br>3. La fecha de fin no puede ser anterior a la fecha de inicio.<br>4. El sistema permite registrar el estado o resultado de la convivencia.<br>5. El registro se guarda exitosamente en el historial del proceso de adopción.<br>6. Se muestra una alerta visual confirmando que el periodo de prueba ha iniciado o sido registrado. |
| Mockup | <img width="292" height="426" alt="mockup-hu10" src="https://github.com/user-attachments/assets/7e4638bd-ec56-495f-a875-7b5c90b55ecc" /> |

Encargado: Dylan Silva
## HU11

| Elemento | Descripción |
|----------|------------|
| Nombre de la historia de usuario | Gestión y Validación de Solicitudes |
| Resumen de la historia de usuario | Como Encargado de Procesos, quiero un sistema de recepción de formularios para filtrar a los candidatos según los requisitos mínimos de la fundación. |
| Criterios de aceptación | 1. Dado que el encargado accede al sistema, cuando la página carga correctamente, entonces se muestran todos los procesos de adopción registrados en la fundación.<br>2.Dado que el encargado necesita buscar candidatos específicos, cuando aplica uno o más filtros disponibles, entonces la lista se reduce mostrando únicamente los procesos que cumplen con los criterios seleccionados.<br>3. Dado que el encargado aplica filtros muy restrictivos, cuando ningún proceso coincide con los criterios ingresados, entonces el sistema notifica claramente que no existen resultados para esa búsqueda.<br>4.Dado que el encargado desea ver nuevamente todos los procesos, cuando limpia los filtros aplicados, entonces la lista vuelve a mostrar la totalidad de los procesos de adopción sin ninguna restricción. |
| Mockup | <img width="292" height="426" alt="HU11" src="https://github.com/user-attachments/assets/5a83556c-6534-444c-bae6-d8ca434efe0a" />


## HU12

| Elemento | Descripción |
|----------|------------|
| Nombre de la historia de usuario | Monitor de Co-hábitat con Línea de Tiempo |
| Resumen de la historia de usuario | Como Encargado de Procesos, quiero ver un cronograma del periodo de convivencia para rastrear los días restantes y el estado de la prueba. |
| Criterios de aceptación | 1. Se debe implementar un componente de "DateRangePicker" para seleccionar y visualizar startDate y endDate en un calendario.<br>2. La UI debe calcular y mostrar visualmente una cuenta regresiva de los días que faltan para que termine el co-hábitat basado en la endDate.<br>3. Debe existir un formulario de comentarios tipo "Feed" donde se listen las observaciones del veterinario y el adoptante vinculadas al adoptionProcess.<br>4. Si el status de la prueba es diferente a "activo", los campos de edición de fecha deben deshabilitarse (read-only) para proteger la integridad de los datos.|
| Mockup | <img width="355" height="775" alt="Captura de pantalla 2026-05-18 184725" src="https://github.com/user-attachments/assets/5e1708dc-5421-4a9e-b32f-a9066694a90f" /> |


## HU13


| Elemento | Descripción |
|----------|------------|
| Nombre de la historia de usuario | Panel de Control del Proceso |
| Resumen de la historia de usuario | Como Encargado de Procesos, quiero poder actualizar los datos de una prueba de convivencia existente, para corregir fechas, cambiar el estado o reasignar el veterinario según la evolución del proceso. |
| Criterios de aceptación | 1.El sistema carga los datos actuales de la prueba y los muestra precargados en el formulario.<br>2.El encargado puede modificar startDate, endDate, status y veterinianId.<br>3.Al guardar, se envía un PUT con todos los campos y se notifica el resultado.<br>4.Si el estado es diferente a "activo", los campos de fecha se bloquean.<br>5.Si el ID no existe, el sistema muestra un mensaje de error claro.|
| Mockup | <img width="377" height="784" alt="Captura de pantalla 2026-05-18 184656" src="https://github.com/user-attachments/assets/43a2fef4-cf43-4775-a358-e7fa7c7d0117" />

