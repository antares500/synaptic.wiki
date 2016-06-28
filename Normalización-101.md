Así que estoy creando este post después de [esta cuestión](https://github.com/cazala/synaptic/issues/72), donde un usuario preguntó acerca de cómo alimentar datos a una red neuronal, y me pareció útil para otras personas, así como un buen ejemplo de la normalización de datos.

El conjunto de ejemplo de entrenamiento fue el siguiente:

```js
[
  {name:'workout', duration:'120', enjoy: true, time:1455063275, tags:['gym', 'weights']},
  {name:'lunch', duration:'45', enjoy: false, time:1455063275, tags:['salad', 'wine']},
  {name:'sleep', duration:'420', enjoy: true, time:1455063275, tags:['bed', 'romance']}
]
```

Para que una red neuronal pueda trabajar necesita como alimentación un conjunto de entrenamiento, que consiste en entradas y sus salidas deseadas. En este caso, eso sería como:

```
("Entrenamiento",  120, ['gimnasia', 'pesas']) => 'es agradable'
("Almuerzo",  45, ['ensalada', 'vino']) => 'no es agradable'
("Dormir",  420, ['cama', 'romance']) => 'es agradable'
```

Pero las redes neuronales no saben qué son "entrenamiento" o 45 o ['ensalada','vino']. Ellos sólo entienden una sola entrada, que contiene sólo valores entre 0 y 1, y tiene que tener un tamaño fijo, por lo que todas las entradas tienen la misma longitud. Por lo que necesita para normalizar los datos de entrada / salida.

La entrada "nombre" puede normalizarse en categorías. Digamos que usted tiene 3 categorías: "almuerzo" y "dormir" "entrenamiento", cada uno se puede representar con un bit bandera (nota, esto se llama comúnmente binarización). Así que podemos utilizar 3 bits:

```
'Entrenamiento' => 0, 0, 1
'Almuerzo' => 0, 1, 0
'Dormir' => 1, 0, 0
```

Entonces, la «duración» puede ser normalizado a un valor entre 0 y 1 la creación de un valor máximo, y dividiendo por ella. Así que digamos que su duración máxima es de 1000, a continuación, sus entradas se vería así:

```
120 => 0,12
45 => 0.045
420 => 0,42
```

Para las categorías de las "etiquetas" que puede utilizar categorías de nuevo, pero combinado. Así que vamos a decir que usted tiene 6 categorías:

```
gimnasio => 0,0,0,0,0,1
pesos => 0,0,0,0,1,0
ensalada => 0,0,0,1,0,0
vino => 0,0,1,0,0,0
cama => 0,1,0,0,0,0
romance => 1,0,0,0,0,0
```

A continuación, sus entradas se vería así:

```
[ 'Gimnasia', 'pesos'] => 0,0,0,0,1,1
[ 'Ensalada', 'vino'] => 0,0,1,1,0,0
[ 'Cama', 'romance'] => 1,1,0,0,0,0
```

Y finalmente, 'agradable' es la más fácil, ya que es un booleano, que se puede escribir como:

```
true => 1
false => 0
```

Poniendo todo esto junto a su conjunto de entrenamiento sería como:

```
( 'Entrenamiento', 120, ['gimnasia', 'pesos']) => 0,0,1 + 0,12, + 0,0,0,0,1,1 => [0,0,1,0.12,0,0,0,0,1,1]
( 'Almuerzo', 45, ['ensalada', 'vino']) => 0,1,0 + 0,045, 0,0,1,1,0,0 + => [0,1,0,0.045,0,0,1,1,0,0]
( 'Dormir', 420, ['cama', 'romance']) => 1,0,0 + 0,42 + 1,1,0,0,0,0 => [1,0,0,0.42,1,1,0,0,0,0]
```

Y sus salidas:

```
true => 1 => [1]
false => 0 => [0]
true => 1 => [1]
```

Ahora, tiene que traducir esto a synaptic. Se necesita una red con 10 neuronas en la capa de entrada y 1 en la capa de salida (ya que es el tamaño de sus entradas y salidas). Se puede elegir entre diferentes Arquitecturas. Si la secuencia de los elementos enumerados para el entrenamiento, necesita usar una red neuronal con memoria de contexto, como LSTM. Si la secuencia no es importante, entonces se deberían poner utiliza un Perceptrón, ya que desconocen el contexto.

Lo que quiero decir es como, si esto:

```
("Entrenamiento", 120, ['gimnasia', 'pesos']) => true
("Almuerzo", de 45 años, ['ensalada', 'vino']) => false
("Dormir", 420, ['cama', 'romance']) => true
```

Debe o no debe ser el mismo que esto:

```
( 'Almuerzo', 45, ['ensalada', 'vino']) => false
( 'Entrenamiento', 120, ['gimnasia', 'pesos']) => true
( 'Dormir', 420, ['cama', 'romance']) => true
```

Si, digamos, hemos almorzando antes de hacer ejercicio cambiaría que la salida del sistema del sueño, entonces es necesario utilizar una red que recuerde las activaciones anteriores (LSTM).

Sin embargo, para que sea sencillo, digamos que el orden del conjunto no importa, y utilizar un Perceptrón.

```js
var myNet = new Architect.Perceptron(10, 7, 1);
```

La creé con 10 entradas, 7 neuronas ocultas, y 1 neurona de salida. El número de neuronas ocultas no se puede adivinar sin rodeos por lo general se utiliza un número de entradas entre el número de salidas.

Ahora, alimento el entrenador de la red con el conjunto de entrenamiento:

```js
var trainingSet = [
  {
    input: [0,0,1,0.12,0,0,0,0,1,1]
    output: [1]
  },
  {
    input:  [0,1,0,0.045,0,0,1,1,0,0] 
    output: [0]
  },
  {
    input:  [1,0,0,0.42,1,1,0,0,0,0]
    output: [1]
  }
]

var trainingOptions = {
  rate: .1,
  iterations: 20000,
  error: .005,
}

myNet.trainer.train(trainingSet, trainingOptions);
```

Las opciones de entrenamiento deben ajustarse de acuerdo a cada caso especial, se puede leer más acerca de las opciones del entrenador en la [Página de la documentación del entrenador](https://github.com/cazala/synaptic/wiki/Trainer)
