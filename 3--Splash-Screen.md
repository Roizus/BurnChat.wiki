![](http://fdzeta.com/subir/images/t5dX.png)

## INTRODUCCIÓN
***

Es una introduccion a la aplicacion, con un layout que muestra el icono de nuestra aplicacion (Diseño mas atractivo) ,durante un tiempo determinado.


## LAYOUT
***
![](https://www.google.es/search?tbs=sbi:AMhZZisEnA6Yk6W0nZdoOcKMCF1TNsqqavj8ZTCY-gYobkYal-yPi0X-hayOwyRWJeGO0ct5OHk3UAbHYwIeyrXG3FQLSOv3BHmvTMKsF9zjmSw05Dj-3FJ3e1k6sF-T0tfJeVekudCVQ3o2NvnlikFMHPK7TbIfq1z6HOOdrBHr-t0k3xuzr3HH6jvolN5-Eu9nPwnLGZxd_1mDAz4lLSvbjvcpD_1OY3YpQdK0ZAvRGARN6qzKd8Hv4kisYfMpwZvHrzkxF57SJJV-bWNKZIXRyCvSwmWesii0WJJHPpcIpyz3D0uvZtVJaqINypNm6SfgYVboJBujoDPPX9yp6BcUSjoA89xmD5nl-63k38NiKDjh4vGtAgq6wrZhhjvYJ_1M5_15UG8Hf8izFj6rj6IWy4iJ2dqKd6RC3e1sQZZyd1MrvMFZ4rnf8lqF9MsjqWRyDD4qSQZEzQ9aWCCLOZvfN7H-3vh1auRp7eNmJBUxqK0kMS84vkk9Dh5nztpdCjDZP5p5-ervKo6b4BQectk5i0BIIN9qnIX5fWzrncdE3C82ZheCtO9iShoCsUQJhmoRTXOrq-vEDzxEavqaSAt8I3neJeMm_1el3BnWvlMDzy4Uuf0VeOv1ffNWhgr1V9vHASvHxjhi2aMeXG9jM-yieoFVoGhW_1UAkqsyD3zgrpLxMw6KmqGETgP8G_1TsNYjhMItF490-st2mMu)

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