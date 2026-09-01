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
<img width="1254" height="748" alt="Diagrama_De_Componentes" src="https://github.com/user-attachments/assets/a2e10248-680d-452d-a901-dcd36ca64cab" />

**Link de archivo editable Digrama de Componentes:** 

https://drive.google.com/file/d/1eDOoYcd2nFxKy6kVYZPwulDymznZBoQI/view?usp=drive_link

<img width="1524" height="646" alt="Diagrama de Despliegue" src="https://github.com/user-attachments/assets/548ad7db-9eec-48f6-a649-f24ef31343a9" />

**Link de archivo editable Diagrama de Despliegue:** 

https://drive.google.com/file/d/1Dddcb0OyM2FnxMnJ-jvARvGy6-iFVMTr/view?usp=drive_link