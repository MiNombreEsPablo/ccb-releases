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
  **Inicio** y **Fin** con formato **DD/MM/AAAA**. Si solo indicas **Inicio**, se selecciona un día.
  Pulsa **Continuar** y en **Detalle** elige **Programar** o **Ya tomadas**. Cada día con jornada admite día
  completo, medio día o un tramo con hora de inicio y fin. Los descansos y festivos marcados por CCB
  quedan sin cargo. Pulsa **Continuar** para ver la **Confirmación** con fechas, periodos, cargo y
  saldo disponible antes y después de guardar.
- **Ya tomadas.** Si ocurrieron hasta hoy, confirma con **Registrar como tomadas**. El movimiento se
  guarda en **Tomadas** y se descuenta del saldo del periodo que corresponde a la fecha.
- **Programadas.** **Programar vacaciones** aparta los días. **Marcar tomadas** los mueve a días tomados
  con el cargo que confirmaste. **Cancelar reserva** devuelve los días al disponible.
- **Periodo de descuento.** Si los días con cargo corresponden a un solo periodo, CCB lo asigna
  automáticamente según las fechas. Si corresponden a varios, aplica la regla de **Nuevo cliente** o
  **Editar cliente**, debajo de **RFC/RUT**. **Repartir entre periodos** asigna cada jornada al suyo.
  **Cargar al periodo elegido** te pide elegir en **Detalle** entre los periodos de esas fechas.
  Si una jornada queda fuera de los periodos disponibles, crea uno que cubra la fecha indicada.
- **Saldo pendiente o insuficiente.** Desde **Confirmación**, selecciona **Capturar saldo inicial** o
  **Ajustar saldo con motivo** en el periodo indicado. Al guardar el saldo se actualiza el cargo y se
  conservan las fechas y las jornadas del registro.
- **Reporte individual en PDF.** En la pestaña **Vacaciones** de un colaborador, selecciona el periodo
  y pulsa **Reporte de vacaciones**. El PDF incluye su saldo, los ajustes y las fechas y horas de los movimientos.
- **Reporte del cliente en Excel.** En **Cliente → Colaboradores**, pulsa **Reporte de vacaciones**.
  El archivo abarca todas las sucursales del cliente y las fichas archivadas. Cada fila muestra el periodo vigente
  del colaborador a la fecha de corte e indica **Sin periodo vigente** o **Por capturar** cuando corresponda.
- Los movimientos se guardan con la ficha en la base local. Archivar conserva el historial. La eliminación
  definitiva del colaborador o del cliente elimina también los periodos, saldos y movimientos asociados.

## Asistencia de un cliente

### 1. Alta del cliente y ficha de reglas
**Clientes → + Nuevo cliente.** Después llena la **ficha de reglas**, idealmente durante la
evaluación con la empresa:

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

Guarda con **Guardar ficha** (barra de abajo).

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
que se repite. Captura el **Horario base** y usa las casillas para marcar los días laborables.
Edita la entrada, la salida o el descanso de cualquier día en su fila. Por ejemplo, el sábado
puede tener su propia jornada. Los días que usan el horario base se actualizan al editarlo.

Usa **Horario individual por día** para combinar turnos fijos, flexibles o descansos. Con
**Rotación por día**, arma una secuencia de turnos y descansos. Con **Rotación por semana**
puedes armar varias semanas de siete días. El ciclo comienza en la fecha de **Vigente desde**.
Si la vigencia cruza un periodo cerrado, el aviso aparece junto a la fecha para que puedas corregirla.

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
**Asistencia → (periodo)**:
- **Días incompletos por resolver:** a alguien le falta la entrada o la salida. Revisa (en
  cámaras, por ejemplo) y pulsa **Resolver**: fijar la salida, contar el día completo, falta
  justificada o injustificada… **Todo ajuste necesita un motivo**, y puedes adjuntar
  evidencia. Queda registrado en el reporte.
- En **Colaboradores**, haz clic izquierdo en el nombre para abrir su historial en el periodo
  que estás consultando. Pulsa otra celda de la fila para ver el calendario diario, con marcajes,
  horas netas, retardos y estado de cada día. En un periodo abierto, usa **Ajustar** para corregir
  un día o **Deshacer** para revertir un ajuste.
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
