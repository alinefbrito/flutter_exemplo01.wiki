Branch: aula02

# Criar uma nova Página

Na pasta lib criar um novo arquivo .dart ( aqui chamado de `segundapag.dart`)

![Novo Arquivo](https://github.com/alinefbrito/flutter_exemplo01/blob/main/img/prints/img06.png)

No novo arquivo adicionar o import do material
`import 'package:flutter/material.dart';`

Na sequencia criar a classe principal da nova página
<code> class SegundaPag extends StatelessWidget {
  const SegundaPag({super.key});
</code>

Por enquanto ignorar possíveis mensagens de erro e  na sequencia adicionar os Widgets, no caso será incluída apenas uma App Bar e no body um a mensagem de texto e  um botão que direcionará a página anterior

<code> 
@override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Segunda Tela'),
      ),
      body: Center(child: Column(children:
      [const Text("Dados Recebidos"),
        Image.asset('img/img02.jpg',width: 220,height: 220,),
         ElevatedButton(
          onPressed: () {
            // Botão que voltará ´para a tela anterior
          },
          child: const Text('Voltar!'),
        ),
     ] ),
    ));
</code>

# Ajustar a Main

O primeiro passo necessário é ajustar o construtos da classe:

Original:
<code>
void main() {
  runApp(const MainApp());
}
</code>

Alterar para:

<code>
void main() {
  runApp(const MaterialApp (title: "App",
      home: MainApp(),));
}
</code>

Se essa alteração não for realizada ocorrerá o erro:** Navigator operation requested with a context that does not include a Navigator**
Na tela inicial (main.dart), adicionar o código ao onPressed() do botão ( pode ser criada uma função mas essa será uma alteração posterior para melhoria):

<code>  ElevatedButton(onPressed:(){
             Navigator.push(
                    context,
                    MaterialPageRoute(builder:
                       (context) => const SegundaPag()),
                         );
          }
</code>

# Segunda Página - Voltar

Para implementar o voltar na tela de Destino é utilizada a função Pop da classe Navigator:

<code>
ElevatedButton(
          onPressed: () {
            Navigator.pop(context);
          }
</code>