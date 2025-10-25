# TC-CLI-01 — Agendar cita en taller (Perspectiva QA)

## Descripción
El objetivo de este caso de prueba es **verificar la correcta funcionalidad del módulo de agendamiento de citas desde el rol del cliente**.  
Como integrante del equipo **QA**, se busca comprobar que el cliente pueda:
- Seleccionar una fecha y franja disponible.
- Registrar los datos requeridos (modelo y síntomas).
- Adjuntar una imagen del equipo.
- Recibir la confirmación visual y por correo electrónico al finalizar el proceso.  
La prueba validará tanto la experiencia del cliente como la integridad del flujo completo (UI, backend y notificaciones).  

---

## Precondiciones
- El sistema se encuentra en el ambiente de **staging** o pruebas controladas.  
- Existe un **usuario cliente** activo con credenciales válidas.  
- Hay **franjas horarias disponibles** en el calendario.  
- El módulo **“Agendar Cita”** está visible en la interfaz del cliente.  
- El servidor de correo (SMTP) está configurado correctamente.  
- El QA tiene acceso a la consola o logs del servidor en caso de fallos.  

---

## DATOs Entrada
| Campo | Valor de prueba |
|--------|-----------------|
| Usuario / Email | cliente.test@ejemplo.com |
| Fecha solicitada | 2025-11-05 |
| Franja horaria | 10:00 – 11:00 |
| Tipo de cita | Cita en taller |
| Modelo | Dell Inspiron 15 |
| Síntomas | No enciende |
| Archivo adjunto | foto_equipo.jpg (JPG, 2 MB) |

---

## Proceso (paso a paso)
1. Iniciar sesión con el usuario `cliente.test@ejemplo.com`.  
2. Ingresar al módulo **“Agendar Cita”**.  
3. Seleccionar la opción **“Cita en taller”**.  
4. En el calendario, elegir la fecha **2025-11-05**.  
5. Escoger la franja horaria **10:00 – 11:00**.  
6. Completar el formulario con los siguientes datos:  
   - Modelo: *Dell Inspiron 15*  
   - Síntomas: *No enciende*  
7. Adjuntar el archivo **foto_equipo.jpg** (verificar validación de tamaño y formato).  
8. Hacer clic en **“Confirmar Cita”**.  
9. Observar el mensaje mostrado en pantalla.  
10. Navegar a la sección **“Mis Citas”** y verificar que la nueva cita se registre correctamente.  
11. Comprobar que el correo de confirmación se reciba en la bandeja del cliente.  
12. Revisar que no existan errores en los logs del sistema o consola.

---

## Resultado Obtenido (RO)
> (El QA completa tras ejecución)

Ejemplo:  
El sistema muestra el mensaje **“Tu cita ha sido agendada con éxito.”**  
La cita se registra correctamente en “Mis Citas” con los datos ingresados.  
El correo de confirmación llega con los detalles de la cita.  
No se detectan errores en consola ni logs del servidor.  

---

## Resultado Esperado (RE)
- Se muestra mensaje de éxito: **“Tu cita ha sido agendada con éxito.”**  
- La cita se registra correctamente en la cuenta del cliente con fecha, franja, modelo y síntomas.  
- El correo de confirmación se envía al cliente con la información completa de la cita.  
- La imagen adjunta se almacena correctamente y se vincula al registro de la cita.  
- No se presentan errores en el sistema durante la ejecución.

---

## Contraste (RO – RE)
| Elemento Evaluado | Resultado Obtenido | Resultado Esperado | Coincidencia | Observaciones |
|-------------------|--------------------|--------------------|--------------|----------------|
| Mensaje en pantalla | “Tu cita ha sido agendada con éxito.” | “Tu cita ha sido agendada con éxito.” | Coincide |
| Registro en “Mis Citas” | Visible con datos correctos | Visible con datos correctos | - |
| Correo de confirmación | Recibido con datos completos | Recibido con datos completos | Incluye ID de cita |
| Imagen adjunta | Guardada correctamente | Guardada correctamente | Verificada |
| Logs del sistema | Sin errores | Sin errores | Limpios |

---

## Estado
| Estado | Ejecutado por | Fecha | Observaciones |
|---------|----------------|--------|----------------|
| Pendiente | QA Tester | _–_ | Listo para ejecutar en entorno de pruebas |
| Aprobado | _QA Tester_ | _–_ | Se cumple funcionalidad completa |
| Fallido | _QA Tester_ | _–_ | Registrar evidencia y reportar bug |

---

