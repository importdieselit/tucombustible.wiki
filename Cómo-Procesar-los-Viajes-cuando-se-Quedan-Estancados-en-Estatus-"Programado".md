# Cómo Procesar los Viajes cuando se Quedan Estancados en Estatus "Programado"

**Sistema:** TuCombustible - Base de Datos / Módulo Logística  
**Autor:** Ing. Diego Giordano  
**Fecha de Creación:** 19 de octubre de 2026  

---

## 1. OBJETIVO Y ALCANCE

* **Objetivo:** Guiar al personal del Departamento de Tecnología en la actualización manual del estatus de una planificación de viaje cuando esta queda estancada en estatus `PROGRAMADO` debido al inicio del recorrido antes de la hora estipulada.
* **Alcance:** Aplica para el equipo técnico responsable del soporte y mantenimiento de la base de datos de producción de la plataforma TuCombustible.

---

## 2. REQUISITOS PREVIOS

Antes de iniciar el procedimiento, asegúrese de contar con:
* Credenciales de acceso al cPanel de alojamiento y phpMyAdmin.
* Identificador o código del viaje (`id` en la tabla `viajes`).
* Verificación previa de que la unidad de transporte efectivamente completó la ruta física (consultar en el grupo de WhatsApp de ImporDiesel: *"Operaciones"*).

---

## 3. PROCEDIMIENTO PASO A PASO

### Paso 1: Identificación de la Causa Operativa
1. Cuando un chofer inicia el viaje antes de la fecha u hora programada en el registro de la planificación, la geocerca de la empresa no activa el cambio automático de estatus al salir el vehículo.
2. Como consecuencia, el viaje se mantiene de forma indefinida en estatus `PROGRAMADO`, requiriendo regularización manual en la base de datos.

---

### Paso 2: Acceso a la Base de Datos en cPanel
1. Abra su navegador e ingrese a la interfaz de administración cPanel:  
   `https://impormotor.com.ve:2083`
2. Inicie sesión con las credenciales de administración:
   * **Usuario:** `impormot`
   * **Contraseña:** `}|7tzTqj8mYm`
3. En la sección **Bases de datos**, haga clic en **phpMyAdmin**.
4. En el panel izquierdo de phpMyAdmin, seleccione la base de datos:  
   `impormot_tucombustible`

---

### Paso 3: Confirmación de Cumplimiento del Viaje
Antes de modificar el registro en la base de datos, verifique el estado real del viaje:
1. **Opción A (Tiempo transcurrido):** Se recomienda realizar este ajuste manual dos (2) o tres (3) días después de la fecha indicativa en la planificación original.
2. **Opción B (Verificación directa):** Ingrese al grupo de WhatsApp de ImporDiesel llamado **"Operaciones"** y confirme los reportes/movimientos de la unidad para validar que la descarga o entrega se completó exitosamente.

---

### Paso 4: Actualización Manual del Estatus
1. Dentro de la base de datos `impormot_tucombustible`, abra la tabla **`viajes`**.
2. Ubique el registro correspondiente utilizando el ID del viaje:
   ```sql
   SELECT * FROM viajes WHERE id = ID_VIAJE;

Edite la fila del viaje y cambie el valor del campo status a COMPLETADO:

SQL
UPDATE viajes SET status = 'COMPLETADO' WHERE id = ID_VIAJE;
Guarde los cambios ejecutando la consulta.

4. VALIDACIÓN DEL PROCEDIMIENTO
Verificación en TuCombustible: Ingrese al historial de planificaciones en el módulo de Logística de la plataforma web y confirme que el viaje V-XXXXX ahora se muestra con la etiqueta de estatus COMPLETADO (en color verde).

Verificación de Indicadores: Comprobar que los litros del viaje se suman correctamente al indicador de volumen despachado / Service Level en el Dashboard de Logística.

5. CONSIDERACIONES Y SEGURIDAD
Confirmación Obligatoria: Nunca cambie el estatus a COMPLETADO sin antes haber verificado por el grupo de Operaciones o confirmado el paso del tiempo prudencial. Un cambio anticipado puede alterar la auditoría de inventario en tanques o plantas.

Resguardo de Credenciales: Mantener las claves de acceso a cPanel bajo estricta confidencialidad dentro del departamento técnico.