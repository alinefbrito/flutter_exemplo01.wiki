Branch aula02

Na pasta lib criar um novo arquivo .dart ( aqui chamado de segundapag.dart)

![Novo Arquivo](img/prints/img06.png)

No novo arquivo adicionar o import do material
`import 'package:flutter/material.dart';`
Incluir também o import para a main.dart
`import 'package:exemplo01/main.dart';`

Na sequencia criar a classe principal da nova página
`class SegundaPag extends StatelessWidget {
  const SegundaPag({super.key});
`

Por enquanto ignorar possíveis mensagens de erro er na sequencia adicionar os Widgets, no caso será incluída apenas uma App Bar e um botão que direcionará a página anterior

<code> 
@override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Segunda Tela'),
      ),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            // Botão que voltará ´para a tela anterior
          },
          child: const Text('Voltar!'),
        ),
      ),
    );
  }
}
</code>

Na tela inicial (main.dart), adicionar o código ao onPressed() do botão ( pode ser criada uma função mas essa será uma alteração posterior para melhoria)
<code>  ElevatedButton(onPressed:(){
             Navigator.push(
                    context,
                    MaterialPageRoute(builder:
                       (context) => const SegundaPag()),
                         );
          }
</code>