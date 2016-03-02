![](http://fdzeta.com/subir/images/t5dX.png)

## INTRODUCCIÓN
***

Es una introduccion a la aplicacion, con un layout que muestra el icono de nuestra aplicacion (Diseño mas atractivo) ,durante un tiempo determinado.


## LAYOUT
***
![](https://mail.google.com/mail/u/0/?ui=2&ik=e1f2f9611b&view=att&th=153364d0c26f700e&attid=0.1&disp=safe&realattid=1527675411810484224-local0&zw)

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