# Ejercicios de Arrays en Java

Proyecto de consola de **nivel inicial** para practicar la creación, consulta, modificación y recorrido de arrays en Java.

## Estructura del proyecto

```text
array-java/
├── .gitignore
├── README.md
└── src/
    └── ejercicios/
        └── EjerciciosArrays.java
```

El código que debes completar está en [EjerciciosArrays.java](src/ejercicios/EjerciciosArrays.java), dentro de los métodos `exercise1()` y `exercise2()` (busca los comentarios `// TODO`). Recuerda escribir los nombres de variables y métodos en inglés.

## Cómo compilar y ejecutar

Necesitas un **JDK 8 o posterior** con `javac` y `java` disponibles.

Desde la carpeta `array-java`, crea la carpeta de salida la primera vez (`mkdir out`) y luego compila y ejecuta:

```shell
javac -encoding UTF-8 -d out -sourcepath src src/ejercicios/EjerciciosArrays.java
java -cp out ejercicios.EjerciciosArrays
```

> Si usas IntelliJ IDEA o VS Code, abre esta carpeta, marca `src` como carpeta de código fuente (*Sources Root*) si el editor lo pide y pulsa **Run** en `EjerciciosArrays.main`.

## Ejercicios

### Ejercicio 1: Lista de la compra

**Qué practicas:** declarar un array de `String`, obtener su longitud con `.length`, leer y modificar posiciones por índice y recorrerlo con un bucle `for`.

**Pasos:**
1. Crea un array de `String` llamado `shoppingList` con 4 productos (por ejemplo: `"Leche"`, `"Pan"`, `"Huevos"`, `"Manzanas"`).
2. Muestra cuántos productos hay usando `shoppingList.length`.
3. Muestra el primer producto (índice `0`) y el último (índice `shoppingList.length - 1`).
4. Cambia el segundo producto (`"Pan"`, índice `1`) por `"Pan integral"`.
5. Recorre el array con un bucle `for` (usando `index`) y muestra cada producto numerado empezando en `1`.

**Salida esperada:**

```text
=== Ejercicio 1: Lista de la compra ===
Total de productos: 4
Primero: Leche
Último: Manzanas
1. Leche
2. Pan integral
3. Huevos
4. Manzanas
```

### Ejercicio 2: Temperaturas de la semana

**Qué practicas:** recorrer un array de `double`, acumular valores en una variable suma, calcular una media y contar elementos que cumplen una condición.

**Pasos:**
A partir del array `double[] temperatures = {18.5, 21.0, 19.5, 22.0, 20.0};` ya creado en el archivo:
1. Recorre el array con un bucle (`for` o `for-each`) y suma todas las temperaturas en una variable `double sum = 0;`.
2. Calcula la media en `average` dividiendo `sum / temperatures.length`.
3. Cuenta en `warmDays` cuántos días la temperatura fue de `20.0` grados o más (`temperature >= 20.0`).
4. Muestra la suma, la media y el número de días por consola.

**Salida esperada:**

```text
=== Ejercicio 2: Temperaturas de la semana ===
Suma total: 101.0
Temperatura media: 20.2
Días con 20.0 grados o más: 3
```

## Pistas y errores frecuentes

- **Los índices empiezan en `0`:** en un array de 4 elementos, las posiciones válidas son `0`, `1`, `2` y `3`. Usar `shoppingList[shoppingList.length]` provoca un error `ArrayIndexOutOfBoundsException`.
- **Segundo elemento:** el segundo elemento siempre está en el índice `1`, no en el `2`.
- **Numeración para mostrar al usuario:** si tu variable `index` empieza en `0`, usa `(index + 1)` entre paréntesis para imprimir `1.`, `2.`, etc.
