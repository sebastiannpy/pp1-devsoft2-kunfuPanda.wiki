# Priorización de Atributos de Calidad ASR
## Escenarios de Calidad

### 1. Seguridad
- **Escenario:** Un usuario malintencionado intenta acceder al sistema utilizando credenciales falsas.  
- **Respuesta esperada:** El sistema debe rechazar el acceso, registrar el intento y alertar al administrador.  
- **Importancia:** Alta  
- **Justificación:** Garantiza la confidencialidad e integridad de los datos de los usuarios.  

### 2. Rendimiento
- **Escenario:** Se reciben 10,000 señales de monitoreo por minuto en condiciones normales.  
- **Respuesta esperada:** El sistema procesa todas las señales en menos de 2 segundos.  
- **Importancia:** Alta  
- **Justificación:** El tiempo de respuesta rápido es vital para detectar incidentes en tiempo real.  

### 3. Disponibilidad
- **Escenario:** Un cliente requiere acceso al sistema en un horario nocturno.  
- **Respuesta esperada:** El sistema debe estar disponible 7x24x365 con una disponibilidad mínima del 99.95%.  
- **Importancia:** Alta  
- **Justificación:** El sistema de seguridad no puede permitirse inactividad.  

### 4. Usabilidad
- **Escenario:** Un operador necesita generar un reporte de incidentes en menos de 3 segundos.  
- **Respuesta esperada:** La interfaz debe ser clara y permitir consultas rápidas.  
- **Importancia:** Media  
- **Justificación:** Mejora la eficiencia de los operadores y la satisfacción del usuario.  

### 5. Escalabilidad
- **Escenario:** La base de clientes crece un 200% en menos de 6 meses.  
- **Respuesta esperada:** El sistema debe soportar el crecimiento acelerado sin pérdida de rendimiento.  
- **Importancia:** Alta  
- **Justificación:** Permite que la solución crezca junto con la demanda.  

### 6. Mantenibilidad
- **Escenario:** Se requiere actualizar un algoritmo de detección.  
- **Respuesta esperada:** El cambio debe realizarse en menos de 20 horas/hombre.  
- **Importancia:** Media  
- **Justificación:** Facilita la evolución del sistema frente a nuevas necesidades tecnológicas.  

---

## Priorización Final de Atributos de Calidad

1. **Seguridad** 🔒  
2. **Disponibilidad** 🕒  
3. **Rendimiento** ⚡  
4. **Escalabilidad** 📈  
5. **Mantenibilidad** 🔧  
6. **Usabilidad** 👤  
