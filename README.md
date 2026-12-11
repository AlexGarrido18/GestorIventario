### [Inventory Manager](https://github.com/AlexGarrido18/GestorIventario)
Aplicación de consola en Java para gestionar el inventario de productos de una tienda. Permite registrar productos, consultar sus datos, modificar existencias y mostrar la información completa del inventario.

Proyecto de aprendizaje, hecho por mi cuenta para practicar Java.

## Funcionalidades

- **Registrar productos:** añade productos con nombre y cantidad, con validación de los datos introducidos.
- **Consultar datos:** muestra el inventario completo o busca un producto concreto por nombre.
- **Modificar existencias:** actualiza la cantidad de un producto existente.
- **Información del inventario:** muestra las existencias totales.
- **Gestión de errores:** excepciones propias (`ProductoNoEncontrado`, `InformacionNoValida`, `OpcionNoValida`, `ErrorContinuar`).

El programa arranca con tres productos de ejemplo (tornillos, juntas y martillos) para poder probar las opciones desde el primer momento.

## Cómo ejecutarlo

Necesitas tener instalado el JDK de Java.

```bash
javac *.java
java gestorIventario
```

## Tecnologías

- Java
- `ArrayList` para guardar los productos
- `Scanner` para la entrada por consola
- Excepciones personalizadas

## Qué he aprendido con este proyecto

- Comparar textos con `equals()` y `equalsIgnoreCase()`.
- Diferenciar variables estáticas y de instancia.
- Recorrer una colección de objetos con `ArrayList`.
- Gestionar la entrada del usuario con `Scanner`.
- Crear y usar excepciones propias.
- Organizar el código en una clase de datos (`Objeto`) y una clase principal con el menú.

## Estado

Proyecto de aprendizaje en curso. La idea es seguir mejorándolo a medida que avance en el curso de DAW.
