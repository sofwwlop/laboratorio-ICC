# Práctica 11: Arreglos de Objetos, Matrices y Datos por Consola (`CentroDistribucion`)
**Introducción a las Ciencias de la Computación (Semestre 2027-1)**  
**Facultad de Ciencias, UNAM**

---

## Descripción de la práctica

Breve descripción de tu diseño de clases y de las pruebas implementadas.
> La practica consiste en organizar las cargas de varias rutas y sacar algunos datos como promedios, totales y la ruta que mas peso mueve
Utilice metodos para trabajar con arreglos y matrices y despues pase esa informacion a objetos para que cada ruta guardara su clave, destino y cargas. Y para poder compialrlo bien agregue un programa que recibe los datos desde la terminal y un metodo para ordenar las rutas sin cambiar el orden que tiene guardado el centro

---

## Comandos para compilar, ejecutar y documentar

Ejecuta los siguientes comandos desde la terminal ubicado en la raíz de esta carpeta:

### 1. Compilación
```bash
<javac -d bin src/*.java>
```

### 2. Ejecución de pruebas (`PruebaDistribucion`) y programa por consola (`ReporteCentro`)
```bash
<java -cp bin PruebaDistribucion>
<java -cp bin ReporteCentro>
<java -cp bin ReporteCentro Norte 12.0 15.5 14.0 18.5 15.0>
<java -cp bin ReporteCentro "Centro Sur" 39.5 39.0 47.5 42.5 47.5>
```

### 3. Generación de documentación Javadoc
*(Asegúrate de haber creado los comentarios Javadoc con `@param` y `@return` de todos los constructores y métodos que implementaste antes de ejecutar el comando.)*
```bash
<javadoc -d doc -author -version src/*.java>
```

---

## Evidencia de ejecución

Copia y pega aquí la salida completa de `PruebaDistribucion` (incluyendo tus verificaciones en `[OK]` y tu prueba personalizada) y las ejecuciones de `ReporteCentro` (sin argumentos suficientes, con `Norte` y con `Centro Sur`):

```text
## PruebaDistribucion
[
PRACTICA 11 - CENTRO DE DISTRIBUCION

PARTE 1: ANALISIS DE CARGAS
[OK] Promedio Ruta-1
[OK] Promedio Ruta-0
[OK] Promedio de null y arreglo vacio
[OK] Promedios de todas las rutas
[OK] Total del martes y miercoles
[OK] Total con dia o matriz null
[OK] Ruta con mayor carga y matriz null

PARTE 2: RUTAS Y CENTRO
[OK] Clave y destino
[OK] Consulta de peso por dia
[OK] Carga total semanal
[OK] Promedio diario
[OK] toString contiene datos
[OK] Cantidad de rutas y destino de Ruta-1
[OK] Indices fuera de rango
[OK] Busqueda por clave
[OK] Total por dia desde objetos
[OK] Ruta con mayor carga desde objetos

PARTE 4: RETO DE ORDENAMIENTO
[OK] Orden descendente sin posiciones null
[OK] El arreglo original conserva su orden

PRUEBA PERSONALIZADA
Centro: Munoz
Total del lunes: 23.0 kg
1. M-01, destino: Puebla, total carga: 82.0
2. M-02, destino: Queretaro, total carga: 56.0
[OK] Prueba personalizada con dos rutas

RESUMEN: 20 de 20 pruebas exitosas
]

## ReporteCentro
[
Uso: java -cp bin ReporteCentro <nombreCentro> <peso1> [peso2 ...]
]

## Norte
[
14.0 18.5 15.0
Centro: Norte
Dias recibidos: 5
Carga total: 75.0 kg
Promedio diario: 15.0 kg
]

Centro Sur
[
5 39.0 47.5 42.5 47.5
Centro: Centro Sur
Dias recibidos: 5
Carga total: 216.0 kg
Promedio diario: 43.2 kg
]

```

---

## Preguntas de reflexión

1. **En la Parte 1 (`AnalisisCarga`), el cálculo de promedios por ruta pudo apoyarse directamente en un método diseñado para arreglos unidimensionales (`double[]`), mientras que la suma de un día específico necesitó un ciclo explícito recorriendo ruta por ruta. Explica por qué ocurre esta diferencia según la forma en que Java representa una matriz (`double[][]`).**
   > [Porque cada fila de la matriz es un arreglo independiente y puedo mandar esa fila al metodo promedio. Para sumar un dia necesito recorrer todas las filas y tomar la misma columna de cada una]

2. **En la Parte 2.5 (`CentroDistribucion`), ¿tu implementación considera `"Ruta-0"` como algo diferente a `"ruta-0"`? Justifica qué ocurre con tu código en ese caso y qué pasaría si compararas cadenas usando `==` en lugar del método adecuado de `String`.**
   > [Si, use equals para comparar el contenido de las cadenas y por eso distingue las mayusculas de las minusculas. Si usara == estaria comparando si las dos variables apuntan al mismo objeto y no necesariamente si tienen el mismo texto]

3. **Al ejecutar `ReporteCentro` desde la terminal con los datos de `Norte` y de `Centro Sur`, ¿qué efecto tiene escribir comillas alrededor de `"Centro Sur"` sobre el arreglo `String[] args` que recibe `main`, y por qué en `ReporteCentro` basta revisar `args.length` sin necesidad de verificar `args == null`?**
   > [Las comillas hacen que Centro Sur llegue como un solo argumento dentro de args[0]. 
[Sin comillas Java lo separaria en dos argumentos. No reviso args == null porque Java siempre crea el arreglo args al iniciar main, aunque puede llegar vacio]

4. **En `RutaReparto` y `CentroDistribucion` cada objeto guarda su propia información en atributos, pero ¿consideraste necesario definir atributos o crear instancias con `new` para usar `AnalisisCarga`? Explica cómo decidiste diseñar e invocar sus métodos y por qué.**
   > [No fue necesario porque los metodos de AnalisisCarga son static y se pueden llamar usando el nombre de la clase. Asi evite crear objetos que no guardan informacion propia y reutilice el metodo promedio directamente]

---

## Comentarios adicionales sobre tu experiencia

Agrega aquí cualquier observación pertinente sobre el desarrollo de la práctica (por ejemplo: qué decisiones tomaste al diseñar tus métodos, qué partes te costaron más trabajo o dónde te atoraste).
> [Lo que mas me costo fue pasar de la matriz a los objetos y despues ordenar las rutas sin modificar el arreglo original. Para eso hice una copia con las rutas validas y aplique ordenamiento por seleccion de mayor a menor]


**4. Fue necesario crear un objeto AnalisisCarga dentro de RutaReparto o CentroDistribucion**

No fue necesario porque los metodos de AnalisisCarga son static y se pueden llamar usando el nombre de la clase. Asi evite crear objetos que no guardan informacion propia y reutilice el metodo promedio directamente

## Comentarios
Lo que mas me costo fue pasar de la matriz a los objetos y despues ordenar las rutas sin modificar el arreglo original. Para eso hice una copia con las rutas validas y aplique ordenamiento por seleccion de mayor a menor
