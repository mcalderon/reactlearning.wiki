# Que es React
 
ReactJS es una librería creada por Facebook para uso interno liberado en el 2013 y permite crear interfaces de usuario o UI basado en componentes.

## Características
* El flujo de datos van en un único sentido, desde el primer componente de la aplicación hasta el ultimo componente, es mas fácil de entender y debuguear.
* El virtual DOM es un algoritmo que tiene internamente y permite detectar cambios en la interfaz, tiene mayor rendimientos al aplicar los cambios únicamente donde se presentan y no tener que renderizar el HTML una y otra vez y solo se adapta al nuevo estado
* JSX es una extension que facilita el crear componentes al permitir crear etiquetas como HTML en javascript, ayuda a crear componentes mas rápido y dar mantenimiento mas eficaz
* Programación funcional y estructuras de datos inmutables

## Virtual DOM
* Representa todos los elementos de la UI en una representación en JavaScript
* Todos los componentes deben de iniciar en mayúscula y todos los elementos nativos de HTML en minúscula
* El virtual DOM utiliza un algoritmo de diferencias para calcular lo que tiene ahora con lo nuevo a venir.
* En la diferenciación, si detecta que el nodo es diferente sin importar si el contenido es igual, el nodo entero es reemplazado
* Los componentes pueden tener un estado

## JSX
* Extension a javascript que nos permite usar HTML

## Creación de componentes
* Separamos la UI por componentes o separación de responsabilidades
* Pueden haber componentes puros, esto es que devuelve un componente que no depende de entes externos
* Un componente se puede crear mediante una clase que extienda de React.Component, donde el único método obligatorio es el método `render`. Cuando en la clase usamos el constructor, este recibe por parámetro los props los cuales deben ser enviados al padre por medio del `super`.
* Un componente también puede ser creado mediante una clase que extienda de React.PureComponent, el cual da la ventaja de rendimiento ya que valida si el estado y los props han cambiado y de usarse seria mejor en el nodo hoja en el árbol de elementos, ya que si dentro tiene un componente creado con Component cabe la posibilidad que este no sea actualizado

## Ciclo de vida del componente

**Montado**
* constructor -> recibe los props y define el estado
* componentWillMount -> no hay DOM inicializado aun, no se deben hacer peticiones async
* render -> se dibuja el DOM
* componentDidMount -> ya el DOM esta montado, se pueden hacer peticiones async

**Actualización**
* componentWillReceiveProps -> recibe los próximos props
* shouldComponentUpdate -> recibe los próximos props y state, devuelve boolean si el componente debe actualizar
* componentWillUpdate -> recibe los próximos props y state
* render -> actualiza el componente
* componentDidUpdate -> recibe el estado anterior

**Desmontado**
* componentWillUnmount -> se ejecuta antes de que el elemento se borre de la UI puede usarse para limpiar eventos o elementos