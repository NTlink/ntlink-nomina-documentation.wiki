## 📝 Nómina 


### ℹ️ **Datos Generales**

En esta sección se introducen los datos principales del comprobante fiscal:

- **Información del emisor y receptor**: Datos esenciales sobre ambas partes como lo son RFC y Razón Social.

- **Datos adicionales**:
  - Centro de Trabajo: Lugar de expedición del comprobante.
 - **Folio y serie del comprobante**.
- Periodicidad
- **Tipo del Nómina:** Puede seleccionar entre ordinaria o extraordinaria 
- **Observaciones:** Datos adicionales de la factura.



![Datos Generales](https://github.com/NTlink/ntlink-nomina-documentation/blob/master/images/datosgenerales.gif)



### 🔢 **Relacionados**

Permite vincular recibos previos: 

- **Folio fiscal (UUID)**: Introduce el UUID de la factura relacionada.
- **Tipo de relación**: Define cómo se vinculan los documentos (por ejemplo, sustitución o devolución).

![Relacionados](https://github.com/NTlink/ntlink-nomina-documentation/blob/master/images/relacioandosnom.gif)


### 🔢  **Nómina**

Esta sección es para añadir todos los datos referentes al recibo de nómina, los obligatorios son:  

* Fecha de pago
* Días Pagados
* Fecha de inicio de pago
* Fecha Final de Pago


#### Percepciones


Para agregar percepciones al nuevo recibo nos colocamos en la pestaña “Percepciones”


Dentro de esta sección se deberán agregar los campos: 

* Tipo de percepción: Correspondiente a las establecidas por el SAT
* Clave: Se puede colocar la clave de control interno para identificar la recepcion.
* Importe Gravado: se debe registrar el importe por concepto de percepción pagada, debe ser mayor a cero.
* Importe Exento: se debe registrar el importe por concepto de percepción pagada, debe ser mayor a cero

![Percepciones](https://github.com/NTlink/ntlink-nomina-documentation/blob/master/images/percepciones.gif)


Horas Extra

Sección especial para capturar el pago de horas extraordinarias. Para usar esta opción sera necesario agregar previamente una percepcion correspondiente a horas extra 

![horasextra](https://github.com/NTlink/ntlink-nomina-documentation/blob/master/images/horasextra.gif)


Separación Indemnización

    En caso de necesitarlo permite ingresar percepciones correspondientes a separaciones o indemnizaciones.

![horasextra](https://github.com/NTlink/ntlink-nomina-documentation/blob/master/images/separacion.gif)

5.2.3 Jubilación, Pensiones, Retiro

   En caso de necesitarlo se puede capturar percepciones relacionadas con jubilación, pensiones o haberes de retiro.

![horasextra](https://github.com/NTlink/ntlink-nomina-documentation/blob/master/images/retiro.gif)


5.3 Deducciones

    Descripción:
    Ingreso de deducciones que se aplican al recibo (por ejemplo, impuestos, aportaciones, etc.).

5.4 Otros Pagos

    Descripción:
    Permite registrar conceptos adicionales como reintegros, subsidios, viáticos, etc.

5.4.1 Compensación Saldo a Favor

    Descripción:
    Sección para agregar pagos que compensen saldos a favor en el recibo.

5.5 Incapacidades

    Descripción:
    Registro de información relativa a incapacidades que puedan afectar el recibo.










---

## 📝 **XML y PDF**

Una vez el llenado del comprobante este terminado y el CFDI cumpla con las validaciones correspondientes, se procederá a timbrar el comprobante.
Al terminar el proceso de certificación el portal entrega el archivo XML correspondiente y representación impresa (PDF) para su consulta, al mismo tiempo, estos se envían vía correo electrónico al email configurado en el receptor del comprobante (Cliente) 


![timbrado](https://github.com/NTlink/ntlink-portal-documentation/blob/master/images/timbrado.gif





5.6 Generación, Vista Previa o Errores

    Descripción:
    Finalización del proceso de generación del recibo.

5.6.1 Vista Previa

    Descripción:
    Permite previsualizar el recibo en formato PDF antes de su emisión final.

5.6.2 Error

    Descripción:
    Muestra mensajes de error en caso de inconsistencias o datos faltantes durante la generación.

5.6.3 Generación Exitosa

    Descripción:
    Confirmación y mensaje de éxito al generar el recibo de nómina correctamente.