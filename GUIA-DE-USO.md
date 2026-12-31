# Guía de uso de CCB

Para el consultor de Coach con Bigotes. CCB funciona en tu computadora, sin internet, y guarda
una copia de tus datos en la carpeta de respaldos que elijas.

## Instalar

1. Descarga `CCB-Setup-X.Y.Z.exe` de la página de versiones y ábrelo. Se instala solo, sin
   preguntas, y deja un acceso directo "CCB".
   - La primera vez, Windows puede mostrar **"Windows protegió tu PC"**: haz clic en
     **Más información → Ejecutar de todas formas**. Pasa porque la app aún no tiene firma
     digital de pago; es normal.
   - Alternativa sin instalar: `CCB-Portable-X.Y.Z.exe`, que se abre directo (por ejemplo,
     desde una USB). La versión portátil **no se actualiza sola**.
2. La versión instalada se **actualiza sola**: cuando hay una nueva, aparece una barra azul
   con el botón "Reiniciar y actualizar".

## Primer uso (5 minutos)

1. **Ajustes → Respaldos → elige una carpeta** dentro de Google Drive, OneDrive o Dropbox
   (CCB sugiere OneDrive si lo tienes). Hasta que lo hagas, verás un aviso amarillo arriba.
2. **Ajustes → Consultor:** tu nombre como aparecerá en los reportes y tus categorías no
   facturables (administración, traslados, ventas…).

Usa las flechas a la izquierda del cronómetro para **volver** o **avanzar** por tu historial de pantallas.
Por ejemplo, desde un periodo puedes volver a la pestaña del cliente desde la que lo abriste.

## Capturar fechas

Escribe los ocho números del día, mes y año. Si tecleas **14032025**, CCB muestra **14/03/2025**.
Puedes corregir los dígitos directamente o elegir la fecha en el calendario. Si una fecha opcional
queda vacía, puedes guardar el formulario. Si la fecha está incompleta, es imposible o queda fuera
del rango permitido, corrígela antes de guardar.

## Tu tiempo

- **Cronómetro** (barra de arriba): escribe qué haces, elige el proyecto o la categoría no
  facturable y pulsa **▶ Iniciar**. **■ Detener** al terminar. Solo hay un cronómetro a la vez.
- **Hoy:** tus registros de los últimos 7 días. Haz clic en uno para corregirlo o borrarlo;
  "+ Agregar tiempo" para registrar después.
- **Hojas de tiempo:** la semana en una cuadrícula, con proyectos en las filas y días en las
  columnas. Haz clic en una celda para agregar tiempo.
- **Mis reportes:** horas por proyecto y tu **tarifa efectiva** (honorario fijo ÷ horas), y
  cuánto tiempo no facturable te cuesta cada mes. Se exporta en PDF o CSV.

Los proyectos se crean en **Clientes → (cliente) → Proyectos**, con su honorario fijo y su
moneda (MXN o CLP).

## Menú de la tarjeta del cliente

En **Clientes**, haz clic derecho sobre la tarjeta. El menú se abre junto al cursor.
También puedes pasar el cursor sobre la tarjeta o llegar a ella con el teclado y
abrir **⋯** en la esquina superior derecha. Ambos accesos muestran las acciones
en orden alfabético por su nombre visible.

- **Abrir** entra en la ficha del cliente.
- **Archivar** oculta la ficha de la lista principal. Activa **Ver archivados** para verla
  y elige **Restaurar** en su menú para devolverla a la lista principal.
- **Editar…** permite cambiar el nombre, el RFC o RUT y las notas.
- **Fijar** pone el cliente al principio de la lista con una chincheta. El último que fijes
  aparece primero. **Desfijar** devuelve el cliente al orden alfabético.

## Eliminar un cliente

En el menú de la tarjeta, elige **Eliminar cliente…**.
Confirma en la ventana que muestra el nombre de la empresa.
El borrado es permanente. Incluye la ficha y sus colaboradores activos y archivados, el historial
de horarios, las vacaciones y sus ajustes, los relojes, las importaciones, los marcajes, los ajustes, el banco de tiempo, los
cierres, los proyectos y las horas registradas en ellos. La recuperación requiere un respaldo anterior.

## Política de vacaciones del cliente

Para una empresa de México, abre **Política de vacaciones** al crear o editar el cliente.
En **Reglas → Vacaciones** también puedes fijar desde cuándo aplica la política y mantener los tramos por antigüedad.

- El ciclo de gestión puede ser el año calendario, el aniversario del colaborador o un intervalo manual.
  El 1 de enero inicia un ciclo calendario. En **Días legales pendientes**, cada saldo sigue asociado
  al aniversario que lo generó y muestra su fecha límite de otorgamiento. **Usar saldo** permite
  elegir ese periodo como origen del descuento.
- Los días anuales se pueden tomar de la regla por antigüedad o de una cantidad de la empresa.
  CCB aplica al menos el mínimo del año de servicio. Los saldos iniciales ya capturados se conservan.
- Durante el primer año puedes desactivar los anticipos, autorizarlos manualmente o usar el
  proporcional acumulado como límite de la autorización. El proporcional estimado por baja se sigue mostrando.
- Desde **Vacaciones → Política de vacaciones**, el colaborador puede usar la política del cliente
  o personalizar campos con una fecha de vigencia y un motivo.
- En **Días extra de la empresa**, usa **Otorgar días extra** para capturar cantidad, inicio y motivo.
  Los extras se acumulan, vencen al cierre de su ciclo o vencen en una fecha elegida según la política
  aplicada al otorgarlos. Para programarlos o registrar su uso, abre **Usar días extra** en la autorización.
  El cargo se muestra en **Historial de días extra** y conserva el origen del saldo.

## Vacaciones por colaborador

En **Clientes → Cliente → Colaboradores**, haz clic izquierdo en el nombre para abrir su historial.
La pestaña **Vacaciones** aparece junto a **Asistencia**, **Marcajes** y **Banco de tiempo**.
También está en **Editar colaborador** y en el botón **Editar** de la fila.

- **Periodo y saldo inicial.** Elige o crea un periodo, captura los días disponibles al inicio y consulta
  los días programados y tomados en esa ficha. CCB recuerda el periodo seleccionado para cada persona
  incluso al reabrir la aplicación. Para México muestra el mínimo de referencia y el plazo para conceder
  las vacaciones de los periodos por aniversario. [Ley Federal del Trabajo, arts. 76 a 81](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFT.pdf#page=24)
- **Eliminar un periodo.** Haz clic derecho en el periodo seleccionado o abre **⋯** a su lado.
  Elige **Eliminar periodo…** y confirma las fechas y el saldo inicial que se va a eliminar.
  La acción está disponible en periodos manuales sin reservas ni ajustes registrados.
- **Registrar vacaciones.** En **Calendario** elige las fechas en la cuadrícula o escríbelas arriba en
  **Inicio** y **Fin**. Escribe los números y CCB agrega las diagonales. Si solo indicas **Inicio**,
  se selecciona un día.
  Pulsa **Continuar** y en **Detalle** elige **Programar** o **Ya tomadas**. Cada día con jornada admite día
  completo, medio día o un tramo con hora de inicio y fin. Los descansos y festivos marcados por CCB
  quedan sin cargo. Pulsa **Continuar** para ver la **Confirmación** con fechas, periodos, cargo y
  saldo disponible antes y después de guardar.
- **Ya tomadas.** Si ocurrieron hasta hoy, confirma con **Registrar como tomadas**. El movimiento se
  guarda en **Tomadas** y se descuenta del saldo del periodo que corresponde a la fecha.
- **Programadas.** **Programar vacaciones** aparta los días. **Marcar tomadas** los mueve a días tomados
  con el cargo que confirmaste. **Cancelar reserva** devuelve los días al disponible.
- **Justificación en Asistencia.** Las vacaciones programadas y tomadas se aplican a las jornadas
  de periodos abiertos. Un medio día cubre hasta media jornada pendiente. Un tramo por horas usa
  el horario registrado. Si coincide con un permiso o una incapacidad, se conserva esa justificación
  en las horas compartidas. Cancelar una reserva retira su justificación de Asistencia en periodos abiertos.
- **Periodo de descuento.** Si los días con cargo corresponden a un solo periodo, CCB lo asigna
  automáticamente según las fechas. Si corresponden a varios, aplica la regla de **Nuevo cliente** o
  **Editar cliente**, debajo de **RFC/RUT**. **Repartir entre periodos** asigna cada jornada al suyo.
  **Cargar al periodo elegido** te pide elegir en **Detalle** entre los periodos de esas fechas.
  Si una jornada queda fuera de los periodos disponibles, crea uno que cubra la fecha indicada.
- **Saldo pendiente o insuficiente.** Desde **Confirmación**, selecciona **Capturar saldo inicial** o
  **Ajustar saldo con motivo** en el periodo indicado. Al guardar el saldo se actualiza el cargo y se
  conservan las fechas y las jornadas del registro.
- **Ajustar saldo con motivo.** Elige **Sumar días** o **Restar días**, escribe la cantidad sin signo
  y captura el motivo. Antes de guardar, revisa cuánto quedará disponible en el periodo. Si el ajuste
  dejaría el saldo en negativo, CCB pide corregir la cantidad.
- **Corregir un ajuste guardado.** En **Historial**, abre **⋯** en el ajuste vigente y elige **Editar ajuste**
  o **Eliminar ajuste**. Escribe el motivo y confirma el saldo resultante. El historial conserva el
  movimiento original y muestra la corrección con los valores anterior y nuevo. Al eliminar, se
  revierte el efecto del ajuste en el saldo del mismo periodo.
- **Reporte individual en PDF.** En la pestaña **Vacaciones** de un colaborador, selecciona el periodo
  y pulsa **Reporte de vacaciones**. El PDF incluye su saldo, los ajustes y las fechas y horas de los movimientos.
- **Reporte del cliente en Excel.** En **Cliente → Colaboradores**, pulsa **Reporte de vacaciones**.
  El archivo abarca todas las sucursales del cliente y las fichas archivadas. Cada fila muestra el periodo vigente
  del colaborador a la fecha de corte e indica **Sin periodo vigente** o **Por capturar** cuando corresponda.
- Los movimientos se guardan con la ficha en la base local. Archivar conserva el historial. La eliminación
  definitiva del colaborador o del cliente elimina también los periodos, saldos y movimientos asociados.

## Contratos, antigüedad y vacaciones en México

- Desde **Colaboradores**, abre la ficha o entra en **Editar → Contratos**. Captura contratos por tiempo determinado o indeterminado. Desde un contrato con fecha final puedes iniciar una renovación. La antigüedad reconocida se conserva y puede corregirse con motivo. Para registrar la baja efectiva, usa **Editar → Datos**.
- En **Reglas → Vacaciones**, configura desde qué fecha se usa cada regla, los días por años cumplidos, la prima y si la empresa permite anticipos. CCB muestra la referencia de la [Ley Federal del Trabajo, artículos 76 a 81](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFT.pdf#page=24). Los saldos iniciales y los ajustes siguen en la ficha del colaborador.
- Antes del primer aniversario, **Vacaciones** muestra un proporcional estimado por baja. Para permitir que el colaborador disfrute días en ese momento, autorízalos con motivo si la regla de su empresa lo permite. Regístralos en el periodo de anticipadas. En el primer aniversario, captura el saldo inicial completo y CCB descuenta los anticipos registrados de ese periodo.
- Al indicar la fecha de la baja, CCB muestra los días pendientes de periodos cumplidos y el proporcional del año en curso. Usa días calendario del ciclo de antigüedad, incluido el último día de la relación de trabajo. Descuenta los días tomados con cargo al saldo. Revisa el salario diario, la prima y los periodos por capturar. El total incorpora los saldos iniciales confirmados y el proporcional. Los periodos sin saldo inicial se muestran por confirmar. Después de guardar la baja puedes registrar, desde **Vacaciones**, importes ya pagados por los días pendientes y corregirlos con motivo. Ese registro sirve para la estimación del saldo a liquidar.

Por ejemplo, si una persona cumple seis meses y la regla de su primer año es de 12 días, la parte proporcional ronda los seis días. Si ya disfrutó dos días anticipados, CCB los descuenta del proporcional en una baja previa al primer aniversario. Si continúa, esos días se cargan al saldo del primer aniversario. Las renovaciones por sí solas conservan el cómputo desde la fecha reconocida.

## Pendientes de un cliente

En **Clientes → [cliente] → Pendientes**, elige **Todas** las sucursales o una en particular.
El selector **Periodo de asistencia** abre el periodo con datos más reciente que sigue abierto y
permite revisar los demás. Usa **Resolver** para abrir el ajuste de un día incompleto y
**Abrir periodo** para revisar o cerrar el periodo.

Las vacaciones aparecen por confirmar cuando ya pasó su fecha de fin y la reserva sigue programada.
**Revisar reserva** abre la ficha en Vacaciones, desde donde puedes marcarla como tomada o cancelarla.

Los periodos y los casos que corresponden a varias sucursales o que no tienen una identificada
aparecen una vez en **General del cliente**. Ese bloque es visible con cualquier filtro. Un aviso
se retira al guardar su resolución, cerrar el periodo o actualizar la reserva.

## Calendario de ausencias

En **Clientes → [cliente] → Calendario**, consulta la semana de lunes a domingo. Usa las flechas
para cambiar de semana y **Esta semana** para regresar. El filtro **Sucursal** muestra todas las
sucursales o la que elijas. Un colaborador vinculado a varias aparece una sola vez en la vista
conjunta y está disponible en el filtro de cada sucursal vinculada.

Cada fila muestra las vacaciones programadas y tomadas, los permisos y las incapacidades. El
calendario indica los descansos según el horario vigente en cada fecha. Pulsa una ausencia para
abrir la pestaña correspondiente del colaborador.

### Programar vacaciones por sucursal

En **Calendario**, pulsa **Programar vacaciones por sucursal**. Elige la sucursal, el inicio, el fin
y el tratamiento del saldo. La lista muestra las jornadas de cada persona y el cargo previsto. Si
una persona trabaja en varias sucursales, márcala expresamente para incluirla.

- **Cargar al saldo** aparta los días laborables de los periodos correspondientes. Si la regla del
  cliente permite elegir un solo periodo cuando el rango cruza dos, selecciónalo en la fila de esa
  persona. El saldo insuficiente se indica antes de programar.
- **Sin cargo al saldo** guarda las jornadas concedidas por la empresa sin utilizar el saldo. Puedes
  consultar estas reservas en la pestaña **Vacaciones** de cada colaborador.

En Asistencia aparecerá **Vacaciones** en las jornadas programadas de los periodos abiertos. Los
resultados ya cerrados se conservan. En la ficha del colaborador puedes marcar la reserva como tomada
o cancelar una que siga programada. La cancelación devuelve el cargo al saldo cuando corresponde y
retira la justificación de los periodos abiertos.

## Permisos e incapacidades

En **Colaboradores → Abrir → Permisos e incapacidades** elige **Registrar ausencia**. También
puedes empezar desde **Asistencia**. Los permisos se registran por días o por horas y las
incapacidades por días. Elige **Con goce** o **Sin goce** y escribe el motivo. Puedes adjuntar el
comprobante en ese momento o añadirlo después desde **Editar**.

CCB guarda el rango completo de la constancia. Si va de viernes a lunes y el domingo es descanso,
el historial conserva las cuatro fechas. Asistencia justifica únicamente las jornadas que estaban
programadas, incluidas las horas indicadas dentro de la jornada cuando el permiso es por horas.
La justificación aparece en verde, separada de las horas trabajadas. Para **Sin goce**, el descuento
se calcula en proporción a la jornada de cada fecha en la prenómina del periodo abierto.

Si el rango cruza un periodo cerrado, los resultados ya guardados se conservan. Las fechas del
periodo abierto sí se aplican a Asistencia y prenómina. El PDF y el Excel de detalle de asistencia
muestran el tipo y la duración en cada fecha. El motivo y el comprobante se consultan en la ficha.
Usa **Versiones** para recuperar la información anterior a una edición o cancelación. Los
comprobantes quedan en la base de datos local y se pueden guardar como copia desde esa sección.

### Salida anticipada autorizada

En **Asistencia**, abre el periodo y el detalle del colaborador. Pulsa **Ajustar** en el día y elige
**Salida anticipada autorizada** en **Decisión**. La opción aparece en un periodo abierto si el día
es laborable y hay una salida registrada antes de que termine el turno.

CCB propone el tramo entre la salida y el fin del turno. Ajusta **Desde** y **Hasta**, revisa las
horas con goce, escribe el motivo y pulsa **Guardar permiso**. Por ejemplo, si la salida se registró
a las 11:45 y la empresa autorizó salir a partir de las 12:00, captura el permiso de 12:00 al fin del
turno. El marcaje de las 11:45 queda registrado y los minutos anteriores al permiso se pueden revisar.

El permiso aparece en **Permisos e incapacidades**, donde puedes consultar el motivo, editarlo o
cancelarlo. También puedes adjuntar evidencia al guardarlo.

## Asistencia de un cliente

### 1. Alta del cliente y ficha de reglas
**Clientes → + Nuevo cliente.** Al crear el cliente, vuelves al listado. Abre su tarjeta y entra en
**Reglas** para llenar la ficha, idealmente durante la evaluación con la empresa.

| Sección | Qué defines |
|---|---|
| 1 General | Periodo de pago (quincenal, mensual o semanal) y moneda |
| 2 Horarios | Entrada y salida por día y minutos de descanso **no checado** (p. ej. 120 = desayuno + comida). Un día sin horario es descanso pagado |
| 3 Retardos y faltas | Tolerancia, cuántos retardos equivalen a una falta, qué hacer con días incompletos |
| 4 Prenómina | Si se descuentan las faltas injustificadas (sí, no o según contrato) y el efecto de los retardos (nunca una multa) |
| 5 Horas extra | Banco de tiempo, pago o no se consideran, y el mínimo de minutos para contar |
| 6 Festivos | Los de ley y los de la empresa, y si se paga el festivo trabajado |
| 7 Bonos | "¿La empresa cuenta con incentivos de cumplimiento de horario?" → reglas (p. ej. 0 retardos → $500) |
| 8 Reportes | Quién recibe qué (Dirección, Finanzas, Nómina), firma del colaborador y formato |

Pulsa **Guardar ficha** en la barra inferior. Al confirmar el guardado, CCB vuelve al listado de **Clientes**.

### 2. Importar el archivo del reloj
1. En el reloj: exporta **"Todos los informes"** a la USB.
2. En CCB: **Importar archivo del reloj → Elegir archivo…**
3. Elige **de qué reloj es el archivo**. Si el cliente tiene más de una sucursal (un reloj en
   cada una), cada reloj numera a su gente desde 1, así que el ID 1 de una sucursal **no es** el
   ID 1 de otra. CCB sugiere el reloj cuando los IDs y nombres coinciden; si es de otra sucursal,
   elige **+ Reloj nuevo…** y ponle nombre. Los relojes se pueden renombrar en **Colaboradores**.
4. Revisa la vista previa:
   - El periodo del archivo y cuántos marcajes son **nuevos**. Si importas un archivo que se
     traslapa con otro, los repetidos se ignoran.
   - Cada **ID del reloj** con su colaborador. Para los IDs nuevos, CCB propone crearlos: pon
     la **fecha de ingreso** de quien entró en este periodo y marca **Exento** a quien no
     checa (el gerente, por ejemplo).
   - **Una persona en varias sucursales:** en el segundo reloj elige **Es <nombre>** junto a su
     ID (CCB lo sugiere cuando el nombre coincide). Queda como una sola persona con un ID en
     cada reloj. Los días con marcajes en dos relojes se marcan como **incompletos** para que
     los revises y los resuelvas con un ajuste.
   - **Hora del reloj:** si el reloj estaba adelantado 5 minutos, pon −5.
5. **Importar.** CCB guarda una copia descargable del archivo del reloj. Si después eliminas
   a un colaborador incluido, CCB la reemplaza por un Excel depurado con los registros de
   asistencia de los demás.

Después, en **Colaboradores**, completa el **sueldo** de cada persona (por periodo: quincenal
si el cliente paga quincenal).

En **Editar → Horario de trabajo**, elige **Horario fijo individual** para configurar una semana
que se repite. Usa las casillas para marcar los días laborables. Cuando cambias la entrada,
la salida o el descanso del **Horario base**, ese campo se actualiza en cada día laborable.
Puedes ajustar cualquier día en su propia fila. Por ejemplo, pon una salida distinta el sábado.

Usa **Horario individual por día** para combinar turnos fijos, flexibles o descansos. Con
**Rotación por día**, arma una secuencia de turnos y descansos. Con **Rotación por semana**
puedes armar varias semanas de siete días. El ciclo comienza en la fecha de **Vigente desde**.

Al abrir la ficha, CCB selecciona la vigencia actual y muestra su fecha en **Horario de trabajo**.
Puedes elegir otra vigencia guardada o indicar otra fecha en **Vigente desde** para guardar un cambio.
Si la fecha cruza un periodo cerrado, el aviso aparece junto a la fecha para que puedas corregirla.

En un **turno flexible**, indica la ventana de entrada, la meta de horas netas y el descanso.
Se considera retardo una entrada posterior al fin de la ventana. El historial muestra la meta,
el tiempo faltante y la salida prevista cuando corresponde. Si el cliente descuenta minutos de
retardo, CCB limita el descuento del turno flexible a los minutos que faltan para cumplir su meta.
Guarda los turnos dentro del mismo día. CCB aplica cada cambio desde su fecha de vigencia y
conserva los periodos ya cerrados.

Para quitar un cambio que ya guardaste, selecciona la fecha en **Vigencias guardadas**, abre **⋯**
y elige **Eliminar vigencia**. La confirmación indica qué horario se usará en los periodos abiertos.
La fecha anterior vuelve a aplicar hasta la siguiente vigencia, si existe. Si era la primera, se usa el
horario base anterior del colaborador o del cliente. Los reportes cerrados conservan sus cifras, también
cuando vuelves a generarlos por sucursal.

En **Clientes → Colaboradores**, haz clic izquierdo en el nombre para abrir el historial. Usa el
clic derecho para ver el menú, con las acciones en orden alfabético por su nombre visible.

- **Abrir** muestra su asistencia por periodo, los marcajes por fecha y sucursal, los movimientos
  de su banco de tiempo y sus vacaciones. Para un periodo de asistencia cerrado, CCB muestra
  el resultado guardado.
- **Archivar** la oculta de la lista principal y conserva su ficha y su historial. En
  **Ver archivados**, haz clic derecho en su nombre y elige **Restaurar** para volver a mostrarla.
  El estado de archivo se guarda como parte de la base local y se incluye en sus respaldos.
  La fecha de baja sigue determinando hasta cuándo cuenta para asistencia.
- **Eliminar** aparece en el mismo menú y al final de **Editar**. En la confirmación, puedes
  elegir **Cancelar** o **Archivar**. **Aceptar** elimina permanentemente la ficha y sus
  marcajes, ajustes y movimientos del banco de tiempo. CCB localiza los marcajes por reloj e
  ID dentro del cliente, depura las copias de Excel afectadas y recalcula los totales de los
  cierres en los que figuraba la ficha. CCB conserva el resultado individual de cada uno de los
  demás colaboradores. Los archivos descargados, los respaldos previos y el reloj se gestionan
  por separado.

### 3. Revisar el periodo
**Asistencia → (periodo)**

- En **Días incompletos por resolver**, abre **!** junto a la jornada para ver el diagnóstico. Un
  marcaje sin pareja indica que se debe revisar si sobra una marca o falta registrar otra. Pulsa
  **Resolver** para elegir el ajuste.
- Selecciona la hora que quieres ignorar en el cálculo. Se resalta en rojo y la **Vista previa**
  muestra cómo quedarían los marcajes. Si falta una hora, elige **Agregar marcaje**. Escribe un
  motivo y guarda el ajuste. Puedes adjuntar evidencia. El marcaje original se conserva y, si
  queda uno sin pareja, la incidencia sigue pendiente de revisión.
- En **Colaboradores**, haz clic izquierdo en el nombre para abrir su historial en el periodo que
  estás consultando. Pulsa otra celda de la fila para ver su calendario diario. En un periodo
  abierto, puedes usar **Ajustar** incluso si el día tiene cuatro marcajes. Los duplicados que
  quedaron fuera del cálculo por la tolerancia del cliente aparecen en el aviso de la jornada. Usa
  **Deshacer** para revertir un ajuste.
- **Prenómina y bonos:** cada concepto con su cantidad, tarifa y base; quién gana cada bono y
  por qué no ("✗ Retardos: 2 > 0").

### 4. Cerrar y enviar
1. **Cerrar periodo.** Si quedan días incompletos, **Continuar más tarde** vuelve a Asistencia
   con el periodo abierto y conserva los ajustes guardados. Al cerrar un periodo listo, los números
   se **congelan** y las horas extra pasan al **banco de tiempo**. Si faltan días sin datos
   del reloj (p. ej. el archivo se exportó antes de fin de mes), CCB te avisa y puedes cerrar
   sin esos días. Un periodo cerrado se puede **reabrir**.
2. **Reportes:** vista previa y botones **PDF** o **Excel** por destinatario (según la ficha).
   R1 Resumen · R2 Detalle por colaborador · R3 Prenómina · R4 Banco de tiempo.
   Elige el **alcance**: toda la empresa (agrupada por sucursal), una **sucursal** (solo horas y
   asistencia en ese reloj; sin pago, porque el pago es de la persona) o un **colaborador**
   (todas sus sucursales, un solo pago y un solo banco de tiempo).
3. Envíalos por correo o WhatsApp y marca **Enviado al cliente**.

### Banco de tiempo
En **Colaboradores**, haz clic en la columna **Banco** de una persona para ver sus
movimientos y **descontar** el tiempo libre que tome.

## Cómo calcula CCB

- **Horas netas** = salida − entrada − descanso no checado del horario. Si la persona checó
  cuatro veces (salida y regreso de comida), se suman los tramos.
- **Retardo:** entrada después de la hora de inicio **más la tolerancia**. Cuando hay retardo,
  se cuentan **todos** los minutos desde la hora de inicio.
- **Horas extra:** minutos después de la hora de salida, si llegan al mínimo de la ficha.
- **Falta:** día laborable sin marcajes. Antes de la fecha de ingreso o en días sin datos del
  reloj **no** cuenta como falta.
- **Doble marcaje:** dos marcajes muy cercanos (10 min por defecto) cuentan como uno.
- **Prenómina:** sueldo del periodo (proporcional si entró o salió a la mitad) − faltas
  injustificadas × salario diario (sueldo ÷ 15 quincenal, ÷ 30 mensual) + horas extra (si se
  pagan) + festivo trabajado + bonos. **Antes de ISR/IMSS.** El día de descanso nunca se
  descuenta.

## Respaldos y problemas

- CCB respalda **al cerrar la app** y **una vez al día**, y conserva los últimos 30.
- En **Ajustes → Soporte y actualizaciones**, **Abrir carpeta de datos** abre el lugar donde CCB
  guarda la base en uso. En instalaciones nuevas de Windows, CCB crea el archivo
  `%LOCALAPPDATA%\CCB RH\Datos\ccb.sqlite` al iniciar. Si ya usabas CCB, tu base sigue en su carpeta.
- **Restaurar:** Ajustes → Respaldos → Restaurar un respaldo… Antes de restaurar se guarda una
  copia de tus datos actuales.
- **Algo no funciona:** Ajustes → **Exportar diagnóstico** y envíalo al desarrollador. Incluye
  la versión y el registro técnico, sin nombres ni sueldos.
