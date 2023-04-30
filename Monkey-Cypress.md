### **Contexto de la prueba:**

* Dispositivo: PC ThinkPad P15v 
* Sistema Operativo: Windows 10 Pro 
* Navegador: Google Chrome Versión 112.0.5615.138  
* Área funcional cubierta: Sitio administrador 
* Estrategia: Pruebas de reconocimiento 
* Nodejs: Versión 14.18.0 

### **Descripción de las pruebas realizadas:**

Se realizaron pruebas de exploración de interfaz gráfica sobre el sitio administrador de Ghost, con el fin de reconocer las funcionalidades y vistas ofrecidas por la aplicación. Se busca navegar por la interfaz para encontrar posibles eventos aleatorios.

Para la ejecución se utilizó la herramienta Monkey-Cypress, la cual se adaptó para analizar Ghost en un ambiente local. Esta herramienta realizó una exploración recursiva de los estados de la aplicación guiada a través de la interacción con los diferentes elementos del sitio administrador.

### **Configuración en Monkey-Cypress:**

![image](https://user-images.githubusercontent.com/123951967/235329138-43afa63f-dda4-4dac-81a8-747dbe198c5a.png)

### **Resultados de las pruebas:** 

Se realizaron varias iteraciones para ver el comportamiento de las pruebas con diferentes semillas:

**Iteración 1:**
* Eventos aleatorios por iteración: 150 eventos
* Espera entre eventos: 300 milisegundos
* Semilla: 4000
* Iteración Fallida: Esta iteración falló porque cypress encontró objetos donde no se podía realizar scroll y no supo cómo continuar con su ejecución. El error encontrado se puede ver a continuación.

![image](https://user-images.githubusercontent.com/123951967/235329189-7c3e0b0e-ab4a-46e4-a554-8cd10671d602.png)

**Iteración 2:**
* Eventos aleatorios por iteración: 200 eventos
* Espera entre eventos: 300 milisegundos
* Semilla: 3813620
* Iteración Satisfactoria

![image](https://user-images.githubusercontent.com/123951967/235329212-3aeab3ab-e21e-42fb-b85f-022deb44144e.png)

**Iteración 3:**
* Eventos aleatorios por iteración: 200 eventos
* Espera entre eventos: 300 milisegundos
* Semilla: 4917104
* Iteración Satisfactoria

![image](https://user-images.githubusercontent.com/123951967/235329247-8722a13d-d523-403a-9b2d-876f412ee677.png)

**Iteración 4:**
* Eventos aleatorios por iteración: 200 eventos
* Espera entre eventos: 300 milisegundos
* Semilla: 4573
* Iteración Fallida: Esta iteración falló porque cypress encontró objetos ocultos donde intento hacer click y no pudo cómo continuar con su ejecución. El error encontrado se puede ver a continuación.

![image](https://user-images.githubusercontent.com/123951967/235329260-80886f33-d64a-440a-9be7-2c22191a1bda.png)

**Iteración 5:**
* Eventos aleatorios por iteración: 200 eventos
* Espera entre eventos: 300 milisegundos
* Semilla: 5000
* Iteración Satisfactoria

![image](https://user-images.githubusercontent.com/123951967/235329270-bacbb157-a946-4977-b98d-e0e3a4908b19.png)

### **Pros:**

* Son pruebas económicas y rápidas.
* Puede detectar errores que pasarían desapercibidos en otras pruebas.
* Puede generar varias entradas y escenarios de uso.
* No se requiere una planificación exhaustiva para probar.

### **Contras:**

* No da resultados muy dicientes en cuanto a su funcionamiento se refiere.
* Solo detecta errores superficiales y no profundiza en ellos.
* No puede reemplazarse por pruebas detalladas y bien definidas.
* Alta cantidad de eventos inválidos o inexistentes.
* Bajo nivel de cobertura de la aplicación analizada.


### **Defectos encontrados:**

Se encontraron los siguientes defectos:
* Al ejecutar el monkey, falla cuando un elemento no tiene la propiedad de scroll, generando un timeout que impide continuar con la ejecución de la prueba.

[Enlace de la incidencia](https://github.com/code-automators/ghost-issues/issues/14) 

* Al ejecutar el monkey, falla cuando se click y el elemento no es visible, generando un timeout que impide continuar con la ejecución de la prueba.

[Enlace de la incidencia](https://github.com/code-automators/ghost-issues/issues/15) 

### **Evidencias:**
[Enlace de las evidencias](https://uniandes-my.sharepoint.com/:f:/g/personal/lj_torresm1_uniandes_edu_co/EsSZ9q-PmP1NnzrS_cpgP3UBWJeFAVWZ30XjGcEmfISAiA?e=sKlovq)

