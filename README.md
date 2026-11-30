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
2. Empresas y autónomos (clientes y proveedores).
3. Personas de contacto.
4. Categorías de producto, con sus cuentas contables.
5. Productos, con sus impuestos y proveedores.


**ACLARACIONES:**

1 -> Los nombres de los campos aparecen en ingles para que Odoo pueda detectarlos automaticamente

2 -> Algunos ficheros tienen un estilo de letra o color diferente debido al diseño que trae Odoo de forma predeterminada. También al guiarme por la IA y ejemplos de otros compañeros algunos estilos son diferentes entre si (esto lo explicaré en profundidad en el punto de declración de IA).

**Listas ya cargadas:**

![8](/CAPTURAS%20SXE-ODOO-TAREA11/Etiquetas%20de%20contacto.png)

![9](/CAPTURAS%20SXE-ODOO-TAREA11/Cliente%20y%20proveedores.png)

![10](/CAPTURAS%20SXE-ODOO-TAREA11/Presonas%20de%20contacto.png)

![11](/CAPTURAS%20SXE-ODOO-TAREA11/Categoría%20de%20producto.png)

![12](CAPTURAS%20SXE-ODOO-TAREA11/Productos.png)

**Producto con sus impuestos**

![13](/CAPTURAS%20SXE-ODOO-TAREA11/Captura%20desde%202026-11-24%2012-46-11.png)

**Errores**

1 -> Al hacer las importaciones sin modificar los nombres de los campos y dejarlos en Español no me detectaba correctamente las columnas, lo corregí simplemente cambiandolos de idioma como indican las instrucciones de la práctica.

### EJERCICIO 4. NUMERACIÓN Haz una captura de la lista de facturas de cliente donde se vean los números F2026-0101 a F2026-0106 seguidos.

### EJERCICIO 5. FACTURAS capturas de la lista de facturas emitidas con los números seguidos, de una factura en PDF, de la factura con recargo de equivalencia, de la intracomunitaria, de la lista de facturas recibidas con sus referencias y de una con retención.

### EJERCICIO 6. EXPORTACIÓN Y VERIFICACIÓN completa la tabla en el README, guarda las exportaciones en datos/exportacion y haz una exportación para la gestoría solo con los campos necesarios.

### EJERCICIO 7. MÓDULO ADICIONAL instálala, configúrala e introduce algún dato real del supuesto (por ejemplo, un proyecto de mantenimiento para un cliente, o los empleados de la tienda). Explica en el README por qué la elegiste frente a las otras
