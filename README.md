# 

# **RA6. AEE . Actividad individual 14 \- Boletín Diagramas de Casos de Uso 4**

## Módulo: Entornos de Desarrollo


**Alumno:** Guillermo Eugui Sánchez  
**Alumno:** Felipe Jimenez  
**Profesor:** Willman Acosta Lugo 

# **Fase 1: Investigación Técnica**

---
Una actividad es la acción no interrumpible de los objetos. Una actividad puede constar de uno o más pasos. Por ejemplo, los nodos de acción representan la acción, los nodos de control muestran el flujo de control y los nodos de objeto describen los objetos utilizados dentro de una actividad.{1}

| Elemento | Función |
| :---: | :---: |
| Nodos de bifurcación | Divide un flujo de entrada en varios flujos ya sean paralelos o concurrentes, se puede usar por ejemplo para enviar un email y generar una factura a la vez. |
| Nodos de unión | Es todo lo contrario a un nodo de bifurcación, tiene varios flujos de entrada y un único flujo de salida, combina todos los flujos de entrada mediante una operación lógica AND, se puede usar para volver al flujo principal después de una decisión.  |
| Nodos de decisión | Evalúa una condición y solo una de las rutas salientes se activa, se usa para elegir una sola ruta, por ejemplo pago aceptado o rechazado. |
| Nodo de sincronización | Espera a que todos los flujos entrantes terminen para poder empezar, se puede asegurar para asegurar que un archivo ha sido creado y enviado antes de dar el visto bueno final. |

![Diagrama de Bifurcación y Decisión UML]([https://upload.wikimedia.org/wikipedia/commons/thumb/e/e8/UML_Activity_Control_Nodes.svg/400px-UML_Activity_Control_Nodes.svg.png](https://github.com/Felipejb521-pp/-EDD_UML_Jimenez_Felipe_Eugui_Guillermo/blob/main/img/bifurcacion.png?raw=true)

---
**Rombo y Barra:**

* El Rombo(Decisión): Representa la exclusividad, solo se puede ir por un camino.  
    
* La barra(Sincronización/Unión): Representa la potencia, el sistema lanza hilos de ejecución los cuales están separados, no hay opciones, hay adiciones, esto es vital para que los usuarios no tengan que esperar a que termine la base de datos para recibir su email o factura.

---

**Fuentes:**

{1}Edraw. (2026, 29 abril). *Diagrama de actividades UML: Una guía completa*. EdrawMax. [https://edraw.wondershare.es/uml-activity-diagram.html](https://edraw.wondershare.es/uml-activity-diagram.html)

{2}*Client challenge*. (s. f.). [https://es.scribd.com/document/570180343/UML-2-5-Iniciacion-ejemplos-y-ejercicios-corregidos-4ta-edicion](https://es.scribd.com/document/570180343/UML-2-5-Iniciacion-ejemplos-y-ejercicios-corregidos-4ta-edicion)  
