# ProyectoCars

Sistema en Java para la gestión de renta de go karts, clientes (socios y visitantes), disponibilidad de flota y generación de recibos.

## Reglas de negocio principales

- **Tipos de go karts y tarifas por hora:**
  - **Infantil:** `$200.00 / h`
  - **Adulto:** `$300.00 / h`
  - **Doble:** `$400.00 / h`
- **Tipos de clientes:**
  - **Socio:** hasta **2 horas** por kart y **10%** de descuento.
  - **Visitante:** hasta **1 hora** por kart y **0%** de descuento.
- **Restricciones de renta:**
  - Entre **1 y 3 karts** por renta, sin números de kart repetidos.
  - Todos los karts deben encontrarse libres antes de confirmar la renta.
  - Al crear una renta los karts pasan a `"En uso"`; al finalizarla vuelven a `"Libre"`.
- Una renta pertenece a un solo cliente e incluye cada kart con su propia cantidad de horas, sin exceder el máximo permitido al cliente.
- No se permite rentar un kart que ya se encuentre en uso.
- El subtotal es la suma de la tarifa por hora de cada kart multiplicada por sus horas asignadas.
- El sistema mantiene un contador del total de rentas realizadas.
- Las clases de dominio no imprimen en consola; `Recibo` devuelve el comprobante como `String`.
- Los atributos son privados y las listas se devuelven como copias defensivas.
- Todas las excepciones contienen un mensaje descriptivo.

## Decisiones de diseño

- **Unidad de horas:** enteros positivos (`int`), con un mínimo de 1 hora y un máximo según el tipo de cliente.
- **Tipo de dato para importes:** `double` para tarifas, subtotales, descuentos y totales.
- **Estados y tipos de kart:** el estado se representa con un atributo privado `boolean libre`, que inicia en `true` y expone `"Libre"` o `"En uso"` mediante `getEstado()`. Los tipos se modelan sin `enum`, mediante herencia y polimorfismo a partir de `Kart`.
- **Ciclo de vida de los karts:** al crear una renta válida, los karts pasan a estado ocupado mediante `ocupar()`; al finalizarla, regresan a libre mediante `liberar()`.
- **Validaciones atómicas:** `GestorRentas` valida todas las reglas antes de ocupar cualquier kart o incrementar el contador.
- **Karts duplicados:** una renta no puede incluir el mismo número de kart más de una vez; se valida mediante el número de cada kart.
- **Excepciones:** `IllegalArgumentException` para argumentos nulos, vacíos o fuera de rango; `IllegalStateException` para conflictos de estado, como ocupar un kart en uso o finalizar una renta ya finalizada.

## Requisitos y tecnologías

- **Java:** JDK 21.
- **Gestor de dependencias y compilación:** Apache Maven.
- **Pruebas unitarias:** JUnit `4.13.2` y Maven Surefire Plugin `3.5.2`.

## Estructura del proyecto

```text
ProyectoCars/
├── pom.xml
├── README.md
├── Sesión 1.md
├── DiagramasProyectoFinalDyPOO-DiagramaDeClases.png
├── DiagramasProyectoFinalDyPOO-DiagramaDePaquetes.png
└── src/
    ├── main/java/
    │   ├── app/
    │   ├── karts/
    │   ├── usuarios/
    │   └── rentas/
    └── test/java/
        ├── karts/
        ├── usuarios/
        └── rentas/
```

## Diagramas

### Diagrama de paquetes

![Diagrama de paquetes](DiagramasProyectoFinalDyPOO-DiagramaDePaquetes.png)

### Diagrama de clases

![Diagrama de clases](DiagramasProyectoFinalDyPOO-DiagramaDeClases.png)

---

## Descripción de clases de producción (`src/main/java`)

### Paquete `app`
Punto de entrada de consola para interactuar con el sistema o ejecutar una demostración completa (`package-info.java`).

| Clase | Tipo | Descripción |
| --- | --- | --- |
| `Main` | Clase | Aplicación de consola con menú interactivo (gestionar flota, registrar clientes, crear/finalizar rentas, imprimir recibos e historial) y modo `--demo` para ejecutar una demostración automática del flujo completo. |

### Paquete `karts`
Modela los distintos tipos de go karts, sus tarifas, estados de disponibilidad y la administración de la flota (`package-info.java`).

| Clase / Interfaz | Tipo | Descripción |
| --- | --- | --- |
| `KartRentable` | Interfaz | Contrato público para cualquier go kart que pueda consultarse y rentarse (`getNumero`, `getTipo`, `getTarifaPorHora`, `getEstado`, `estaLibre`, `ocupar`, `liberar`). |
| `Kart` | Clase abstracta | Implementa `KartRentable`. Centraliza el número identificador positivo y las transiciones de estado (`"Libre"` / `"En uso"`), lanzando `IllegalStateException` ante cambios de estado inválidos. |
| `KartInfantil` | Clase | Subclase de `Kart` que representa un go kart de tipo `"Infantil"` con tarifa fija de `$200.00` por hora. |
| `KartAdulto` | Clase | Subclase de `Kart` que representa un go kart de tipo `"Adulto"` con tarifa fija de `$300.00` por hora. |
| `KartDoble` | Clase | Subclase de `Kart` que representa un go kart de tipo `"Doble"` con tarifa fija de `$400.00` por hora. |
| `FlotaKarts` | Clase | Administra la colección de karts registrados (`agregarKart`, `buscarPorNumero`, `listarTodos`, `listarDisponibles`). Garantiza números únicos y devuelve copias defensivas de las listas. |

### Paquete `usuarios`
Modela a los clientes del establecimiento, sus beneficios y el registro/almacenamiento en memoria (`package-info.java`).

| Clase / Interfaz | Tipo | Descripción |
| --- | --- | --- |
| `Cliente` | Interfaz | Contrato público de los clientes que realizan rentas (`getId`, `getNombre`, `getMaxHoras`, `getPorcentajeDescuento`, `calcularDescuento`). |
| `Usuario` | Clase abstracta | Implementa `Cliente`. Valida y normaliza (`trim`) identificador y nombre no vacíos, e implementa `calcularDescuento(double)` de forma polimórfica validando subtotales no negativos. |
| `Socio` | Clase | Subclase de `Usuario` para clientes con membresía. Permite hasta `2` horas por kart y otorga `10%` (`0.10`) de descuento. |
| `Visitante` | Clase | Subclase de `Usuario` para clientes sin membresía. Permite hasta `1` hora por kart y aplica `0%` (`0.0`) de descuento. |
| `RepositorioClientes` | Interfaz *(paquete)* | Contrato interno de persistencia y consulta de clientes (`guardar`, `buscar`, `existe`, `obtenerTodos`) para desacoplar el almacenamiento y facilitar dobles de prueba. |
| `RepositorioClientesMemoria` | Clase | Implementación en memoria de `RepositorioClientes` (con constructor de acceso de paquete). Almacena clientes en un `ArrayList`, normaliza IDs al buscar y devuelve copias defensivas. |
| `RegistroUsuarios` | Clase | Gestiona el alta y consulta de clientes (`registrar`, `buscarPorId`, `listarClientes`). Valida datos no nulos/vacíos y evita duplicados. Usa `RepositorioClientesMemoria` por defecto o un `RepositorioClientes` inyectado en pruebas. |

### Paquete `rentas`
Gestiona la creación, cálculo de costos, finalización y comprobantes de las rentas (`package-info.java`).

| Clase | Tipo | Descripción |
| --- | --- | --- |
| `DetalleRenta` | Clase | Representa un kart específico y su cantidad de horas dentro de una renta. Su constructor es de acceso de paquete para garantizar la composición con `Renta` y calcula el subtotal individual (`tarifa * horas`). |
| `Renta` | Clase | Representa una renta activa o finalizada compuesta por uno o más `DetalleRenta` (constructor de paquete). Calcula subtotal, descuento (delegando a `Cliente`) y total, además de liberar todos sus karts al ejecutarse `finalizar()`. |
| `GestorRentas` | Clase | Orquesta el ciclo de vida de las rentas (`crearRenta`, `finalizarRenta`, `getTotalRentas`, `listarRentas`). Valida cliente, cantidad de karts (1 a 3), horas permitidas, unicidad de números y disponibilidad antes de ocupar karts o incrementar el contador histórico. |
| `Recibo` | Clase | Genera la representación textual formateada (`Locale.US`) del comprobante de una `Renta`, incluyendo número de renta, estado, cliente, desglose por kart, subtotal, descuento y total a pagar. |

---

## Firmas públicas acordadas en la Sesión 1

### Paquete `usuarios`

| Clase / Interfaz | Visibilidad | Firmas |
| --- | --- | --- |
| `Cliente` | Pública | `String getId()`, `String getNombre()`, `int getMaxHoras()`, `double getPorcentajeDescuento()`, `double calcularDescuento(double subtotal)` |
| `Usuario` | Pública y abstracta | Constructor protegido `Usuario(String id, String nombre)`, `String getId()`, `String getNombre()`, `double calcularDescuento(double subtotal)`, `abstract int getMaxHoras()`, `abstract double getPorcentajeDescuento()` |
| `Socio` | Pública | Constructor `Socio(String id, String nombre)`; implementa 2 horas máximas y 10 % de descuento |
| `Visitante` | Pública | Constructor `Visitante(String id, String nombre)`; implementa 1 hora máxima y 0 % de descuento |
| `RegistroUsuarios` | Pública | Constructores `RegistroUsuarios()` y `RegistroUsuarios(RepositorioClientes repositorio)`, `void registrar(Cliente cliente)`, `Cliente buscarPorId(String id)`, `List<Cliente> listarClientes()` |
| `RepositorioClientes` | Paquete | `void guardar(Cliente cliente)`, `Cliente buscar(String id)`, `boolean existe(String id)`, `List<Cliente> obtenerTodos()` |
| `RepositorioClientesMemoria` | Paquete | Implementa `RepositorioClientes` en memoria y devuelve copias defensivas en `obtenerTodos()` |

### Paquete `karts`

| Clase / Interfaz | Visibilidad | Firmas |
| --- | --- | --- |
| `KartRentable` | Pública | `int getNumero()`, `String getTipo()`, `double getTarifaPorHora()`, `String getEstado()`, `boolean estaLibre()`, `void ocupar()`, `void liberar()` |
| `Kart` | Pública y abstracta | Constructor protegido `Kart(int numero)`, `int getNumero()`, `boolean estaLibre()`, `String getEstado()`, `void ocupar()`, `void liberar()`, `abstract String getTipo()`, `abstract double getTarifaPorHora()` |
| `KartInfantil` | Pública | Constructor `KartInfantil(int numero)`; tipo `"Infantil"` y tarifa `200.0` |
| `KartAdulto` | Pública | Constructor `KartAdulto(int numero)`; tipo `"Adulto"` y tarifa `300.0` |
| `KartDoble` | Pública | Constructor `KartDoble(int numero)`; tipo `"Doble"` y tarifa `400.0` |
| `FlotaKarts` | Pública | Constructor `FlotaKarts()`, `void agregarKart(KartRentable kart)`, `KartRentable buscarPorNumero(int numero)`, `List<KartRentable> listarTodos()`, `List<KartRentable> listarDisponibles()` |

### Paquete `rentas`

| Clase | Visibilidad | Firmas |
| --- | --- | --- |
| `DetalleRenta` | Pública | Constructor de paquete `DetalleRenta(KartRentable kart, int horas)`, `KartRentable getKart()`, `int getHoras()`, `double calcularSubtotal()` |
| `Renta` | Pública | Constructor de paquete `Renta(int numeroRenta, Cliente cliente, Map<KartRentable, Integer> kartsConHoras)`, `int getNumeroRenta()`, `Cliente getCliente()`, `List<DetalleRenta> getDetalles()`, `boolean estaActiva()`, `double calcularSubtotal()`, `double calcularDescuento()`, `double calcularTotal()`, `void finalizar()` |
| `GestorRentas` | Pública | Constructor `GestorRentas()`, `Renta crearRenta(Cliente cliente, Map<KartRentable, Integer> kartsConHoras)`, `void finalizarRenta(int numeroRenta)`, `int getTotalRentas()`, `List<Renta> listarRentas()` |
| `Recibo` | Pública | `String generar(Renta renta)` |

## Tabla de relaciones

| Origen | Destino | Tipo de relación | Justificación |
| --- | --- | --- | --- |
| `Socio` | `Usuario` | Herencia | Reutiliza identidad y validaciones comunes, y define 2 horas máximas y 10 % de descuento. |
| `Visitante` | `Usuario` | Herencia | Reutiliza identidad y validaciones comunes, y define 1 hora máxima sin descuento. |
| `KartInfantil` | `Kart` | Herencia | Hereda número y control de estado; define tipo `"Infantil"` y tarifa de `$200` por hora. |
| `KartAdulto` | `Kart` | Herencia | Hereda número y control de estado; define tipo `"Adulto"` y tarifa de `$300` por hora. |
| `KartDoble` | `Kart` | Herencia | Hereda número y control de estado; define tipo `"Doble"` y tarifa de `$400` por hora. |
| `Usuario` | `Cliente` | Interfaz | Implementa el contrato público usado por los demás paquetes. |
| `RepositorioClientesMemoria` | `RepositorioClientes` | Interfaz | Implementa el almacenamiento interno y permite sustituirlo por dobles de prueba. |
| `Kart` | `KartRentable` | Interfaz | Expone las operaciones necesarias para consultar y cambiar el estado de un kart. |
| `Renta` | `DetalleRenta` | Composición | Los detalles se crean dentro de la renta y forman parte de su estructura. |
| `RepositorioClientesMemoria` | `Cliente` | Agregación | Almacena clientes sin ser propietaria de su ciclo de vida independiente. |
| `FlotaKarts` | `KartRentable` | Agregación | Agrupa karts disponibles sin ser dueña de su ciclo de vida. |
| `GestorRentas` | `Renta` | Agregación | Conserva el historial de rentas creadas. |
| `RegistroUsuarios` | `RepositorioClientes` | Asociación | Mantiene una referencia al repositorio para persistir y consultar clientes. |
| `Renta` | `Cliente` | Asociación | Conserva la referencia del cliente para calcular límites y descuentos. |
| `DetalleRenta` | `KartRentable` | Asociación | Cada detalle referencia el kart asignado y sus horas. |
| `RegistroUsuarios` | `Cliente` | Dependencia | Recibe y devuelve objetos `Cliente` en sus operaciones. |
| `GestorRentas` | `Cliente` | Dependencia | Recibe el cliente al crear una renta para validar límites y calcular descuentos. |
| `GestorRentas` | `KartRentable` | Dependencia | Recibe los karts solicitados para validar disponibilidad y duplicados. |
| `Recibo` | `Renta` | Dependencia | Recibe temporalmente una renta para construir el comprobante. |
| Paquete `rentas` | Paquete `usuarios` | Dependencia | Utiliza únicamente el contrato público `Cliente`. |
| Paquete `rentas` | Paquete `karts` | Dependencia | Utiliza únicamente el contrato público `KartRentable`. |

---

## Descripción de clases de prueba (`src/test/java`)

La suite cuenta con **7 clases de prueba** y **41 pruebas unitarias** en JUnit 4:

| Clase de prueba | Paquete | Pruebas | Cobertura principal |
| --- | --- | ---: | --- |
| `KartTest` | `karts` | 6 | Tarifas y tipos de los tres karts, rechazo de números `<= 0`, ocupación/liberación válidas y rechazo de transiciones inválidas (`IllegalStateException`). |
| `FlotaKartsTest` | `karts` | 7 | Alta y búsqueda por número, rechazo de duplicados y parámetros inválidos, copias defensivas, filtrado de disponibles y polimorfismo mediante `KartRentableDoble`. |
| `UsuarioTest` | `usuarios` | 4 | Límites de horas y descuentos para `Socio` y `Visitante`, y rechazo de subtotales negativos e IDs/nombres vacíos. |
| `RegistroUsuariosTest` | `usuarios` | 6 | Alta, búsqueda, rechazo de duplicados, copias defensivas y validación de parámetros usando `RepositorioClientesDoble`, además de integración con `RepositorioClientesMemoria` por defecto. |
| `RepositorioClientesMemoriaTest` | `usuarios` | 4 | Guardado, búsqueda y verificación de existencia con normalización de espacios, manejo de IDs nulos/vacíos, rechazo de cliente nulo y copia defensiva en `obtenerTodos()`. |
| `GestorRentasTest` | `rentas` | 10 | Creación de rentas para socio, visitante, múltiples karts y `ClienteDoble`; rechazo de karts ocupados y parámetros inválidos; finalización válida, inválida o repetida; y copia defensiva del historial. |
| `ReciboTest` | `rentas` | 4 | Formato de recibos para socio (10% de descuento), visitante (0% de descuento), rentas finalizadas y rechazo de renta nula. |

---

## Comandos útiles

### Ejecutar la aplicación de consola
```bash
mvn compile
java -cp target/classes app.Main
```
Para ejecutar directamente la demostración automática sin menú interactivo:
```bash
java -cp target/classes app.Main --demo
```

### Ejecutar todas las pruebas
```bash
mvn clean test
```

### Generar documentación Javadoc
```bash
javadoc -d target/site/apidocs -sourcepath src/main/java -subpackages app:karts:rentas:usuarios -encoding UTF-8 -charset UTF-8 -Xdoclint:all
```
La documentación generada se guarda en `target/site/apidocs/index.html`.
