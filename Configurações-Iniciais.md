Ao criar um projeto do tipo empty esse é o código inicial para os elementos, a partir dele serão realizadas algumas alterações.
````
 @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: Scaffold(
        body: Center(
          child: Text('Hello World!'),
        ),
      ),
    );
  }
````
 ![Aparência Inicial](https://github.com/alinefbrito/flutter_exemplo01/blob/main/img/prints/img01.png)

A primeira etapa a ser feita é adequar o código para que sejam inseridos novos elementos.
Para começar adicionaremos uma coluna (`Column`) ao layout que irá permitir organizar os elementos verticalmente. Faremos isso adicionando a Tag dentro do elemento `body`.

![Código com a coluna criada](https://github.com/alinefbrito/flutter_exemplo01/blob/main/img/prints/img02.png)
Após a alteração, o element `child` que está dentro da coluna apresenta erro, isso acontece pois a coluna espera múltiplos elementos, dessa forma é necessário colocá-lo no plural, alterando para `children`. Além disso é necessário inserir um elemento Widget, que consiste em um vetor que conterá a lista dos elementos da coluna.

![alterações](https://github.com/alinefbrito/flutter_exemplo01/blob/main/img/prints/img03.png)

Após a alteração haverá uma pequena mudança no layout, com o texto no topo.

![Após mudança inicial](https://github.com/alinefbrito/flutter_exemplo01/blob/main/img/prints/img04.png)