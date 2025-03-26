Para possibilitar a navegação externa primeiramente é necessário adicionar a dependência no pubspec.yaml
<code>
> dependencies:
 >  > url_launcher: ^6.1.11
</code>
Para melhorar a experiência e permitir a depuração em aplicativos Windows, ativar o modo desenvolvedor do Sistema Operacional

![image](https://github.com/user-attachments/assets/cf055b51-89c9-4e04-9f5b-d3cd0a5c3758)

Adicionar o import:
<code>
import 'package:url_launcher/url_launcher.dart';
</code>
na página onde se deseja implementar a navegação definir um método que irá abrir uma URL externa
<code>
Future<void> _launchURL() async {
   final Uri url = Uri.parse('url destino');
   if (!await launchUrl(url)) {
        throw Exception('Could not launch $_url');
    }
</code>

A necessário que o método seja assíncrono ( async/await)

<html>
<body>
<!--StartFragment-->
https:<URL> | https://www.google.com | Abre a  <URL> no navegador padrão
-- | -- | --
mailto:<endereço de email>?subject=<assunto>&body=<texto> | mailto:joana@examplo.org?subject=Novo&body=texto%20novo | Cria um email para <endereço> no app padrão
tel:<numero> | tel:+55-11-99999-9999 | Abre o telefone com o número informado
sms:<numero> | sms:5550101234 | Escreve uma msg de texto para o numero informado
file:<path> | file:/home |Abre um arquivo/diretório no caminho informado

<!--EndFragment-->
</body>
</html>