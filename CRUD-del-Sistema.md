## El Proyecto contiene un menu de opciones de altas, bajas, consultas y modificacion de Trabajadores con Arboles Binarios
## En nuestro main llamado Test empezaremos a realizar el menu abriendo un Try Catch, para poder agregar nuestro Switch de cada "case".
### Presentamos el Case 1

`    public static void main(String[] args) throws NumberFormatException, IOException {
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
