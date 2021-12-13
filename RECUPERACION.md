# Bienvenido a la RECUPERACION Wiki!

### El proyecto aqui presente muestra un Sistema de Registro de Trabajadores, en donde utilizamos las Clases de Persona y Trabajador respectivamente.


````
package Trabajadores;

public class Persona {
    private String nombre;
    private String apellidoPaterno;
    private String apellidoMaterno;
    private int edad;
    private String genero;
    


````

### Clase Trabajador:



````
package Trabajadores;

public class Trabajador extends Persona{
        private int id;
        private double sueldo;
        private String puesto;
        
        /**
         * Metodo para mostrar información del trabajador.
         */
        @Override
        public String toString(){
                //nombre, apellidoPaterno,  apellidoMaterno, edad,  genero, id,  sueldo,  puesto
        return getId()+"\t"+getNombre()+" "+getApellidoPaterno()+" "+getApellidoMaterno()+" ("+getEdad()+") "+getGenero()+"  $"+getSueldo()+" ["+getPuesto()+"]";
        }
}
````


### Con estas clases tendremos la informacion de los  Trabajadores para nuestro Arbol Binario, ademas podemos observar como la clase Trabajador hace herencia a la clase Persona para poder tener sus atributos. 
### En el Caso de Persona tenemos los datos de los Trabajadores, como seria el nombre, sus apellidos, la edad y su genero, esto porque cada Persona tiene dichos datos
### En la Clase Trabajador tenemos datos que requiere una Organizacion o empresa, como seria el ID, el Sueldo o el Puesto, pero al mismo tiempo tendra todos los atributos anteriormente mencionados de Persona. Al final se muestra el metodo para Mostrar la informacion del Trabajador, esto con el Override que es la parte donde se aplica la herencia y por eso se regresa el nombre, apellidos, edad y genero pese a que no se encuentran en la Clase de Trabajador



