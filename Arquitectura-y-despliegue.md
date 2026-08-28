* **Arquitectura adoptada:** El proyecto utiliza un monolito en capas basado en la estructura ABP Application (Layered).  
* **Estructura física:** Existirá un único backend desplegable, un solo repositorio de código y un pipeline unificado. No se utilizarán microservicios ni módulos desplegables de manera independiente.  
* **Separación lógica:**
  * **Angular:** Implementa la interfaz gráfica del usuario.  
  * **HttpApi/Host:** Expone la API para la comunicación.  
  * **Application:** Coordina los casos de uso del sistema.  
  * **Domain:** Contiene el modelo conceptual y las reglas de negocio.  
  * **EntityFrameworkCore:** Resuelve la persistencia en la base de datos.  
* **Ventaja principal:** Ofrece una menor complejidad para desarrollar, probar y desplegar durante el cuatrimestre.  
* **Riesgo principal:** Puede generar acoplamiento interno si el equipo no respeta las responsabilidades exclusivas de cada capa.