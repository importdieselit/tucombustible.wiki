# Cómo cambiar de Starlink a NetUno y Viceversa en el Balanceador Nómada

**Sistema:** Redes e Infraestructura  
**Autor:** Ing. Diego Giordano  
**Fecha de Creación:** 16 de octubre de 2026  

---

## 1. OBJETIVO Y ALCANCE

* **Objetivo:** Guiar al personal del Departamento de Tecnología en el procedimiento para alternar la fuente de conexión a Internet (Starlink / NetUno) en el balanceador Nómada a través de Omada Controller.
* **Alcance:** Aplica para el equipo técnico responsable de la administración de red e infraestructura de la empresa.

---

## 2. REQUISITOS PREVIOS

Antes de iniciar el procedimiento, asegúrese de contar con:
* Equipo conectado a la red local autorizada.
* Credenciales de acceso al Omada Controller (`admin` / `Arley@1705`).

---

## 3. PROCEDIMIENTO PASO A PASO

### Paso 1: Acceso a la Interfaz de Omada Controller
1. Abra su navegador e ingrese a la dirección IP del balanceador:  
   `https://192.168.30.1`
2. Si el navegador muestra una advertencia indicando que el sitio no es seguro (*Certificado SSL*), haga clic en **`Configuración avanzada`** y luego en **`Continuar a 192.168.30.1 (no seguro)`** o **`Avanzar de todos modos`**.
3. En la pantalla de inicio de sesión de **Omada Controller**, ingrese las credenciales:
   * **Usuario:** `admin`
   * **Contraseña:** `Arley@1705`

### Paso 2: Selección de Organización y Vista de Red
1. En la esquina superior derecha, ubique el desplegable **Organización** y seleccione la opción **`impordiesel-control`**.
2. En la barra lateral izquierda (sidebar), haga clic en la opción **`Mapa`**.

### Paso 3: Configuración del Controlador
1. En el diagrama del mapa de red desplegado, presione sobre el dispositivo **`Controlador`**.
2. Se abrirá un panel lateral/menú de opciones con los enlaces WAN disponibles.

### Paso 4: Alternado de Red (Starlink / NetUno)
1. Active la interfaz de red requerida según el proveedor a utilizar:
   * **NetUno:** `WAN3 - NetUno`
   * **Starlink:** `WAN/LAN4 - StarLink`
2. **REGLA OPERATIVA CRÍTICA:** **No mantenga ambas redes activadas simultáneamente.** Active únicamente la red de destino y asegúrese de desactivar la otra antes de guardar o aplicar los cambios.

---

## 4. VALIDACIÓN DEL PROCEDIMIENTO

* **Verificación de Conexión:** Comprobar que el tráfico saliente navega a través del proveedor seleccionado (NetUno o Starlink) realizando un chequeo de IP pública o prueba de latencia (`ping 8.8.8.8`).
* **Verificación de Exclusividad:** Confirmar en el panel de Omada Controller que solo una de las interfaces WAN (`WAN3` o `WAN/LAN4`) se encuentra activa.

---

## 5. CONSIDERACIONES Y SEGURIDAD

* **Uso exclusivo por contingencia:** Realizar el cambio de red únicamente cuando se requiera mantenimiento o la línea principal presente fallas.
* **Mantenimiento de Credenciales:** Mantener resguardada la clave del controlador y evitar compartirla fuera del personal técnico autorizado.