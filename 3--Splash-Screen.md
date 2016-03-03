![](http://fdzeta.com/subir/images/t5dX.png)

## DESCRIPCIÓN
***

Es una introducción a la aplicación, con un layout que muestra el icono de nuestra aplicación (Diseño mas atractivo) ,durante un tiempo determinado acompañado de un clip de sonido de una bola de fuego que nos da la introducción a nuestra aplicación BurnChat.



## LAYOUT
***
![](http://i64.tinypic.com/16t7c5.png)

## CÓDIGO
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