# El Proyecto contiene un menu de opciones de altas, bajas, consultas y modificacion de Trabajadores con Arboles Binarios
### En nuestro main llamado Test empezaremos a realizar el menu abriendo un Try Catch, para poder agregar nuestro Switch de cada "case".
### Presentamos el Case 1

`    
public static void main(String[] args) throws NumberFormatException, IOException {
        try{
        BufferedReader br = new BufferedReader(
            new InputStreamReader(System.in));
            ArrayList <Integer> idLista = new ArrayList<Integer>();

        ArbolBinario nuevoArbol = new ArbolBinario();
        nuevoArbol.agregarNodo(new Trabajador("Ricardo", "Viñeyra", "Rodriguez", 24, "Masculino", 5,1100, "Empleado"));
        nuevoArbol.agregarNodo(new Trabajador("Fabiola", "Viñeyra", "Rodriguez", 26, "Femenino", 3,1500, "Empleado"));
        nuevoArbol.agregarNodo(new Trabajador("Alejandro", "Viñeyra", "Rodriguez", 24, "Masculino", 8,1100, "Empleado"));
        nuevoArbol.agregarNodo(new Trabajador("Andres", "Viñeyra", "Rodriguez", 20, "Masculino", 4,1100, "Empleado"));
        nuevoArbol.agregarNodo(new Trabajador("Ariana", "Viñeyra", "Rodriguez", 27, "Femenino", 1,1100, "Empleado"));
        nuevoArbol.agregarNodo(new Trabajador("Antonio", "Viñeyra", "Gonzalez", 45, "Masculino", 9,1100, "Empleado"));
        nuevoArbol.agregarNodo(new Trabajador("Eduardo", "Rodriguez", "Quintero", 78, "Masculino", 6,1100, "Empleado"));
        boolean control = true;
        do {
          menu();
        int opcion = Integer.parseInt(br.readLine());

        switch (opcion) {
            case 1:
                System.out.println("Ingrese la manera en que desea ver la lista de Trabajadores.\n 1)RID\n 2)IRD\n 3)IDR\n");
                int opcion2 = Integer.parseInt(br.readLine());
                switch (opcion2) {
                    case 1:
                    nuevoArbol.preOrden(nuevoArbol.raizArbol());
                        break;
                    case 2:
                    nuevoArbol.inOrden(nuevoArbol.raizArbol());
                    break;
                    case 3:
                    nuevoArbol.postOrden(nuevoArbol.raizArbol());
                    break;
                    default:
                    System.out.println("Ingrese una opcion valida");
                    break;
                }
                control = true;
                break;`

### En este case se puede observar como dentro del mismo switch se abre uno nuevo para las opciones en queq se quiere consultar a los Trabajadores, esto se refiere a el Orden en el que van, esto se realiza en una clase a parte donde especificamos los dierentes tipos de Ordenes para mandarlos a llamar, en nuestro caso se realizo en la Clase de Arbol Binario, como se muestra a continuacion.

`
public static Nodo nuevoArbol(Nodo ramaIzdo, Object valor, Nodo ramaDcho) {
        return new Nodo(ramaIzdo, (Trabajador) valor, ramaDcho);
    }
   
    public void inOrden(Nodo r){
        if (r!= null){
            inOrden(r.izq);
            System.out.println("Dato: "+ r.dato.toString());
            inOrden(r.der);
        }
    }

    public void preOrden (Nodo r){
        if((Nodo)r!= null){
            System.out.println("Dato: "+r.dato.toString());
            preOrden(r.izq);
            preOrden(r.der);
        }
    }

    public void postOrden(Nodo r){
        if(r!= null){
            postOrden(r.izq);
            postOrden(r.der);
            System.out.println("Dato: "+r.dato.toString());
        }
    }
`

Aqui se puede observar el "inOrden" "preOrden" y "postOrden" que son las formas en ques e puede consultar la lista de los Trabajadores para el Case 1

### Case 2:
### Este nos va a servir para poder modificar la informacion de los Trabajadores dentro de nuestra Lista y lo encontramos en el codigo de la siguiente manera.

`
case 2:
                System.out.println("¿Que trabajador desea modificar?");
                int datoBusqueda = Integer.parseInt(br.readLine());
                Trabajador m = null;
                if(nuevoArbol.busqueda(datoBusqueda) != null) m = nuevoArbol.busqueda(datoBusqueda).valorNodo();

                if (m != null){
                    System.out.println("¿Que campo desea modificar?");
                    System.out.println("1.- Nombre\n 2. Apellido Paterno\n 3.- Apellido Materno\n 4.- Edad\n 5.- Genero\n 6.- Sueldo\n 7.- Puesto\n");
                    opcion = Integer.parseInt(br.readLine());
                    String newDato = "";
                    int newEdad = 0;
                    Double newSueldo = 0.0;

                    System.out.println("Introduce el nuevo dato.");

                    if (opcion == 1||opcion == 2||opcion == 3 || opcion == 5|| opcion == 7) newDato = (br.readLine());
                    else if (opcion == 4) newEdad = Integer.parseInt(br.readLine());
                    else if (opcion == 6) newSueldo = Double.parseDouble(br.readLine());

                    switch (opcion)
                    {
                        case 1: m.setNombre(newDato); break;
                        case 2: m.setApellidoPaterno(newDato); break;
                        case 3: m.setApellidoMaterno(newDato); break;
                        case 4: m.setEdad(newEdad); break;
                        case 5: m.setGenero(newDato); break;
                        case 6: m.setSueldo(newSueldo); break;
                        case 7: m.setPuesto(newDato); break;
                    }
                }
                System.out.println("----------------");
                break;`

### En este caso abrimos un If para realizar la busqueda en la lista de trabajadores y se le pregunta al usuario que trabajador desea eliminar, dependiendo de la respuesta servira nuestra funcion If, como se muestra, en el caso de que sea diferente de null (m != null) se agrega un nuevo If donde preguntamos cuales son los campos que desea modificar y aparecen nuevas opciones que el  usuario puede escoger para editar el campo de su eleccion. Por ultimo mas abajo si los trabajadores son modificados se actualiza la lista con las opciones que el usuario escogio, pero para visualizarlas se regresa al menu de opciones donde ya se puede consultar a los Trabajadores

### Case 3:

### En el caso 3 solo debemos agregar un Trabajador nuevo, para lo cual nos pediran la informacion requerida y el usuario debera de escibir lo que se le pida.

`case 3:
                
System.out.println("Ingrese el nombre del Trabajador: ");
                
String nombre = (br.readLine());
                
System.out.println("Ingrese el apellido paterno:");
                
String apellidoPaterno = (br.readLine());
                
System.out.println("Ingrese el apellido materno:");
                
String apellidoMaterno = (br.readLine());
                
System.out.println("Ingrese su edad actual:");
                
int edad = Integer.parseInt(br.readLine());
                
System.out.println("Masculino o Femenino:");
                
String genero = (br.readLine());
                
System.out.println("Sueldo:");
                
double sueldo = Double.parseDouble(br.readLine());
                
System.out.println("Puesto:");
                
String puesto = (br.readLine());`

### Como se puede observar en el codigo, el detalle es que debemos generar nuestro ID de manera automatica, y al generar un nuevo Trabajador debemos contemplarlo en el Arbol, por lo que debemos crear el metodo para agregarlo al Arbol y al mismo tiempo generar un ID Random con la variable Random como se muestra a continuacion.

`Random x = new Random();
                int id = 1000 + x.nextInt(8999);
                while(idLista.contains(id)) id = 1000 + x.nextInt(8999);

                nuevoArbol.agregarNodo(new Trabajador(nombre, apellidoPaterno, apellidoMaterno, edad, genero, id, sueldo, puesto));
                break;

`