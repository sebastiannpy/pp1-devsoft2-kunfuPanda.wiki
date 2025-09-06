
#  Vista de Contexto

La vista de contexto muestra cómo el sistema de monitoreo de ABC interactúa con sus actores externos.

##  Actores Primarios

- **Clientes**  
  Interactúan con el sistema a través de aplicaciones móviles y web para gestionar ubicaciones, definir reglas y activar el botón de pánico.

- **Operadores de la Central**  
  Monitorean señales, visualizan alarmas y estados en el mapa, y gestionan la plataforma desde la central.

##  Sistemas Externos

- **Dispositivos de Monitoreo**  
  Sensores instalados en las ubicaciones de los clientes que envían señales (puertas, temperatura, CO₂, humo, gas) a la central.

- **Servicios de Emergencia**  
  Policía, bomberos y servicios de primeros auxilios que reciben alarmas automáticas desde el sistema.

- **Familiares de Clientes**  
  Reciben notificaciones de eventos o alarmas generadas por el sistema.

- **Servicios de Análisis (Futuro)**  
  Sistema externo o módulo interno que procesa datos históricos para generar modelos predictivos.

---

#  Vista Funcional

La vista funcional descompone el sistema en sus componentes principales y muestra cómo interactúan para cumplir los requerimientos.

##  Módulo de Gestión de Clientes y Ubicaciones

- **Funcionalidad**:  
  Registro, autenticación y gestión de perfiles. Permite crear ubicaciones y definir reglas de monitoreo.

- **Tecnologías**:  
  Aplicaciones web y móviles, base de datos para usuarios.

## Módulo de Recepción y Procesamiento de Señales

- **Funcionalidad**:  
  Recibe señales en tiempo real desde sensores. Escalable para hasta 50,000 señales por minuto. Procesamiento en menos de 2 segundos.

- **Tecnologías**:  
  Python, posible uso de message broker para ingesta.

## Módulo de Motor de Reglas y Acciones

- **Funcionalidad**:  
  Evalúa señales contra reglas definidas por el usuario. Dispara acciones como notificaciones o alarmas. Latencia menor a 5 segundos.

## Módulo de Notificación

- **Funcionalidad**:  
  Envía alertas a clientes, familiares y servicios de emergencia por SMS, llamadas, etc.

## Módulo de Central de Monitoreo (Dashboard de Operadores)

- **Funcionalidad**:  
  Interfaz para operadores. Muestra alarmas, botón de pánico, estado de ubicaciones en mapa y permite generar reportes. Alta disponibilidad y auditoría.

- **Tecnologías**:  
  Aplicación web, base de datos optimizada para consultas rápidas.

## Módulo de Almacenamiento de Datos

- **Funcionalidad**:  
  Guarda perfiles, ubicaciones, reglas, eventos y auditorías.

- **Tecnología**:  
  Python, PostgreSQL.


