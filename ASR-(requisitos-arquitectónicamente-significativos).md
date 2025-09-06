# ASR (Requisitos Arquitectónicamente Significativos) principales

## 1. Seguridad
- El sistema debe garantizar la **autenticidad** de los usuarios y prevenir suplantaciones.  
- Los datos de los usuarios deben mantenerse **privados, íntegros y confidenciales**.  
- Se debe impedir accesos no autorizados y registrar intentos de intrusión.  

## 2. Disponibilidad
- El sistema debe funcionar **7x24x365** con una disponibilidad mínima del **99.95%**.  
- La central de monitoreo debe estar siempre operativa para recibir y procesar señales.  

## 3. Rendimiento
- El sistema debe procesar señales en **menos de 2 segundos**.  
- La generación de reportes debe tomar un máximo de **3 segundos**.  
- La notificación por pérdida de comunicación debe emitirse en **menos de 1 segundo**.  
- El sistema debe soportar hasta **50,000 señales por minuto** en condiciones excepcionales.  

## 4. Escalabilidad
- El sistema debe estar diseñado para soportar un **crecimiento acelerado de clientes** sin pérdida de rendimiento.  
- Debe permitir hasta **100 operadores simultáneos** supervisando ubicaciones en tiempo real.  

## 5. Mantenibilidad
- El sistema debe permitir **modificaciones asociadas a cambios tecnológicos, corrección de errores y mejoras de algoritmos** en menos de **20 horas/hombre**.  
- La arquitectura debe completarse en un máximo de **4 meses** y el desarrollo total no debe exceder los **12 meses**.  

## 6. Interoperabilidad y Plataforma
- El sistema central de monitoreo debe estar desarrollado en **Python** y utilizar **PostgreSQL** como base de datos.  
- Debe estar disponible a través de una **aplicación web y móvil**.  
