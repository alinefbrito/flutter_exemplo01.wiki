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
 ![Aparência Inicial](img/prints/img01.png)

A primeira etapa a ser feita é edequar o código para que sejam inseridos novos elementos.
Para começar adicionaremos uma coluna (`Column`) ao layoute que irá permitir organizar os elementos verticalmente. Faremos isso adicionando a Tag dentro do elemento `body`.
![Código com a coluna criada](img/prints/img02.png)
Após a alteração, o element `child` que está dentro da coluna apresenta erro, isso acontece pois a coluna espera múltiplos elementos, dessa forma é nessário colocá-lo no plural, alterando para `children`. Além disso é necessário inserir um elemento Widget, que consiste em um vetor que conterá a lista dos elementos da coluna.
![alterações](img/prints/img03.png)

Após a alteração haverá uma pequena mudança no layout, com o texto no topo.
![Apos mudança inicial](img/prints/img04.png)