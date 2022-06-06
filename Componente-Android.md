# Aplicatiovo de controle e visualização
## Android/IOS

[![N|Solid](https://cldup.com/dTxpPi9lDf.thumb.png)](https://nodesource.com/products/nsolid)

[![Build Status](https://travis-ci.org/joemccann/dillinger.svg?branch=master)]()

Por meio dessa aplicativo é possivel visualizar o video em tempo real transmitido pelo Raspberry Pi e ter controle sobre a movimentação do Alphabot. É também possivel a partir desta aplicação a configuração dinâmica das fontes para transmissão dos comandos de movimento, como também para a receção do video.

- ✨Magic ✨

## Pacotes Pub
Foram usados nessa aplicação os seguintes pacotes pub.
- flutter_mjpeg.dart
    - Este pacote foi usado com o proposito da receção da video em tempo real que será transmitido usando MJPEG.   
- http.dart' as http
    - Este pacote foi usado com o proposito de possibilitar o envio de menssagens HTTP.    
- control_pad.dart
    - Este pacote foi usado com o proposito de forncer uma interface de gamepad para interagir com o utilizador.  
## Widgets
O Widget para a visualização da stream pode ser inicializado da seguinte forma:

```sh
 Mjpeg(
  isLive: true,
  error: (context, error, stack) {
    print(error);
    print(stack);
    return Text("Can't open " + video.stream + "\n" + error.toString(),
        style: TextStyle(color: Colors.red));
  },
  stream: URL_VIDEO,
);
```
O Widget para a captura e fornecimento de um interface de gamepad  pode ser inicializado da seguinte forma:
```sh
JoystickView(
    backgroundColor: Colors.red,
    innerCircleColor: Colors.redAccent,
    onDirectionChanged: (double x, double y) =>{handleChange(x, y)}
    );
```


## Funções
Para lidar com a modificação de direção quando o utilizador interage com o gamepad widget. O seguinte codigo é utilizado:


```sh
void sendDirection(String action, double z) {

  if (lastAction!=action) {
    http.post(
      Uri.parse(URL),
      headers: <String, String>{
        'Content-Type': 'application/json; charset=UTF-8',
      },
      body: jsonEncode(<String, String>{
        'dir': action,
      }),
    );
    lastAction = action;

  }
}
```


## Instalação/Build

Para instalar o Aplicativo basta ter o flutter instalado na maquina local ou usar algum enviroment online e executar os seguintes comandos dentro da pasta principal.
```sh
pub build
pub build
```
## License

MIT

**Free Software, Hell Yeah!**

[//]: # (These are reference links used in the body of this note and get stripped out when the markdown processor does its job. There is no need to format nicely because it shouldn't be seen. Thanks SO - http://stackoverflow.com/questions/4823468/store-comments-in-markdown-syntax)

   [dill]: <https://github.com/joemccann/dillinger>
   [git-repo-url]: <https://github.com/joemccann/dillinger.git>
   [john gruber]: <http://daringfireball.net>
   [df1]: <http://daringfireball.net/projects/markdown/>
   [markdown-it]: <https://github.com/markdown-it/markdown-it>
   [Ace Editor]: <http://ace.ajax.org>
   [node.js]: <http://nodejs.org>
   [Twitter Bootstrap]: <http://twitter.github.com/bootstrap/>
   [jQuery]: <http://jquery.com>
   [@tjholowaychuk]: <http://twitter.com/tjholowaychuk>
   [express]: <http://expressjs.com>
   [AngularJS]: <http://angularjs.org>
   [Gulp]: <http://gulpjs.com>

   [PlDb]: <https://github.com/joemccann/dillinger/tree/master/plugins/dropbox/README.md>
   [PlGh]: <https://github.com/joemccann/dillinger/tree/master/plugins/github/README.md>
   [PlGd]: <https://github.com/joemccann/dillinger/tree/master/plugins/googledrive/README.md>
   [PlOd]: <https://github.com/joemccann/dillinger/tree/master/plugins/onedrive/README.md>
   [PlMe]: <https://github.com/joemccann/dillinger/tree/master/plugins/medium/README.md>
   [PlGa]: <https://github.com/RahulHP/dillinger/blob/master/plugins/googleanalytics/README.md>
