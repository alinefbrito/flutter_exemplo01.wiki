Branch de referência: aula01
# Novos Widgets
A partir de agora iremos adicionar novos elementos. 

# AppBar
Primeiro iremos incluir uma appbar. Para isso:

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

O Action é utilizado para permitir a inclusão de mais de um botão após o título na appbar, já o leading inclui um elemento antes do título.

# Body

Na sequência  foi customizado o Body da Main 
````
body:  Center(
          child:Column(
           //Alinha no centro da página - vertical - , 
           //com distribuição uniforme
           mainAxisAlignment: MainAxisAlignment.spaceEvenly,
           children:<Widget>[ 
            const Text('Texto simples'),
            //TextFormField é uma caixa texto para entrada de dados 
            //Pode ser decoradpo para ficar mais bonito visualmente
            TextFormField(
                decoration: const InputDecoration(
                  icon:  Icon(Icons.person),
                  hintText: 'Entrada de texto',
                  labelText: 'Nome',
                  
                ),
              ),
              //o const é solicitado ´pois ainda não há tratamento
              const TextField(
              decoration:  InputDecoration(
                
              icon: Icon(Icons.phone),
              //inclui uma borda no elemento
              border: OutlineInputBorder(),
              hintText: 'Informe um Telefone',
              labelText: 'Telefone'
              
            ),
          ),
          
          //ambos os Text tem funcionalidades similares,
          //o FormField disponibiliza mais recursos
          ElevatedButton(onPressed:(){
            
          }, child: const Text('Enviar')),
         Image.asset(
      'img/img01.jpg',width: 220,height: 220,),
  
               
      
            ]
          ))
````
o body foi construído de forma a representar um formulário de entrada simples sendo composto pelos seguintes elementos:
* Text: elemento de texto simples
* TextFormField: elemento de entrada de dados que pode ser customizado para melhor experiência do usuário
* ElevatedButton: botão simples
* TextField: mesma finalidade do TextFormField mas possui menos recursos. Ideal para entradas de dados simples e que não demandam validação ou gerenciamento de estado
*Image.asset: exibe uma imagem dos assets do aplicativo
**Importante**: No exemplo intencionalmente não foi seguido um padrão na customização dos elementos, isso para demonstrar algumas das diferentes opções

## Assets

Assets são os arquivos que podem ser incluídos em uma aplicação, como fontes, imagens e  arquivos de dados. No flutter é preciso indicar para o projeto quais serão os arquivos considerados assets, não é suficiente apenas criar uma pasta com os arquivos no projeto, para isso  é necessário alterar o arquivo pubspec.yaml

![pubspec.yaml](https://github.com/alinefbrito/flutter_exemplo01/blob/main/img/prints/img07.png)

 No arquivo incluir a referência dos assets na tag `flutter`:
<code>
flutter:
  uses-material-design: true
  assets:
    - img/
</code>

Podem ser incluídos diretórios ou arquivos específicos, no caso foi incluída a pasta img, que contém as imagens da app


Para outras opções de design: 
* [AppBar Flutter](https://howtoflutter.dev/widgets/appbar/)
* [Imagens](https://howtoflutter.dev/how-to-add-border-to-an-image-in-flutter/)

Os elementos do corpo do app foram comentados no arquivo  [Main.dart](lib/main.dart)