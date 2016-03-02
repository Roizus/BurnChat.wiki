

![](http://fdzeta.com/subir/images/t5dX.png)


## PRUEBAS REALIZADAS
***


Menu Settings: Cambios continuos de activities mezclando combinaciones de settings y salida y entrada a la app continuas para verificar que el  sistema de logueo se comportan como deberian.

Loggin In/Out: Logeos y deslogeos combinados con reinicios de la App y revisiones del stack para comprobar el correcto funcionamiento del sistema.


## CODIGO
***

public class MyTestCase extends ActivityInstrumentationTestCase2<LoginActivity> {

    private Button login;
    private EditText username;
    private EditText password;
    private static final String Login = "prueba";
    private static final String Password = "prueba";


    private LoginActivity actividad;

    public MyTestCase() {
        super(LoginActivity.class);
    }

    protected void setUp() throws Exception {
        super.setUp();
     Obtengo la activity actual
        actividad = getActivity();

        //Instancio lo necesario (edittext y button)
        username = (EditText) actividad.findViewById(R.id.usernameField);
       password = (EditText) actividad.findViewById(R.id.passwordField);
        login = (Button)actividad.findViewById(R.id.LoginButton);

    }

 
    protected void tearDown() throws Exception {
        super.tearDown();
    }


    public void testAddValues() {

        Boolean UsuarioLogeado = false;


         //Compruebo si el usuario esta logeado
        if (ParseUser.getCurrentUser()!=null) {
            ParseUser.logOut();
        }

         //Meto prueba en el  Login
        TouchUtils.tapView(this, username);
        getInstrumentation().sendStringSync(Login);

        //Meto prueba en el Password
        TouchUtils.tapView(this, password);
        getInstrumentation().sendStringSync(Password);

        //Clikeo el boton de LogIn
        TouchUtils.clickView(this, login);
      // Guardo el nombre de la actividad en la que me encuentro ahora
      y si ha ido bien deberia de llamarse "MainActivity"
        if (ParseUser.getCurrentUser()!=null) {
            UsuarioLogeado = true;
        }

       //Comparo el nombre para ver si el resultado es el esperado
        assertTrue("Login result expect to be sucesfull and has been...", UsuarioLogeado);
    }
    }








