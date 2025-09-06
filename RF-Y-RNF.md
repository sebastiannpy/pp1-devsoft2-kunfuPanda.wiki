# Requerimientos del Sistema de Monitoreo

## Requerimientos Funcionales

- **RF1:** El sistema debe detectar y notificar la apertura de puertas y ventanas en casas y oficinas.  
- **RF2:** El sistema debe generar alarmas ante accesos no autorizados.  
- **RF3:** El sistema debe permitir monitorear signos vitales de adultos mayores.  
- **RF4:** El sistema debe estar disponible a través de una aplicación web y móvil.  
- **RF5:** Los usuarios deben poder crear y administrar ubicaciones que serán monitoreadas.  
- **RF6:** El sistema debe permitir a los usuarios definir reglas de monitoreo.  
- **RF7:** El sistema debe garantizar la autenticidad de los usuarios para evitar suplantaciones.  
- **RF8:** El sistema debe enviar mensajes automáticos a diferentes celulares en caso de evento.  
- **RF9:** El sistema debe notificar al propietario y familiares en caso de alarma.  
- **RF10:** El sistema debe enviar alertas a policía, bomberos o primeros auxilios cuando corresponda.  
- **RF11:** El sistema debe ofrecer un botón de pánico que debe estar disponible lo más posible.  
- **RF12:** La central debe recibir y procesar todas las señales de monitoreo de los clientes.  
- **RF13:** Los operadores de la central deben poder supervisar las ubicaciones en tiempo real.  
- **RF14:** El sistema debe permitir la generación de reportes de monitoreo entre rangos de fechas.  
- **RF15:** El sistema debe permitir visualizar en un mapa la ubicación y estado de los clientes.  
- **RF17:** El sistema debe generar alarmas cuando se pierda comunicación con una ubicación.  
- **RF18:** El sistema debe permitir hasta 100 operadores simultáneos y registrar todas las actividades de los operadores para auditoría.  
- **RF19:** El sistema debe permitir realizar modificaciones asociadas a cambios de tecnología, corrección de errores y mejoras de algoritmos en menos de 20 horas/hombre.  
- **RF20:** El sistema debe utilizar datos históricos para generar analítica y predicción de incidentes.  
- **RF21:** El sistema central de monitoreo debe estar desarrollado en Python y utilizar PostgreSQL como base de datos.  

---

## Requerimientos No Funcionales

- **RNF1:** El sistema debe procesar señales en menos de 2 segundos.  
- **RNF2:** Una regla definida debe entrar en operación en menos de 5 segundos.  
- **RNF3:** El sistema debe soportar hasta 10,000 señales por minuto en condiciones normales.  
- **RNF4:** El sistema debe soportar hasta 50,000 señales por minuto en condiciones excepcionales.  
- **RNF5:** El ingreso de un usuario debe tomar máximo 3 segundos.  
- **RNF6:** La consulta de eventos y reglas debe presentarse en máximo 2 segundos.  
- **RNF7:** La generación de un reporte debe tomar máximo 3 segundos.  
- **RNF8:** La visualización del estado en mapas no debe superar los 2 segundos.  
- **RNF9:** La notificación por pérdida de comunicación debe emitirse en menos de 1 segundo.  
- **RNF10:** El sistema de monitoreo debe funcionar 7x24x365.  
- **RNF11:** La central de monitoreo debe tener una disponibilidad mínima del 99.95%.  
- **RNF12:** Todos los datos de los usuarios deben mantenerse privados.  
- **RNF13:** El sistema debe garantizar la confidencialidad absoluta de los datos.  
- **RNF14:** El sistema debe garantizar la integridad de los datos de los usuarios.  
- **RNF15:** Se debe impedir la suplantación de identidad en el proceso de configuración de reglas y acceso.  
- **RNF16:** El sistema debe estar diseñado para soportar un crecimiento acelerado de clientes.  
- **RNF17:** La arquitectura del sistema debe completarse en un máximo de 4 meses y el desarrollo total no debe exceder los 12 meses.  
