# Bienvenido a la RECUPERACION Wiki!

### El proyecto aqui presente muestra un Sistema de Registro de Trabajadores, en donde utilizamos las Clases de Persona y Trabajador respectivamente.
`package Trabajadores;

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
    
    public String getNombre() {
        return nombre;
    }

    public void setNombre(String nombre) {
        this.nombre = nombre;
    }

    public String getApellidoPaterno() {
        return apellidoPaterno;
    }

    public void setApellidoPaterno(String apellidoPaterno) {
        this.apellidoPaterno = apellidoPaterno;
    }

    public String getApellidoMaterno() {
        return apellidoMaterno;
    }

    public void setApellidoMaterno(String apellidoMaterno) {
        this.apellidoMaterno = apellidoMaterno;
    }

    public int getEdad() {
        return edad;
    }

    public void setEdad(int edad) {
        this.edad = edad;
    }

    public String getGenero() {
        return genero;
    }

    public void setGenero(String genero) {
        this.genero = genero;
    }

    
}`

Clase Trabajador:

`package Trabajadores;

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
        // public Trabajador(Trabajador t){
        //         super( t.getNombre(),t.getApellidoPaterno() , t.getApellidoMaterno(),t.getEdad() ,t.getGenero());
        //         this.id= t.getId();
        //         this.sueldo = t.getSueldo();
        //         this.puesto= t.getPuesto();
        // }
        public int getId() {
                return id;
        }

        public void setId(int id) {
                this.id = id;
        }

        public double getSueldo() {
                return sueldo;
        }

        public void setSueldo(double sueldo) {
                this.sueldo = sueldo;
        }

        public String getPuesto() {
                return puesto;
        }

        public void setPuesto(String puesto) {
                this.puesto = puesto;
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
`




