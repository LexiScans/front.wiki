
## 1. Escaneo de contratos
**Como** usuario  
**quiero** poder escanear un contrato físico desde la cámara de mi dispositivo móvil  
**para** digitalizarlo y enviarlo a la aplicación para su análisis.  

### Criterios de aceptación
- El sistema debe permitir tomar una foto clara de cada página del contrato.  
- El sistema debe unir las páginas escaneadas en un solo documento.  
- El usuario debe visualizar una vista previa del contrato antes de enviarlo.  

---

## 2. Subida de archivos de contrato
**Como** usuario  
**quiero** poder subir un contrato en formato PDF desde mi dispositivo móvil  
**para** que la aplicación lo analice sin necesidad de escanearlo.  

### Criterios de aceptación
- Se deben aceptar al menos archivos en formato PDF y DOCX.  
- El sistema debe validar que el archivo no supere los 10 MB.  
- Si el archivo no es válido, el sistema debe mostrar un mensaje de error claro.  

---

## 3. Anonimato de datos sensibles
**Como** usuario  
**quiero** que mis datos personales y los de la empresa se eliminen del contrato antes de enviarlo a la IA  
**para** proteger mi privacidad y cumplir con las normas de seguridad.  

### Criterios de aceptación
- El sistema debe detectar y eliminar nombres, cédulas, direcciones, correos y NIT.  
- Los datos sensibles deben ser reemplazados por marcadores genéricos (ejemplo: `[NOMBRE]`).  

---

## 4. Interpretación del contrato con IA
**Como** usuario  
**quiero** que la aplicación interprete el contrato y lo explique en lenguaje común  
**para** poder entender fácilmente las condiciones y obligaciones.  

### Criterios de aceptación
- El sistema debe identificar cláusulas importantes (plazos, pagos, penalidades).  
- El resumen debe ser claro, breve y escrito en lenguaje sencillo.  

---

## 5. Seguridad en el procesamiento
**Como** usuario  
**quiero** que el procesamiento del contrato se haga en un entorno seguro  
**para** garantizar que mi información no sea expuesta ni utilizada indebidamente.  

### Criterios de aceptación
- El sistema no debe almacenar datos sensibles en servidores externos.  
- La comunicación entre la app y la IA debe estar cifrada (HTTPS/TLS).  
- El usuario debe ser informado sobre cómo se protege su información.  

---

## 6. Historial de contratos procesados
**Como** usuario  
**quiero** acceder a un historial de contratos previamente analizados  
**para** poder consultar resúmenes anteriores sin necesidad de volver a subirlos.  

### Criterios de aceptación
- El sistema debe mostrar una lista con fecha, nombre del archivo y estado del análisis.  
- El usuario debe poder eliminar contratos del historial cuando lo desee.  
- Los datos sensibles deben mantenerse protegidos incluso en el historial.  

---

## 7. Autenticación y registro de usuarios

**Como** usuario
**quiero** registrarme e iniciar sesión en la aplicación
**para** acceder a mis contratos de forma segura.

### Criterios de aceptación
- El sistema debe permitir registro con correo y contraseña.
- Debe existir opción de autenticación biométrica (huella, FaceID).
- Las contraseñas deben estar cifradas.

---

## 8. Asistente de dudas legales

**Como** usuario
**quiero** poder hacer preguntas adicionales sobre mi contrato al asistente IA
**para** aclarar puntos que no entienda del resumen.

### Criterios de aceptación
- El sistema debe aceptar preguntas en lenguaje natural.
- La IA debe responder basándose en el contrato cargado.
- Debe mostrar advertencia de que no reemplaza asesoría legal profesional.

---

## 9. Eliminación segura de contratos

**Como** usuario
**quiero** poder eliminar definitivamente un contrato de la aplicación
**para** asegurarme de que mis datos no queden almacenados.

### Criterios de aceptación
- Al eliminar, el contrato debe borrarse tanto localmente como del servidor.
- El sistema debe mostrar confirmación de borrado irreversible.
- Debe quedar registro de la acción en el historial de usuario.

---

## 10. Recomendaciones legales básicas

**Como** usuario
**quiero** recibir recomendaciones generales sobre cláusulas riesgosas en mi contrato
**para** tomar mejores decisiones antes de firmar.

### Criterios de aceptación
- El sistema debe marcar cláusulas con posibles riesgos (ejemplo: penalidades excesivas).
- El usuario debe recibir un aviso en lenguaje sencillo.
- El sistema debe incluir un descargo de responsabilidad aclarando que no sustituye asesoría legal profesional.