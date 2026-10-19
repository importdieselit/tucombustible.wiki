# Cómo Eliminar la Duplicidad de Clientes y Verificar Clientes Creados desde una Planificación de Despacho

**Sistema:** TuCombustible - Base de Datos / Módulo Clientes
**Autor:** Ing. Diego Giordano
**Fecha de Creación:** 16 de octubre de 2026

---

## 1. OBJETIVO Y ALCANCE

* **Objetivo:** Guiar al personal del Departamento de Tecnología en la identificación, regularización y depuración de clientes creados de forma rápida desde las planificaciones de despacho, así como en la eliminación segura de registros duplicados sin perder la trazabilidad de los viajes.
* **Alcance:** Aplica para el equipo técnico con permisos directos sobre la base de datos de producción de la plataforma TuCombustible.

---

## 2. REQUISITOS PREVIOS

Antes de iniciar el procedimiento, asegúrese de contar con:
* Credenciales de acceso al cPanel de alojamiento.
* Conocimientos básicos sobre consultas en phpMyAdmin e integridad referencial SQL.
* Identificación clara del cliente duplicado y del cliente correcto (ID de destino) al que se reasignarán los viajes.

---

## 3. PROCEDIMIENTO PASO A PASO

### Paso 1: Acceso a cPanel y phpMyAdmin
1. Abra su navegador e ingrese a la interfaz de administración cPanel:
   `https://impormotor.com.ve:2083`
2. Inicie sesión con las credenciales de administración:
   * **Usuario:** `impormot`
   * **Contraseña:** `}|7tzTqj8mYm`
3. En la sección de **Bases de datos**, haga clic en la herramienta **phpMyAdmin**.
4. En el panel izquierdo de phpMyAdmin, seleccione la base de datos correspondiente:
   `impormot_tucombustible`

---

### Paso 2: Identificación y Regularización de "Clientes Rápidos"
1. Dentro de la base de datos `impormot_tucombustible`, abra la tabla **`clientes`**.
2. Filtre o consulte aquellos registros cuya columna `cliente_rapido` tenga el valor `1`:
   ```sql
   SELECT * FROM clientes WHERE cliente_rapido = 1;

(Estos registros corresponden a clientes creados de forma improvisada directamente desde la pantalla de Planificación de Despacho).
3. Verificación de duplicidad: Antes de regularizar, compruebe si el cliente ya existía previamente en la base de datos y fue creado de nuevo por equivocación del usuario.
4. Si el cliente NO es un duplicado:

Ingrese a editar el registro para completar todos sus datos obligatorios (RUT/RIF, dirección, teléfono, etc.).

En caso de no contar con alguna información oficial al momento, coloque datos ficticios temporales (ejemplo: correo@cambiarcorreo.com).

Para finalizar, cambie el valor del campo cliente_rapido de 1 a 0. Con esto el cliente queda regularizado oficialmente en el sistema.

Paso 3: Depuración y Eliminación de Clientes Duplicados
Si confirma que el cliente rápido (o cualquier otro cliente de la tabla) es un registro duplicado, siga estrictamente estos pasos para evitar errores de clave foránea o registros huérfanos:

Verificación de viajes asociados:
Antes de eliminar el registro duplicado, verifique si tiene operaciones vinculadas en las tablas viajes y despachos_viajes:

SQL
SELECT * FROM viajes WHERE cliente_id = ID_DUPLICADO;
SELECT * FROM despachos_viajes WHERE cliente_id = ID_DUPLICADO;
Reasignación de historial de viajes:
Si el cliente duplicado tiene viajes asociados, actualice dichos registros reasignándolos al ID del cliente correcto:

SQL
UPDATE viajes SET cliente_id = ID_CORRECTO WHERE cliente_id = ID_DUPLICADO;
UPDATE despachos_viajes SET cliente_id = ID_CORRECTO WHERE cliente_id = ID_DUPLICADO;
Eliminación segura:
Una vez verificado que el cliente duplicado ya no posee viajes asociados a su ID, proceda a eliminar el registro duplicado de la tabla clientes:

SQL
DELETE FROM clientes WHERE id = ID_DUPLICADO;
Paso 4: Revisión General de Duplicados en la Tabla Clientes
Si durante la inspección visual u ojeada de la tabla clientes detecta otros clientes duplicados que no tengan la marca cliente_rapido = 1, ejecute el mismo procedimiento descrito en el Paso 3:

Verificar viajes asociados (viajes y despachos_viajes).

Reasignar los registros al cliente principal/correcto.

Eliminar el registro sobrante.

4. VALIDACIÓN DEL PROCEDIMIENTO
Verificación de Integridad: Confirmar que no queden viajes o despachos huérfanos asociados al ID del cliente eliminado.

Verificación en TuCombustible: Ingresar al módulo de Clientes en el sistema web y verificar que la lista no muestre duplicados y que los clientes regularizados (cliente_rapido = 0) aparezcan correctamente listados con su información completa.

5. CONSIDERACIONES Y SEGURIDAD
Atención a Claves Foráneas: Nunca elimine un registro directamente de la tabla clientes sin antes haber reasignado sus viajes en las tablas correspondientes; esto causaría inconsistencias en los reportes operativos y financieros.

Resguardo de Credenciales: Las claves de cPanel y phpMyAdmin son de nivel crítico; mantenerlas bajo estricta confidencialidad dentro del departamento técnico.