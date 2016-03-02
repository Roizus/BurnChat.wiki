

![](http://fdzeta.com/subir/images/t5dX.png)


## INTRODUCCIÓN
***



Entre los requisitos que se nos solicito para que formaran parte de nuestra aplicación se encuentra la opción de poder llevar un registro usuarios para que se conecten  a nuestra aplicación . Este control lo llevamos a través de nuestra cuenta en Parse.

![](http://i64.tinypic.com/20j047m.png)



En este layout podemos encontrar varias opciones:

* La opción que para que los usuarios se registren SIGN UP y poder empezar a usar la aplicación.
* Conexión directa para usuarios que ya están logueados en nuestra aplicación introduciendo su Nombre y Contraseña.
* Conexión a traves de cuenta de Facebook ( en desarrollo).


También hemos querido añadir una opción para conectarse a Github y así poder saber mas sobre el desarrollo de nuestro aplicación ,aparte para esta vista añadimos el titulo de nuestra aplicacion el cual se encuentra en movimiento y hemos añadido una fuente siendo muy amigable para el usuario.


## LAYOUT
***


## CODIGO
***

### Login:
 _public void onclickLogin(View view){_
        _getSupportActionBar().show();_
        _showProgressBar();_
        _String sName= String.valueOf(username.getText()).trim();_
        _String sPassword=String.valueOf(password.getText()).trim();_


        _Resources res=getResources();_
        _if(sName.isEmpty()){_
            _AlertDialog.Builder builder=new AlertDialog.Builder(LoginActivity.this);_
            _String message =_
                    _String.format(res.getString(R.string.empty_field_message), sName);_
            _builder.setMessage(message);_
            _builder.setTitle("Username field");_
            _builder.setPositiveButton(android.R.string.ok, null);_
            _builder.setIcon(android.R.drawable.ic_dialog_alert);_
            _AlertDialog dialog=builder.create();_
            _dialog.show();_

        _}else if(sPassword.isEmpty()){_
            _AlertDialog.Builder builder=new AlertDialog.Builder(LoginActivity.this);_
            _String message =_
                    _String.format(res.getString(R.string.empty_field_message),sPassword);_
            _builder.setMessage(message);_
            _builder.setTitle("Password field");_
            _builder.setPositiveButton(android.R.string.ok, null);_
            _builder.setIcon(android.R.drawable.ic_dialog_alert);_
            _AlertDialog dialog=builder.create();_
            _dialog.show();_


        _}_
        _else{_
            _ParseUser.logInInBackground(sName, sPassword, new LogInCallback() {_

                _public void done(ParseUser user, ParseException e) {_
                    _if (user != null) {_
                        _Intent intent=new Intent(LoginActivity.this,MainActivity.class);_
                        _intent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK| Intent.FLAG_ACTIVITY_CLEAR_TASK);_
                        _startActivity(intent);_
                    _} else {_
                        _AlertDialog.Builder builder=new AlertDialog.Builder(LoginActivity.this);_
                        _String message = "No se ha podido loguear el usuario";_
                        _builder.setMessage(message);_
                        _builder.setTitle("Error Login");_
                        _builder.setPositiveButton(android.R.string.ok, null);_
                        _builder.setIcon(android.R.drawable.ic_dialog_alert);_
                        _AlertDialog dialog=builder.create();_
                        _dialog.show();_
                    _}_
                    _hideProgressBar();_

                _}_
            _});_


### SignUp

_if(sName.isEmpty()){_
            _AlertDialog.Builder builder=new AlertDialog.Builder(SignUpActivity.this);_
            _String message =_
                    _String.format(res.getString(R.string.empty_field_message), sName);_
            _builder.setMessage(message);_
            _builder.setTitle("Username field");_
            _builder.setPositiveButton(android.R.string.ok, null);_
            _builder.setIcon(android.R.drawable.ic_dialog_alert);_
            _AlertDialog dialog=builder.create();_
            _dialog.show();_
        _}else if(sPassword.isEmpty()){_
            _AlertDialog.Builder builder=new AlertDialog.Builder(SignUpActivity.this);_
            _String message =_
                    _String.format(res.getString(R.string.empty_field_message),sPassword);_
            _builder.setMessage(message);_
            _builder.setTitle("Password field");_
            _builder.setPositiveButton(android.R.string.ok, null);_
            _builder.setIcon(android.R.drawable.ic_dialog_alert);_
            _AlertDialog dialog=builder.create();_
            _dialog.show();_
        _}else if(sEmail.isEmpty()){_
            _AlertDialog.Builder builder=new AlertDialog.Builder(SignUpActivity.this);_
            _String message =_
                    _String.format(res.getString(R.string.empty_field_message),sEmail);_
            _builder.setMessage(message);_
            _builder.setTitle("e-mail field");_
            _builder.setPositiveButton(android.R.string.ok, null);_
            _builder.setIcon(android.R.drawable.ic_dialog_alert);_
            _AlertDialog dialog=builder.create();_
            _dialog.show();_
        _}_
        _else{_
            _user.setUsername(sName);_
            _user.setPassword(sPassword);_
            _user.setEmail(sEmail);_
            _user.signUpInBackground(new SignUpCallback() {_
                _public void done(ParseException e) {_
                    _if (e == null){_


                        _Intent intent=new Intent(SignUpActivity.this,MainActivity.class);_
                        _intent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK| Intent.FLAG_ACTIVITY_CLEAR_TASK);_
                        _startActivity(intent);_
                    _} else {_
                        _AlertDialog.Builder builder=new AlertDialog.Builder(SignUpActivity.this);_
                        _String message = "No se ha podido crear el usuario";_
                        _builder.setMessage(message);_
                        _builder.setTitle("Error SignUp");_
                        _builder.setPositiveButton(android.R.string.ok, null);_
                        _builder.setIcon(android.R.drawable.ic_dialog_alert);_
                        _AlertDialog dialog=builder.create();_
                        _dialog.show();_