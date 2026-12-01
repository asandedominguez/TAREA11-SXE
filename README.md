# TAREA11-SXE - Configuración y carga de datos

## <u>Adrián Sande Domínguez</u>

### PASOS PREVIOS

Antes de empezar a explicar y documentar cada ejercicio se detallarán algunas operaciones previas a la realización de los ejercicios en este apartado:

1 -> Se accedió al modo dearrollador con la URL: http://localhost:8069/odoo?debug=1. Durante toda la práctica se utilizará este nivel de privilegios para que todas las operaciones se puedan hacer de manera fluida y óptima.

2 -> En la siguiente imagen se ven los módulos que se han instalado para cumplir todos los requisitos de esta práctica.

![2](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-18%2014-18-16.png)

### EJERCICIO 1. DEPENDENCIAS anota en el README la lista de módulos que quedan instalados al instalar solo Facturación

Para esto se accedió al módulo de "Aplicaciones", se entró en "Facturación", y en la pestaña "Dependencias" se ven todas las dependencias que se instalaron simplemente al activar el módulo. Todo esto se puede apreciar en la siguiente:

![1](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-18%2014-05-12.png)

La lista de dependencias es la siguiente:

1. base_setup
2. onboarding
3. product
4. analytic
5. portal
6. digest

### EJERCICIO 2. CONFIGURACIÓN capturas de los datos de la empresa, de los ajustes de facturación, del diario de banco con el IBAN y de tu usuario con las funciones contables activadas.

Para ello se entró en la siguiente ubicación: "Ajustes" -> "Usuarios y compañías" -> "Compañias".

En este lugar estará una empresa de ejemplo (que aunque se creó la base de datos sin los datos de demostración estará ahí). Se accedió a ella y se rellenó con la información que ve en la imagen:

![3](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-19%2010-34-17.png)

Una vez realizado este paso se que configura la facturación, para ello se accedió a la siguiente ubicación: "Facturación" -> "Configuración" -> "Ajustes".

Se hicieron 2 comprobaciones:

1. En el apartado "Localización fiscal" esta puesto el plan contable de PYMEs de España.

2. En "Impuestos" -> "Impuestos por defecto" esta puesto un IVA del 21% de bienes en ventas y compras.

![4](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-19%2010-38-29.png)

Ahora se configuró un diario, que es donde se agrupan y ordenan las operaciones contables. Es la cuenta que aparece en las facturas para que los clientes realicen los pagos. Para ello se accedió a la siguiente ubicación: "Facturación" -> "Configuración" -> "Diarios" -> "Nuevo".

Se rellenó con la información se ve en la imagen.

![5](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-19%2010-45-08.png)

Una vez creado se comprobó si el diseño de las facturas concuerda con la información que se a ido añadiendo. Para ello se accedió a la siguiente ubicación: "Facturación" -> "Configuración" -> "Ajustes" - > "Facturas de cliente" -> "Diseño de documento".

Al clicar ahí se ve un desplegable con el diseño, y como se muestra en la imagen, según lo que se a visto en los anteriores puntos, es correcta toda la información.

![6](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2012-41-54.png)

Por último se activaron ciertas funciones ocultas del módulo para tener todas las operaciones contables disponibles, para ello se accedió a la siguiente ubicación: "Ajustes" -> "Usuarios y compañias" -> "Usuarios". Aquí esta el usuario administrador, se accedió a el.

Se accedió al subapartado "Permisos" y se marcó la opción "Mostrar características de contabilidad completas", de esta forma se conseguirán las opciones mencionadas.

![7](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-19%2010-53-25.png)

### EJERCICIO 3. IMPORTACIÓN guarda en datos/importacion los ficheros tal como los importaste. En el README, el orden de carga, los errores que encontraste en los datos y cómo los resolviste, y capturas de las listas de contactos y productos ya cargadas, de una categoría con sus cuentas y de un producto con sus impuestos y su proveedor.

Se realizó el orden según se indica en las instrucciones, y con todos los campos que mencionan sus respectivas tablas.

Órden:

1. Etiquetas de contacto.

![2](/CAPTURAS%20SXE-ODOO-TAREA11/E.png)

2. Empresas y autónomos (clientes y proveedores).

![3](/CAPTURAS%20SXE-ODOO-TAREA11/h.png)

3. Personas de contacto.

**Utiliza el mismo modelo que el punto anterior**

4. Categorías de producto, con sus cuentas contables.

![3](CAPTURAS%20SXE-ODOO-TAREA11/c.png)

5. Productos, con sus impuestos y proveedores.

![3](CAPTURAS%20SXE-ODOO-TAREA11/J.png)

**ACLARACIONES:**

1 -> Los nombres de los campos aparecen en ingles para que Odoo pueda detectarlos automaticamente.

2 -> Algunos ficheros tienen un estilo de letra o color diferente debido al diseño que trae Odoo de forma predeterminada. También al guiarme por la IA y ejemplos de otros compañeros algunos estilos son diferentes entre si (esto lo explicaré en profundidad en el punto de declración de IA).

3 -> En la demostración del orden de carga aparecen errores, estos indican que no pueden haber productos duplicados. Aparece porque hice la importación previa a la captura, por tanto volví a introducirlo para demostrar que se hizo correctamente, y el error inidca que así fue.

**Listas ya cargadas:**

**Etiquetas de contacto.**

![8](/CAPTURAS%20SXE-ODOO-TAREA11/Etiquetas%20de%20contacto.png)

**Empresas y autónomos (clientes y proveedores).**

![9](/CAPTURAS%20SXE-ODOO-TAREA11/Cliente%20y%20proveedores.png)

**Personas de contacto.**

![10](/CAPTURAS%20SXE-ODOO-TAREA11/Presonas%20de%20contacto.png)

**Categorías de producto, con sus cuentas contables.**

![11](/CAPTURAS%20SXE-ODOO-TAREA11/Categoría%20de%20producto.png)

**Productos, con sus impuestos y proveedores.**

![12](CAPTURAS%20SXE-ODOO-TAREA11/Cap.png)

**Categoría con sus cuentas**

![13](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-24%2012-46-11.png)

**Producto con sus impuestos**

![16](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-26%2009-59-51.png)

**Producto con su proveedor**

![14](/CAPTURAS%20SXE-ODOO-TAREA11/Prov.png)

**Errores**

1 -> Al hacer las importaciones sin modificar los nombres de los campos y dejarlos en Español no me detectaba correctamente las columnas, lo corregí simplemente cambiandolos de idioma y nombrandolos como indican las instrucciones de la práctica.

2 -> Se necesitó obtener la lista de ids de los impuestos, por tanto se importó su respectiva tabla para obtenerlos y que se puedan establecer en los productos

![0](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-24%2013-00-16.png)

![0](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-24%2013-00-36.png)

![0](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-24%2013-02-57.png)

**NOTA:** ESTA TABLA ESTÁ ÚNICAMENTE TAL COMO LA EXPORTÉ DE ODOO, YA QUE EL FICHERO DE IMPORTACIÓN SE ME OLVIDÓ AÑADIRLO. 

### EJERCICIO 4. NUMERACIÓN Haz una captura de la lista de facturas de cliente donde se vean los números F2026-0101 a F2026-0106 seguidos.

**Lista de facturas del cliente:**

![15](/CAPTURAS%20SXE-ODOO-TAREA11/n.png)

### EJERCICIO 5. FACTURAS capturas de la lista de facturas emitidas con los números seguidos, de una factura en PDF, de la factura con recargo de equivalencia, de la intracomunitaria, de la lista de facturas recibidas con sus referencias y de una con retención.

**Lista de facturas emitidas (ya se ven sus referencias)**

![17](/CAPTURAS%20SXE-ODOO-TAREA11/AB.png)

**Factura en PDF**

![18](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-26%2013-54-12.png)

**Factura con recargo de equivalencia**

![19](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-26%2013-55-23.png)

**Factura intracomunitaria**

![20](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-26%2013-57-01.png)

**Factura con retención**

![21](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-26%2013-58-13.png)

### EJERCICIO 6. EXPORTACIÓN Y VERIFICACIÓN completa la tabla en el README, guarda las exportaciones en datos/exportacion y haz una exportación para la gestoría solo con los campos necesarios.

|   Modelo  | Filas en la hoja     | Registros en Odoo | Diferencia y causa
| --- | --- | --- | --- |
| Clientes | 8 | 8
| Proveedores | 5 | 5
| Personas de contacto | 12 | 12
| Productos | 14 | 17 | Hay 3 mas debido a que al crear la base de datos, a pesar de que no se utilicen los datos de demo siempre creará 3 de ellos de ejemplo que vendrán en la exportación al elegir la localización fiscal española
| Facturas emitidas | 13 | 6 | hay 7 menos ya que solo se exporta una fila por cabecera de la factura, mientras que en la hoja se pone una linea por cada producto
| Facturas recibidas | 8 | 5 | 3 menos por la misma razón que el punto anterior

### EJERCICIO 7. MÓDULO ADICIONAL instálala, configúrala e introduce algún dato real del supuesto (por ejemplo, un proyecto de mantenimiento para un cliente, o los empleados de la tienda). Explica en el README por qué la elegiste frente a las otras

Elegí el módulo "proyectos" para este ejercicio. La instalación fue como el de cualquier otro. Fue seleccionado frente a otras propuestas por las siguientes razones:

1 -> Ofrece la información de los proyectos de una forma gráfica y esquemática muy sencilla de entender y manejar a pesar de que no se cuente con experiencia en este servicio.

2 -> Se complementa perfectamente a los módulos que se han utilizado en esta práctica, haciendo que las tareas que implican varios de ellos sean mucho más fáciles de manejar.

3 -> Cuenta con un registro de tiempos muy útil para cumplir totalmente los plazos puestos por una empresa.

**En resumen:** Es muy fácil de manejar, intuitivo, y cuenta con opciones ideales para el nivel de trabajo que se está manejando en esta práctica, por tanto considero que frente a otras opciones es ideal.

El proceso de instalación comenzará (como ya mencioné) igual que cualquier módulo.

![30](CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2009-49-26.png)

Una vez completada se accederá a este, se irá a "configuración" y se activará la opción se ve en la imagen. Como indica en su descripción activará las opciones de seguimiento de progreso de los proyectos que se introduzcan.

![31](CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2009-53-14.png)

Una vez hecho esto se volverá la pantalla principal y se creará un proyecto (dándole a nuevo) con la información que se ve en pantalla.

![32](CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2010-05-36.png)

Al acceder a él se podrán crear diferentes tareas y marcar si han sido iniciadas, están en ejecución, o completadas

![Captura desde 2026-11-30 10-06-47.png](CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2010-06-47.png)

![Captura desde 2026-11-30 10-07-14.png](CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2010-07-14.png)

![Captura desde 2026-11-30 10-08-17.png](CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2010-08-17.png)

### 8. Copia final: nombre del fichero entregado y fecha en que se hizo.

NOMBRE DEL FICHERO CON LA BASE DE DATOS: base de datos SXE - Adrián Sande Domínguez - 01.12.2026 (se puede ver en el aula virtual)

NOMBRE DEL REPOSITORIO: TAREA11-SXE

### Incidencias: tabla con fecha, síntoma, causa y solución de cada problema encontrado

|            |                                                                                       |                                                                                             |                                                                                          |
|------------|---------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| Fecha	     | Síntoma                                                                               | 	Causa                                                                                      | 	Solución                                                                                |
| 28/11/2026 | 	Odoo no reconoció automáticamente las columnas al subir los ficheros de importación. | 	Las cabeceras estaban escritas en español.                                                 | 	Se renombraron todas al nombre técnico en inglés                                        |
| 28/11/2026 | 	Error al intentar asignar los impuestos en el fichero de importación de productos.   | 	Odoo no reconoció los impuestos por su nombre                                              | 	Se  exportó la tabla de impuestos para consultar sus id y así si se pudieran reconocer. |
|  1/12/2026 |	Diferencia entre el número de filas de la hoja original y la exportada. | 	Al elegir la localización fiscal española Odoo creó automáticamente 3 artículos de ejemplo | 	Se comprobó que los datos eran correctos y se documentó el motivo                       |

**DECLARACIÓN DE USO DE IA**

Durante toda esta práctica me he ido apoyando constantemente en ella, ya que sinceramente me ha costado mucho completarla y poder hacer todos los pasos correctamente. He utilizado el asistente "Gemini".

1 -> Correcciones ortográficas y de expresión.

2 -> Resolución de errores en los ficheros de importación. Me salían errores en ciertas columnas, que a pesar de escribir como me pedía Odoo seguían saliendo o se convertían en otro, por tanto le consulté a la IA en varios casos lo siguiente (PROMPT): "Tengo este error ... al intentar importar un fichero Calc en Odoo, lo he modificado y me sigue saliendo/me sale este otro, ¿qué significa y de qué formas puedo solucionarlo sin cambiar la lógica de la tabla?". Fuí adptando la salida en la medida de si lo que decía servía y se podría aplicar al fichero o no.

3 -> Explicación de las discordancias entre la hoja dada y la exportada en Odoo. Le consulté a la IA por qué ocurrían estas diferencias (PROMPT): "En mi hoja de cálculo modelo tengo estos campos ..., tras hacer las modificaciones he exportado de nuevo el resultado y no son iguales, ¿a qué causas se puede deber?" -> No cambié nada de la salida, fue simplemente una obtención de información.

**IMPORTANTE**

También me he apoyado en las prácticas de otros compañeros, simplemente utilizando en ciertas partes sus resoluciones como guía. No he copiado explícitamente ningún punto (ya que, de hecho, eso era inútil porque no funcionaban igual sus resoluciones). Quiero recalcarlo por si se encuentra en los ficheros algún elemento parecido no es por una copia, simplemente es por el apoyo mencionado que recibí.