# Fundamentos de la programación orientada a objetos
## conceptos básicos.
**La programación orientada a objetos (POO) es un paradigma de programación en el cual se abstraen objetos del mundo real y se simula el comportamiento en un programa informático existen cuatro conceptos fundamentales en los cuales se basa la programación orientada a objetos los cuales son:**
   * Abstracción 
   * Tipos de datos abstractos
   * Encapsulación
   * Herencia
   * Polimorfismo

### Abstracción
El objetivo de la programación orientada a objetos no es reproducir todos los aspectos posibles del mundo real en un concepto dado. como ejemplo se toma una clase persona dependiendo del uso que se le de a dicha clase, se trabajara en un contexto de la aplicación especifica. Solo se modelaran los elementos que sean necesarios para esa aplicación. algunas
características que no sean necesarias deberán ser omitidas.

### Tipos de datos abstractos.
Los tipos de datos abstractos se crearon porque en el mundo real los datos no se componen de un conjunto de variables independientes. Se definen tres variables dos cadenas y un entero como una unidad y trabajar
cómodamente con esta unidad para contener el estado de una persona se
presenta el siguiente ejemplo:
struct Person
{
    public String FirstName;
    public String LastName;
    public int Age;
}

### Encapsulación
Mediante la encapsulación de datos los datos se ocultan. o se encapsulan. dentro de una clase  y la clase implementa un diseño que permite que otras partes del código accedan a esos datos de forma eficiente.
C# define cinco palabras clave que permiten definir el ámbito de de cualquier miembro (variable o método) de una clase.
Los cuales son:
Los miembros marcados como public:
son visibles para todas las clases derivadas y para el código que crea los objetos de la clase.

los miembros marcados como private: solo son visibles para la clase en la cual
se definen. Los miembros privados no son accesibles desde las clases derivadas ni desde el código que crea los objetos de las clases derivadas ni desde el código que crea los objetos de la clase.

Los miembros marcados como internal: son visibles para cualquier código en el archivo binario pero no son visibles para otros archivos binarios.

Los miembros protected internal: son visibles para todo el código incluido en el mismo archivo binario y para las clases externas que se deriven de su clase.

C# permite especificar un miembro de clase sin especificar ninguna palabra de clase de ámbito. Si se declara una clase de ámbito sin especificar ninguna palabra clave de ámbito se le asigna por defecto la accesibilidad privada.

### Herencia
La herencia en programación orientada a objetos es la acción de una clase hija de poder heredar los métodos de una clase padre.

### Polimorfismo
El Polimorfismo es la capacidad que tiene un lenguaje orientado a objetos de llamar correctamente al método anulado en una función de que clase lo este llamando. Esto suele producirse cuando se almacena una colección de objetos derivados.
