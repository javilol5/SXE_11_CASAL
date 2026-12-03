# Tarea 11. Configuración y carga de datos en Odoo — ParguelaPlus S.L.

**Módulo:** Sistemas de Xestión Empresarial (SXE)  
**Ciclo:** CFGS DAM 2 — Curso 2026-2027  
**Empresa implantada:** ParguelaPlus S.L. (Vigo)  
**Entorno:** Odoo 19 Community Edition (`http://localhost:8069`)

---

## Estructura del repositorio

```text
SXE_11_CASAL/
├── README.md
├── img/                        # Capturas de pantalla de la implantación (1.png - 23.jpg, 101.png-107.png)
└── datos/
    ├── importacion/            # Ficheros preparados e importados con ID externos
    └── exportacion/            # Exportaciones completas y exportación minimizada (RGPD)
```

---

## 1. Ejercicio 1 — Dependencias

Al activar el modo desarrollador e instalar únicamente la aplicación **Facturación** (`account`) sobre la base de datos `real`, Odoo arrastra e instala automáticamente los siguientes módulos base y dependencias técnicas:

* **Facturación (`account`)**: Módulo principal de gestión de facturas, diarios e impuestos.
* **Plan General Contable de España (`l10n_es`)**: Localización fiscal española (plan contable de PYMEs, impuestos y posiciones fiscales).
* **Contactos / Base (`base`, `contacts` base model)**: Gestión de empresas y particulares (`res.partner`).
* **Analítica (`analytic`)**: Cuentas y distribución analítica.
* **Correo / Discusión (`mail`)**: Chatter, seguimiento de mensajes y actividades.
* **Portal (`portal`)**: Acceso de clientes/proveedores a sus documentos.
* **Digest (`digest`)**: Resúmenes periódicos de KPIs.
* **Productos y Unidades de medida (`product`, `uom`)**: Catálogo básico para líneas de factura y unidades de medida.
* **Pagos (`payment`)**: Infraestructura base de pagos y pasarelas.
* **Utilidades web y UI (`web`, `web_tour`, `web_editor`, `bus`, `http_routing`, `utm`, `barcodes`)**: Interfaz web, edición enriquecida y enrutamiento.

Posteriormente, para cubrir toda la operativa de **ParguelaPlus S.L.**, se instalaron las cuatro aplicaciones restantes: **Contactos**, **Ventas**, **Compras** e **Inventario**.

## 2. Ejercicio 2 — Configuración de la empresa

Se ha configurado la instancia de Odoo siguiendo los datos de la hoja `Empresa` del libro `datos_parguelaplus.xlsx`:

1. **Datos de la compañía:**
   * **Nombre:** `ParguelaPlus S.L.`
   * **NIF:** `ESB36102341` (con el prefijo `ES` añadido delante).
   * **Dirección:** Rúa Venezuela 45, bajo, 30203 Vigo, Pontevedra (ES), España.
   * **Teléfono:** `+34 986 55 51 00`
   * **Idioma y moneda:** Spanish / Español — `EUR (€)`.

   ![Datos de la empresa](img/104.png)

2. **Ajustes de facturación:**
   * **Localización fiscal:** España — Plan General Contable de PYMEs (`España - IVA`).
   * **Impuestos predeterminados:** IVA 21% bienes en ventas (`21% B`) y IVA 21% bienes en compras (`21% B`).

   ![Ajustes de facturación de la compañía](img/105.png)

3. **Diario de Banco:**
   * Configurado el diario **Banco** (`BNK1`, cuenta contable `572001 Banco`) con la cuenta bancaria **IBAN** `ES43 2080 5000 6830 1234 5678` del banco **BBVA**.

   ![Diario de Banco configurado](img/106.png)

4. **Funciones contables completas:**
   * Con el modo desarrollador activo, en *Ajustes → Usuarios y compañías → Usuarios → Administrator*, se activaron las opciones técnicas **Mostrar características de contabilidad completas** y **Mostrar funciones de contabilidad: solo lectura**, habilitando el acceso al Plan de Cuentas y a las cuentas contables de productos y categorías.

   ![Permisos contables del usuario Administrator](img/107.png)

## 3. Ejercicio 3 — Importación de contactos y productos

### Orden de carga seguido

Para respetar la integridad referencial en Odoo (no se puede vincular un registro hijo a un padre que aún no existe), se siguió estrictamente este orden:

1. **Etiquetas de contacto (`res.partner.category`):** Importadas desde `SXE11_Lista de Ids.ods` (*Cliente, Mayorista, Proveedor...*) con columnas `id` y `name`.

   ![Importación de etiquetas de contacto](img/1.png)

2. **Empresas y autónomos (`res.partner`):** Importación conjunta de clientes y proveedores con ID externo (`parguela_c001...`, `parguela_p001...`), campo `is_company` (`True` para sociedades, `False` para autónomos como *Marta Gómez Fernández*), prefijo `ES` en NIFs españoles y etiquetas asignadas.
3. **Personas de contacto (`res.partner`):** Importadas con ID externo (`parguela_k001...`) y enlazadas a su empresa mediante `parent_id/id`.

   ![Listado de contactos importados](img/2.png)

4. **Verificación del Plan Contable (`account.account`):** Consulta de los códigos completos de 6 dígitos en la localización española: `700000` (*Ventas de mercaderías*), `705000` (*Prestaciones de servicios*) y `600000` (*Compras de mercaderías*).

   ![Vista general del Plan Contable](img/3.png)
   ![Filtro de cuentas 700 y 705](img/4.png)

5. **Categorías de producto (`product.category`):** Importación de las categorías (*hardware, perifericos, redes, formacion, software, servicios*) asignando las cuentas de ingresos y gastos mediante `property_account_income_categ_id` y `property_account_expense_categ_id`.

   ![Listado de categorías de producto](img/5.png)
   ![Importación de categorías con cuentas contables](img/6.png)

6. **Exportación de IDs de impuestos (`account.tax`):** Exportación compatible con importación para obtener los IDs externos exactos de los impuestos (`account.1_account_tax_template_s_iva21b`, etc.).

   ![Selección de campos para exportar impuestos](img/7.png)
   ![Fichero Excel exportado de impuestos](img/8.png)
   ![Añadiendo ID externo a la exportación](img/9.jpg)
   ![Añadiendo ID de base de datos a la exportación](img/10.jpg)

7. **Productos (`product.template`):** Importación de los 14 productos del catálogo con sus referencias (`HW-001` a `KIT-001`), tipos (`Bienes`, `Servicio`, `Combinación`), rastreo de inventario (`is_storable`), precios, costes, impuestos y proveedores habituales.

   ![Mapeo de columnas en la importación de productos](img/11.png)
   ![Catálogo de 14 productos importados](img/12.png)

8. **Ajustes manuales posteriores (Paso 8):**
   * **Unidad de medida:** Configuración de `[SV-001] Hora de soporte técnico` para venderse por **Horas**.

     ![Ficha de SV-001 antes del ajuste](img/13.png)
     ![Ficha de SV-001 configurada por Horas](img/14.png)

   * **Composición de pack:** Configuración en `[KIT-001] Pack puesto de trabajo` de sus componentes según la hoja `Composición de packs`: `HW-001` (Portátil Pro 14"), `HW-003` (Monitor 27" QHD), `HW-004` (Teclado y ratón inalámbricos) y `SV-002` (Instalación y configuración de equipo).

     ![Edición de opciones del pack KIT-001](img/15.png)
     ![Componentes asignados al pack KIT-001](img/16.png)

   * **Posiciones fiscales:** Asignación de **Recargo de Equivalencia** (con *Detectar automáticamente* marcado) a *Ferretería O Castro* y **Régimen Intracomunitario** a *Tecnologias do Minho Lda.*.

     ![Posición fiscal Recargo de Equivalencia en Ferretería O Castro](img/17.jpg)
     ![Posición fiscal Régimen Intracomunitario en Tecnologias do Minho](img/18.jpg)

### Errores encontrados en los datos y resolución

| Archivo / Modelo | Error detectado | Resolución aplicada | 
| ----- | ----- | ----- | 
| **Clientes y Proveedores** | Los NIF españoles venían sin prefijo de país (`B36911220`, `A15612047`, etc.), lo que provoca fallo de validación en Odoo. | Se antepuso `ES` a todos los NIF españoles (`ESB36911220`...) y se verificó que el país fuera `España`. | 
| **Clientes y Proveedores** | Mezcla de personas jurídicas (S.L., S.A., S.Coop.) y personas físicas/autónomos (*Marta Gómez Fernández*). | Se creó la columna `is_company` con valor `True` para sociedades/entidades y `False` para autónomos. | 
| **Categorías de producto** | Las cuentas contables en el enunciado figuran a 3 dígitos (`700`, `705`, `600`), pero la localización española exige 6 dígitos. | Se consultó el Plan Contable en Odoo y se usaron los códigos completos: `700000`, `705000` y `600000`. | 
| **Impuestos en Productos** | Los nombres descriptivos de impuestos daban error de coincidencia al importar. | Se exportaron previamente los impuestos incluyendo las columnas `ID externo` e `ID` y se mapeó mediante `taxes_id/id` y `supplier_taxes_id/id`. | 
| **Ferretería O Castro** | Asignar la posición fiscal en la ficha del cliente no aplicaba automáticamente el 5,2% de recargo de equivalencia en facturas. | Se abrió *Facturación → Configuración → Posiciones fiscales → Recargo de Equivalencia* y se marcó **Detectar automáticamente**. | 

## 4. Ejercicio 4 — Numeración de facturas

Antes de confirmar ninguna factura, se realizó un duplicado de seguridad de la base de datos llamado `real_antes_facturas` desde `http://localhost:8069/web/database/manager`.

En la primera factura de octubre (`F2026-0101` para *Distribuciones Atlántico S.L.*), en estado borrador, se introdujo manualmente el número `F2026-0101` antes de confirmarla. A partir de ese momento, Odoo dedujo el patrón y asignó de forma correlativa y sin huecos los números `F2026-0102` hasta `F2026-0106` al confirmar las siguientes facturas en orden cronológico.

![Numeración correlativa inicial de facturas](img/19.png)
![Listado definitivo de facturas emitidas F2026-0101 a F2026-0106](img/103.png)

## 5. Ejercicio 5 — Facturas de octubre

Se introdujeron manualmente las **6 facturas emitidas** de octubre y las **5 facturas recibidas** de proveedores, comprobando que todos los importes base y totales coinciden con la tabla de control del enunciado (quedan en estado *Registrado*, pendientes de cobro/pago para la UD3).

### Facturas emitidas

| Número | Fecha | Cliente | Base imponible | Total factura | Observaciones fiscales | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **F2026-0101** | 02/10/2026 | Distribuciones Atlántico S.L. | 3.011,70 € | 3.644,16 € | IVA 21% estándar | 
| **F2026-0102** | 06/10/2026 | Academia Castelao S.Coop. | 1.520,80 € | 1.840,17 € | IVA 21% estándar (10% dto. en `SW-002`) | 
| **F2026-0103** | 09/10/2026 | Ferretería O Castro | 249,00 € | 314,24 € | IVA 21% + **5,2% Recargo Equivalencia** | 
| **F2026-0104** | 15/10/2026 | Tecnologias do Minho Lda. | 2.650,50 € | 2.650,50 € | **0% IVA (`0% UE B`, Operación Intracomunitaria)** | 
| **F2026-0105** | 21/10/2026 | Hotel Ría de Arousa S.A. | 480,00 € | 580,80 € | IVA 21% estándar | 
| **F2026-0106** | 28/10/2026 | Clínica Dental Miramar S.L. | 1.228,00 € | 1.477,38 € | IVA 21% estándar | 

![Detalle de factura F2026-0102 con descuento](img/101.png)
![Detalle de factura intracomunitaria F2026-0104](img/102.png)

### Facturas recibidas

| Referencia proveedor | Fecha | Proveedor | Base imponible | Total a pagar | Observaciones fiscales | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **ID-77812** | 01/10/2026 | Infodistribución Galicia S.A. | 5.635,00 € | 6.818,35 € | IVA 21% compras | 
| **AL-2026-10** | 01/10/2026 | Inmobiliaria Bouzas S.L. | 1.100,00 € | 1.122,00 € | IVA 21% + **Retención IRPF 19%** | 
| **LA/2026/0458** | 03/10/2026 | Licencias Atlántico S.L. | 1.468,00 € | 1.776,28 € | IVA 21% compras | 
| **TV-26-10-0093** | 05/10/2026 | Telecomunicaciones Vigo S.L. | 89,00 € | 107,69 € | IVA 21% compras | 
| **MG-2026-041** | 31/10/2026 | Marta Gómez Fernández | 250,00 € | 265,00 € | IVA 21% + **Retención IRPF 15%** | 

![Listado de facturas recibidas de proveedores](img/20.png)

## 6. Ejercicio 6 — Exportación y verificación

Se exportaron los registros cargados en formato `.xlsx` (con la opción *Exportación compatible con importación* activada) guardándolos en `datos/exportacion/`, y se realizó el cotejo frente al fichero origen `datos_parguelaplus.xlsx`:

| Modelo | Filas en la hoja origen | Registros en Odoo | Diferencia y causa | 
| ----- | ----- | ----- | ----- | 
| **Clientes** | 8 | 8 | **0** — Todos importados correctamente (incluyendo `Ferretería O Castro` y `Tecnologias do Minho Lda.`). | 
| **Proveedores** | 5 | 5 | **0** — Todos importados correctamente (4 sociedades + 1 autónoma). | 
| **Personas de contacto** | 12 | 12 | **0** — Todas vinculadas a sus empresas padre mediante `parent_id/id`. | 
| **Productos** | 14 | 14 | **0** — Catálogo completo importado. | 
| **Facturas emitidas** | 12 líneas (6 facturas) | 6 | **0** — En la hoja cada fila es una línea; en Odoo se agrupan en 6 facturas (`F2026-0101` a `F2026-0106`). | 
| **Facturas recibidas** | 8 líneas (5 facturas) | 5 | **0** — En la hoja cada fila es una línea; en Odoo se agrupan en 5 facturas de proveedor. | 

* **Verificación de totales:** La suma de las 6 facturas emitidas de octubre coincide exactamente con los importes de control del apartado 7 (`9.140,00 €` de base imponible y `10.507,25 €` total con impuestos).
* **Exportación para gestoría (Minimización de datos — RGPD):** Se generó un fichero específico en `datos/exportacion/` exportando exclusivamente los campos estrictamente necesarios para la gestoría (`Nombre`, `NIF`, `Dirección`, `Código Postal`, `Población` y `País`), omitiendo teléfonos y correos personales de contacto.

## 7. Ejercicio 7 — Módulo adicional

* **Módulo seleccionado:** **Proyectos (`project`)**.

![Instalación del módulo Proyecto](img/21.png)

* **Justificación frente a las otras opciones (Punto de venta / Empleados):**
  * ParguelaPlus S.L. es una empresa B2B de venta de equipos, licencias y servicios técnicos (instalaciones, soporte por horas y mantenimiento mensual como `SV-001`, `SV-002` y `SV-003`), no un comercio minorista de venta rápida en mostrador (por lo que *Punto de venta / PoS* no aporta valor).
  * Frente a *Empleados*, el módulo **Proyectos** (disponible íntegramente en Odoo 19 Community para gestión de proyectos, etapas Kanban y tareas) permite organizar y hacer seguimiento de las implantaciones, instalaciones de puestos de trabajo y mantenimientos mensuales contratados por los clientes.

* **Configuración y datos introducidos:**
  * Se activó el módulo **Proyecto** desde *Aplicaciones*.
  * Se creó un tablero de proyecto con etapas configuradas (`preparacion`, `actuacion`) y sus correspondientes tareas en vista Kanban.

![Tablero de proyecto creado](img/22.jpg)
![Tareas configuradas en el proyecto](img/23.jpg)

## 8. Copia de seguridad final

Al finalizar todas las comprobaciones, se generó la copia de seguridad completa desde el gestor de bases de datos (`http://localhost:8069/web/database/manager`) sobre la base `real` en formato `.zip` (incluyendo volcado SQL de PostgreSQL y carpeta `filestore`):

* **Nombre del fichero entregado en el aula virtual:** `real_2026-12-01.zip` *(no incluido en el repositorio por seguridad y protección de datos).*
* **Fecha y hora de realización:** 1 de diciembre de 2026, 13:55 (actualizado tras verificación final el 2 de diciembre de 2026).
* **Base de datos de respaldo previa:** `real_antes_facturas` conservada en el servidor local.

## 9. Registro de incidencias

| Fecha | Síntoma | Causa | Solución | 
| ----- | ----- | ----- | ----- | 
| 26/11/2026 | Error de validación del campo `vat` (NIF) al probar la importación de clientes y proveedores. | Los NIF españoles en la hoja Excel no incluían el código ISO del país (`ES`). | Se añadió el prefijo `ES` a todos los NIF españoles y se asignó `España` en `country_id`. | 
| 01/12/2026 | Al importar categorías de producto, Odoo no reconocía los códigos de cuenta `700`, `705` y `600`. | El Plan General Contable español en Odoo utiliza cuentas de 6 dígitos (`700000`, `705000`, `600000`). | Se consultó el Plan Contable y se actualizaron los códigos a 6 dígitos en la plantilla. | 
| 01/12/2026 | Error `No matching record found` al mapear los impuestos en la importación de productos. | Los nombres de los impuestos de la localización española son largos y diferían de la hoja Excel. | Se exportaron los impuestos con su `ID externo` y se importaron por `taxes_id/id` y `supplier_taxes_id/id`. | 
| 01/12/2026 | En la factura `F2026-0103` (*Ferretería O Castro*) solo se aplicaba el 21% de IVA y no el 5,2% de recargo de equivalencia. | La posición fiscal *Recargo de Equivalencia* no tenía activada la detección automática. | Se activó la casilla **Detectar automáticamente** en *Facturación → Configuración → Posiciones fiscales → Recargo de Equivalencia*. | 
| 02/12/2026 | En la factura `F2026-0102` (*Academia Castelao S.Coop.*) faltaba aplicar el 10% de descuento en la línea `SW-002` (sumaba 1.672,00 € de base en lugar de 1.520,80 €). | El descuento de la hoja Excel no se había reflejado en la línea al crearla inicialmente. | Se restableció la factura a borrador (conservando el número `F2026-0102`), se aplicó el 10% de descuento y se volvió a confirmar. | 

## 10. Declaración de uso de IA

* **Herramienta utilizada:** Gemini (Google).
* **Finalidad:**
  1. Obtener una guía paso a paso más detallada durante la implantación (menús exactos de Odoo 19, mapeo de columnas para importación y resolución de errores de validación).
  2. Estructuración, redacción y revisión técnica de este documento `README.md` a partir de las capturas de pantalla propias y del guion oficial (`SXE_UD2_Tarea 11`).
* **Modificaciones realizadas sobre la salida:** Se contrastaron las indicaciones de la guía con el comportamiento real de nuestra instancia de Odoo 19 (ajustando nombres de campos y rutas específicas), y se verificaron las referencias exactas a nuestras capturas (`img/1.png` a `img/23.jpg` e `img/101.png` a `img/107.png`), los códigos del plan contable y los totales comprobados en la base de datos.