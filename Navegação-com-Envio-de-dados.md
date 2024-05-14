branch aula03
# Envio de Dados

Criar uma classe correspondente aos dados
<code>
class Pessoa
 {
  final String nome;
  final String tel;
  //construtor
  const Pessoa( this.nome, this.tel);
 }

</code>

remover o const do método main()
<code>
void main() {
  runApp(const MaterialApp (title: "App",
      home: MainApp(),));
}
<\code>

Alterar para:
<code>
void main() {
  runApp( MaterialApp (title: "App",
      home: MainApp(),));
}
<\code>

Mudar o método para usar o Statefull
<code>
class MainApp extends StatefulWidget {

  @override
  _MainAPP createState() => _MainAPP();
}
<\code>

Iniciar o Estado
<code>
class _MainAPP extends State<MainApp> {

String nme = '';
String fone = '';

  @override
  void initState() {
    super.initState();
    }

<\code>
