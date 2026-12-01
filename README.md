# TAREA11-SXE - Configuración y carga de datos

## <u>Adrián Sande Domínguez</u>

### PASOS PREVIOS

Antes de empezar a explicar y documentar cada ejercicio se detallarán algunas operaciones previas a la realización de los ejercicios en este apartado (no se añadiran solo los previos al 1, si no todos los que sean necesarios para la realización de los diferentes apartados):

1 -> Se entró en el modo dearrollador con la url: http://localhost:8069/odoo?debug=1

2 -> En la siguiente imagen se ven los módulos que se han instalado para cumplir todos los pasos de esta práctica

![2](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-18%2014-18-16.png)

### EJERCICIO 1. DEPENDENCIAS anota en el README la lista de módulos que quedan instalados al instalar solo Facturación

Para esto se accedió al módulo de "Aplicaciones", se entró en "Facturación", y en la pestaña "Dependencias" se instalaron todas las necesarias como se ve en la siguiente imagen:

![1](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-18%2014-05-12.png)

La lista de estas dependencias son:

1. base_setup
2. onboarding
3. product
4. analytic
5. portal
6. digest

### EJERCICIO 2. CONFIGURACIÓN capturas de los datos de la empresa, de los ajustes de facturación, del diario de banco con el IBAN y de tu usuario con las funciones contables activadas.

Para ello se entró en la siguiente ubicación: "Ajustes" -> "Usuarios y compañías" -> "Compañias".

En este lugar estará una empresa de ejemplo (que aunque se cree la base de datos sin los datos de demostración estará ahí). Se accede a ella y se rellena con la información que ve en la imagen

![3](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-19%2010-34-17.png)

Una vez realizado este paso habrá que configurar la facturación, para ello se accederá a la siguiente ubicación: "Facturación" -> "Configuración" -> "Ajustes".

Abrá que hacer 2 comprobaciones (o modificar algún valor si es necesario):

1. En el apartado "Localización fiscal" tendrá que estar puesto el plan contable de PYMEs de España.

2. En "Impuestos" -> "Impuestos por defecto" tendrá que eatar puesto un IVA del 21% de bienes en ventas y compras.

![4](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-19%2010-38-29.png)

Ahora se tendrá que configurar un diario, que es donde se aruparán y ordenarán las operaciones contables. Será la cuenta que aparecerá en las facturas para que los clientes realicen los pagos. Para ello se accederá a la siguiente ubicación: "Facturación" -> "Configuración" -> "Diarios" -> "Nuevo".

Se rellenara con la información se ve en la imagen.

![5](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-19%2010-45-08.png)

Una vez creado se comprobará si el diseño de las facturas concuerda con la información que se a ido añadiendo. Para ello se accederá a la siguiente ubicación: "Facturación" -> "Configuración" -> "Ajustes" - > "Facturas de cliente" -> "Diseño de documento".

Al clicar ahí se verá un desplegable con el diseño, y como se ve en la imagen según lo que se a visto en los anteriores puntos, es correcto.

![6](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2012-41-54.png)

Ahora se tendrán que activar ciertas funciones ocultas para tener todas las operaciones contables disponibles, para ello habrá que acceder a la siguiente ubicación: "Ajustes" -> "Usuarios y compañias" -> "Usuarios". Aquí estará el usuario administrador, se accederá a el.

Se accede al subapartado "Permisos" y se marcará la opción "Mostrar características de contabilidad completas", de esta forma se conseguirán las opciones mencionadas (como se ve en la imagen).

![7](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-19%2010-53-25.png)

### EJERCICIO 3. IMPORTACIÓN guarda en datos/importacion los ficheros tal como los importaste. En el README, el orden de carga, los errores que encontraste en los datos y cómo los resolviste, y capturas de las listas de contactos y productos ya cargadas, de una categoría con sus cuentas y de un producto con sus impuestos y su proveedor.

Realice el orden según se indica en laa instrucciones, y con todos lo campos que mencionan sus respectivas tablas.

Orden:

1. Etiquetas de contacto.

![2](/CAPTURAS%20SXE-ODOO-TAREA11/E.png)

2. Empresas y autónomos (clientes y proveedores).

![3](/CAPTURAS%20SXE-ODOO-TAREA11/h.png)

3. Personas de contacto.

Utiliza el mismo modelo que el punto anterior

4. Categorías de producto, con sus cuentas contables.

![3](CAPTURAS%20SXE-ODOO-TAREA11/c.png)

5. Productos, con sus impuestos y proveedores.

![3](CAPTURAS%20SXE-ODOO-TAREA11/J.png)

**ACLARACIONES:**

1 -> Los nombres de los campos aparecen en ingles para que Odoo pueda detectarlos automaticamente

2 -> Algunos ficheros tienen un estilo de letra o color diferente debido al diseño que trae Odoo de forma predeterminada. También al guiarme por la IA y ejemplos de otros compañeros algunos estilos son diferentes entre si (esto lo explicaré en profundidad en el punto de declración de IA).

3 -> En la demostración del orden de carga aparecen errores, estos indican que no pueden haber productos duplicados. Aparece porque hice la importación previa a la captura, por tanto volví a introducirlo para demostrar que se hizo correctamente, y el error inidca que así fue.

**Listas ya cargadas:**

![8](/CAPTURAS%20SXE-ODOO-TAREA11/Etiquetas%20de%20contacto.png)

![9](/CAPTURAS%20SXE-ODOO-TAREA11/Cliente%20y%20proveedores.png)

![10](/CAPTURAS%20SXE-ODOO-TAREA11/Presonas%20de%20contacto.png)

![11](/CAPTURAS%20SXE-ODOO-TAREA11/Categoría%20de%20producto.png)

![12](CAPTURAS%20SXE-ODOO-TAREA11/Cap.png)

**Categoría con sus cuentas**

![13](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-24%2012-46-11.png)

**Producto con sus impuestos**

![16](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-26%2009-59-51.png)

**Producto con su proveedor**

![14](/CAPTURAS%20SXE-ODOO-TAREA11/Prov.png)

**Errores**

1 -> Al hacer las importaciones sin modificar los nombres de los campos y dejarlos en Español no me detectaba correctamente las columnas, lo corregí simplemente cambiandolos de idioma como indican las instrucciones de la práctica.

2 -> Se necesitaba obtener la lista de ids de los impuestos, por tanto importé su respectiva tabla para obtenerlos y que se puedan establecer en los productos

![0](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-24%2013-00-16.png)

![0](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-24%2013-00-36.png)

![0](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-24%2013-02-57.png)


### EJERCICIO 4. NUMERACIÓN Haz una captura de la lista de facturas de cliente donde se vean los números F2026-0101 a F2026-0106 seguidos.

Lista de facturas emitidas:

![15](/CAPTURAS%20SXE-ODOO-TAREA11/n.png)

### EJERCICIO 5. FACTURAS capturas de la lista de facturas emitidas con los números seguidos, de una factura en PDF, de la factura con recargo de equivalencia, de la intracomunitaria, de la lista de facturas recibidas con sus referencias y de una con retención.

![17](/CAPTURAS%20SXE-ODOO-TAREA11/AB.png)

![18](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-26%2013-54-12.png)

![19](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-26%2013-55-23.png)

![20](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-26%2013-57-01.png)

![21](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-26%2013-58-13.png)

### EJERCICIO 6. EXPORTACIÓN Y VERIFICACIÓN completa la tabla en el README, guarda las exportaciones en datos/exportacion y haz una exportación para la gestoría solo con los campos necesarios.

|   Modelo  | Filas en la hoja     | Registros en Odoo | Diferencia y causa
| --- | --- | --- | --- |
| Clientes | 8 | 8
| Proveedores | 5 | 5
| Personas de contacto | 12 | 12
| Productos | 14 | 17 | Hay 3 mas debido a que al crear la base de datos, a pesar de que no se utilicen los datos de demo siempre creará 3 de ellos de ejemplo que vendrán en la exportación
| Facturas emitidas | 13 | 6 | hay 7 menos ya que solo se exporta una fila por cabecera de la factura, mientras que en la hoja se pone una linea por cada por cada producto
| Facturas recibidas | 8 | 5 | 3 meos por la misma razón que el punto anterior

### EJERCICIO 7. MÓDULO ADICIONAL instálala, configúrala e introduce algún dato real del supuesto (por ejemplo, un proyecto de mantenimiento para un cliente, o los empleados de la tienda). Explica en el README por qué la elegiste frente a las otras

![30](CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2009-49-26.png)

![31](CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2009-53-14.png)

![32](CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2010-05-36.png))

![Captura desde 2026-11-30 10-06-47.png](CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2010-06-47.png)

![Captura desde 2026-11-30 10-07-14.png](CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2010-07-14.png)

![Captura desde 2026-11-30 10-08-17.png](CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-30%2010-08-17.png)
