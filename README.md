# Diseno Logico De Bases De Datos
El video comienza mostrando los objetivos de este y mostrando un enunciado junto a un diagrama entidad relacion que muestra el mismo enunciado de otra manera

lo que se pretende con el diseño logico de bases de datos es proponer una solucion a un problema, en este caso al problema planteado en el video, para resolver el problema del video se utiliza el "modelo relacional" que se plantea como un modelo intuitivo debido a su forma de manejo que es mediante tablas

si el diagrama entidad relacion es correcto se puede proceder con las reglas para poder crear un esquema logico (es decir las tablas) correcto
## Las reglas siendo las siguientes:
- Cada entidad del esquema conceptual es una tabla del esquema logico
- Las relaciones n:n (muchos a muchos) se modelan como una tabla nueva
- las relaciones 1:n (uno a muchos) se incluyen en la tabla de cardinalidad. n
- se definen:
    - Clave Principal: Atributos clave en la tabla actual
    - Clave Ajena: Atributos en las tablas de **relacion** (con dos o mas atributos clave) que con clave en alguna tabla de **entidad** (tablas con un unico atributo como clave)
# Diseño Logico
despues de planteadas estas normas se empieza a realizar el diseño logico en base al problema planteado:
- se plantea que cada entidad de el problema (PLATO, CATEGORIA e INGREDIENTE) seran una tabla individual del esquema logico y se plantea que la clave primaria de cada uno (o su clave unica) es el nombre (osea, CP = Nombre)
- Al realizar una relacion muchos a muchos (en este caso entre plato e ingrediente) se crea una nueva tabla que utiliza como atributos las claves primarias de cada entidad utilizada para la relacion (nombre_plato y nombre_ingrediete en este caso) y despues se convierten en claves ajenas que apuntan a la entidad que quieren utilizar
- Al realizar una relacion uno a muchos (en este caso entre plato y categoria) se incluye como clave ajena el atributo que se quiera utilizar en la tabla de cardinalida n (en este caso plato)
# Conclusiones
- El diseño logico nos brinda la informacion necesaria para realizar las tablas del problema que teniamos planteado desde un inicio
- las tablas **deben** concordar con la semantica del problema que se plantee
- el diseño logico es el primer paso a realizar a la hora de empezar a plantear una base de datos
  
