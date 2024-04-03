A a partir de agora iremos adicionar novos elementos. Primeiro iremos incluir uma appbar. Para isso
 - Remover a tag `const` da declaração do Material
 - incluir a AppBar
 - customizar a AppBar (descrição nos comentários)
````
@override
  Widget build(BuildContext context) {
    return  MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          //define o titulo da app
              title: const Text('Exemplo 01'),
              //centraliza o título
              centerTitle: true,
              //muda a cor do background
               backgroundColor: Colors.pink.shade400,
               //adicionar botões de ação antes do título
               leading: 
               IconButton(onPressed: () {} , icon:const Icon(Icons.menu),),
               //inclui os botões após o título
                actions: [
                  IconButton(onPressed: () {} , icon:const Icon(Icons.dining) ),
                  IconButton(onPressed: () {} , icon:const Icon(Icons.no_food) ),
                ],
                ),
        body: const Center(
          child:Column(
          children:<Widget>[ Text('Hello World!'),
            ]
          )),
      ),
    );
````
Resultado:

![Appbar](https://github.com/alinefbrito/flutter_exemplo01/blob/main/img/prints/img05.png)

Para outras opções de design: [AppBar Flutter](https://howtoflutter.dev/widgets/appbar/)

Os elementos do corpo do app foram comentados no arquivo  [Main.dart](lib/main.dart)