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
    
    public Persona(String nombre, String apellidoPaterno, String apellidoMaterno, int edad, String genero) {
        this.nombre = nombre;
        this.apellidoPaterno = apellidoPaterno;
        this.apellidoMaterno = apellidoMaterno;
        this.edad = edad;
        this.genero = genero;
    }
    
    public Persona(){
        this.nombre = "";
        this.apellidoPaterno = "";
        this.apellidoMaterno = "";
        this.edad = 0;
        this.genero = "";
    }
}

````

### Clase Trabajador:



````
package Trabajadores;

public class Trabajador extends Persona{
        private int id;
        private double sueldo;
        private String puesto;
        
        public Trabajador(String nombre, String apellidoPaterno, String apellidoMaterno, int edad, String genero,
                int id, double sueldo, String puesto) {
            super(nombre, apellidoPaterno, apellidoMaterno, edad, genero);
            this.id = id;
            this.sueldo = sueldo;
            this.puesto = puesto;
        }

        
        public Trabajador(){
            this.id = 0;
            this.sueldo = 0;
            this.puesto = "";
        }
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



