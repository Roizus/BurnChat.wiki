![](http://fdzeta.com/subir/images/t5dX.png)

## INTRODUCCIÓN
***

Es una introduccion a la aplicacion, con un layout que muestra el icono de nuestra aplicacion (Diseño mas atractivo) ,durante un tiempo determinado.


## LAYOUT
***
![](blob:https%3A//mail.google.com/82271308-5b05-473e-96fa-359897de81d4)

## CODIGO
***

_public class Splash_Screen extends Activity {_

    _@Override_
    _protected void onCreate(Bundle savedInstanceState) {_
        _super.onCreate(savedInstanceState);_
        _setContentView(R.layout.activity_splash__screen);_
        _openApp(true);_
    _}_


    _private void openApp(boolean locationPermission) {_
        _Handler handler = new Handler();_
        _handler.postDelayed(new Runnable() {_
            _@Override_
            _public void run() {_
                _Intent intent = new Intent(Splash_Screen.this, LoginActivity.class);_
                _startActivity(intent);_
                _finish();_
            _}_
        _}, 3000);_
    _}_

_}_