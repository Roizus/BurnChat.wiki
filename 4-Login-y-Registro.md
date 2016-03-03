

![](http://fdzeta.com/subir/images/t5dX.png)


## DESCRIPCIÓN
***



Entre los requisitos que se nos solicito para que formaran parte de nuestra aplicación se encuentra la opción de poder llevar un registro usuarios para que se conecten  a nuestra aplicación . Este control lo llevamos a través de nuestra cuenta en Parse.

![](http://i64.tinypic.com/20j047m.png)



En este layout podemos encontrar varias opciones:

* La opción que para que los usuarios se registren SIGN UP y poder empezar a usar la aplicación.
* Conexión directa para usuarios que ya están logueados en nuestra aplicación introduciendo su Nombre y Contraseña.
* Conexión a traves de cuenta de Facebook ( en desarrollo).
* Posibilidad de que lo usuarios puedan recuperar su contraseña en caso de haberla olvidado.
* Enlace directo a nuestro repositorio  en gitHub para poder saber mas sobre nuestra aplicación.


Aparte para esta vista añadimos el titulo de nuestra aplicacion acompañado de un mensaje de bienvenida, el cual se encuentra en movimiento añadiendo una fuente ,siendo muy amigable para el usuario y un nuevo clip de sonido .


## LAYOUT
***

![](http://i65.tinypic.com/epf49f.png)

![](http://i63.tinypic.com/282gemw.png)


## CÓDIGO
***

### Login:
    public void onclickLogin(View view){
        getSupportActionBar().show();
        showProgressBar();
        String sName= String.valueOf(username.getText()).trim();
        String sPassword=String.valueOf(password.getText()).trim();


        Resources res=getResources();
        if(sName.isEmpty()){
            AlertDialog.Builder builder=new AlertDialog.Builder(LoginActivity.this);
            String message =
                    String.format(res.getString(R.string.empty_field_message), sName);
            builder.setMessage(message);
            builder.setTitle("Username field");
            builder.setPositiveButton(android.R.string.ok, null);
            builder.setIcon(android.R.drawable.ic_dialog_alert);
            AlertDialog dialog=builder.create();
            dialog.show();

        }else if(sPassword.isEmpty()){
            AlertDialog.Builder builder=new AlertDialog.Builder(LoginActivity.this);
            String message =
                    String.format(res.getString(R.string.empty_field_message),sPassword);
            builder.setMessage(message);
            builder.setTitle("Password field");
            builder.setPositiveButton(android.R.string.ok, null);
            builder.setIcon(android.R.drawable.ic_dialog_alert);
            AlertDialog dialog=builder.create();
            dialog.show();


        }
        else{
            ParseUser.logInInBackground(sName, sPassword, new LogInCallback() {

                public void done(ParseUser user, ParseException e) {
                    if (user != null) {
                        Intent intent=new Intent(LoginActivity.this,MainActivity.class);
                        intent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK| Intent.FLAG_ACTIVITY_CLEAR_TASK);
                        startActivity(intent);
                    } else {
                        AlertDialog.Builder builder=new AlertDialog.Builder(LoginActivity.this);
                        String message = "No se ha podido loguear el usuario";
                        builder.setMessage(message);
                        builder.setTitle("Error Login");
                        builder.setPositiveButton(android.R.string.ok, null);
                        builder.setIcon(android.R.drawable.ic_dialog_alert);
                        AlertDialog dialog=builder.create();
                        dialog.show();
                    }
                    hideProgressBar();

###SignUp


        String sName= String.valueOf(username.getText()).trim();
        String sPassword=String.valueOf(password.getText()).trim();
        String sEmail=String.valueOf(email.getText()).trim();
        Resources res=getResources();
        if(sName.isEmpty()){
            AlertDialog.Builder builder=new AlertDialog.Builder(SignUpActivity.this);
            String message =
                    String.format(res.getString(R.string.empty_field_message), sName);
            builder.setMessage(message);
            builder.setTitle("Username field");
            builder.setPositiveButton(android.R.string.ok, null);
            builder.setIcon(android.R.drawable.ic_dialog_alert);
            AlertDialog dialog=builder.create();
            dialog.show();
        }else if(sPassword.isEmpty()){
            AlertDialog.Builder builder=new AlertDialog.Builder(SignUpActivity.this);
            String message =
                    String.format(res.getString(R.string.empty_field_message),sPassword);
            builder.setMessage(message);
            builder.setTitle("Password field");
            builder.setPositiveButton(android.R.string.ok, null);
            builder.setIcon(android.R.drawable.ic_dialog_alert);
            AlertDialog dialog=builder.create();
            dialog.show();
        }else if(sEmail.isEmpty()){
            AlertDialog.Builder builder=new AlertDialog.Builder(SignUpActivity.this);
            String message =
                    String.format(res.getString(R.string.empty_field_message),sEmail);
            builder.setMessage(message);
            builder.setTitle("e-mail field");
            builder.setPositiveButton(android.R.string.ok, null);
            builder.setIcon(android.R.drawable.ic_dialog_alert);
            AlertDialog dialog=builder.create();
            dialog.show();
        }
        else{
            user.setUsername(sName);
            user.setPassword(sPassword);
            user.setEmail(sEmail);
            user.signUpInBackground(new SignUpCallback() {
                public void done(ParseException e) {
                    if (e == null){


                        Intent intent=new Intent(SignUpActivity.this,MainActivity.class);
                        intent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK| Intent.FLAG_ACTIVITY_CLEAR_TASK);
                        startActivity(intent);
                    } else {
                        AlertDialog.Builder builder=new AlertDialog.Builder(SignUpActivity.this);
                        String message = "No se ha podido crear el usuario";
                        builder.setMessage(message);
                        builder.setTitle("Error SignUp");
                        builder.setPositiveButton(android.R.string.ok, null);
                        builder.setIcon(android.R.drawable.ic_dialog_alert);
                        AlertDialog dialog=builder.create();
                        dialog.show();
                    }
                    hideProgressBar();
