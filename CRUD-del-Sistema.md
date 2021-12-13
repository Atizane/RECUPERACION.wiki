# El Proyecto contiene un menu de opciones de altas, bajas, consultas y modificacion de Trabajadores con Arboles Binarios
### En nuestro main llamado Test empezaremos a realizar el menu abriendo un Try Catch, para poder agregar nuestro Switch de cada "case".
### Presentamos el Case 1

````    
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
                break;
```


### En este case se puede observar como dentro del mismo switch se abre uno nuevo para las opciones en queq se quiere consultar a los Trabajadores, esto se refiere a el Orden en el que van, esto se realiza en una clase a parte donde especificamos los dierentes tipos de Ordenes para mandarlos a llamar, en nuestro caso se realizo en la Clase de Arbol Binario, como se muestra a continuacion.



````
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
````


### Aqui se puede observar el "inOrden" "preOrden" y "postOrden" que son las formas en ques e puede consultar la lista de los Trabajadores para el Case 1, demas de que se tubo que agregar el toString, ya que en el metodo anterior utilizabamos el Arbol para numeros, pero con el toString podemos cambiar el Dato a un "String" por lo que ahora ya lo detecta como Trabajadores

### Case 2:
### Este nos va a servir para poder modificar la informacion de los Trabajadores dentro de nuestra Lista y lo encontramos en el codigo de la siguiente manera.



````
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
                break;````



### En este caso abrimos un If para realizar la busqueda en la lista de trabajadores y se le pregunta al usuario que trabajador desea eliminar, dependiendo de la respuesta servira nuestra funcion If, como se muestra, en el caso de que sea diferente de null (m != null) se agrega un nuevo If donde preguntamos cuales son los campos que desea modificar y aparecen nuevas opciones que el  usuario puede escoger para editar el campo de su eleccion. Por ultimo mas abajo si los trabajadores son modificados se actualiza la lista con las opciones que el usuario escogio, pero para visualizarlas se regresa al menu de opciones donde ya se puede consultar a los Trabajadores

### Case 3:

### En el caso 3 solo debemos agregar un Trabajador nuevo, para lo cual nos pediran la informacion requerida y el usuario debera de escibir lo que se le pida.



````case 3:
                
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
                
String puesto = (br.readLine());````



### Como se puede observar en el codigo, el detalle es que debemos generar nuestro ID de manera automatica, y al generar un nuevo Trabajador debemos contemplarlo en el Arbol, por lo que debemos crear el metodo para agregarlo al Arbol y al mismo tiempo generar un ID Random con la variable Random como se muestra a continuacion.



````Random x = new Random();
                int id = 1000 + x.nextInt(8999);
                while(idLista.contains(id)) id = 1000 + x.nextInt(8999);

                nuevoArbol.agregarNodo(new Trabajador(nombre, apellidoPaterno, apellidoMaterno, edad, genero, id, sueldo, puesto));
                break;

````



### Case 4:

### Aqui vamos a eliminar de la lista a Trabajadores, para eliminarlos debemos hacerlo mediante el ID, por lo que al inicio se solicitara el ID del Trabajador que se desee eliminar de dicha Lista
### Para esto se abre un Doble If, en el cual el primero nos ayuda a buscar al Trabajador mediante el ID que dijite el Usuario, si dijita un ID incorrecto arroja el mensaje que el Dato no fue encontrado, Y si elije cualquiera de las dos opciones, el segundo If hara la actualizacion en el arbol con el Metodo de eliminar mediante el ID. 

Metodo Eliminar en Arbol Binario:



````public void eliminar(int id){
        Nodo x = busqueda(id);
        x.dato = null;
        Nodo aux = new Nodo(this.raiz.izq, this.raiz.dato, this.raiz.der);
        this.raiz = null;  
        eliminarAux(aux);    
    }
    
    public void eliminarAux(Nodo elAux){
        if (elAux != null){
            eliminarAux(elAux.izq);
            if (elAux.dato != null) {
                agregarNodo(elAux.dato);
            }
            eliminarAux(elAux.der);
        }
    }
}````



### Una vez se haya eliminado o no al Trabajador, arrojara el mensaje de Consultar la lista actualizada, en caso de que la opcion sea "No" simplemente no se modifica nada en el Arbol aunmque siga apareciendo el mensaje de Consultar la lista actualizada.



```` case 4: System.out.println("Introduce el ID que desea eliminar:");
                int idAux = Integer.parseInt(br.readLine());
                if (nuevoArbol.busqueda(idAux) != null){
                    System.out.println("Estas seguro que desea eliminar el ID #" + idAux);
                    System.out.println("1.- Si\n2.- No");
                    opcion = Integer.parseInt(br.readLine());
                    if (opcion == 1)
                    nuevoArbol.eliminar(idAux);
                    System.out.println("Consulta tu lista actualizada...");
                }
                break;
                
                case 5:
                System.out.println("******** HASTA LUEGO...*********");
                control = false;
                break;
            default:
            System.out.println("Ingrese una opción valida");
                break;
        }  ````



### Terminamos nuestro Try Catch despues de los 4 casos agregando la excepcion, aqui es donde nos arrojara el mensaje de que la Opcion que desea utilizar no es correcta, este mensaje aparecera en cualqueira de las opciones que desee realizar el usuario de manera incorrecta, y en la parte final tenemos nuestro Menu de Opciones ya despues del Catch, como se muestra a continuacion en el Codigo.


````}
    catch(Exception e){
        System.out.println("La opcion que desea utilizar no es correcto.");
    }
    
    }
    public static void menu(){
        System.out.println("********** BIENVENIDO **********\n ¿Qué desea hacer?\n1.-Consultar Trabajadores\n2.-Modificar Trabajador \n3.-Agregar Trabajador\n4.-Eliminar Trabajador\n5.-SALIRl");
        System.out.println("********************************");
    }
}````



### De esta manera nuestro menu de Opciones esta funcionando correctamente para las Altas, Bajas, Consultas y Modificaciones de Trabajadores dentro del Arbol