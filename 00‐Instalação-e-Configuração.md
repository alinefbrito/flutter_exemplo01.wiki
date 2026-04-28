# Flutter

![Imagem: Logo oficial do Flutter - um pássaro azul estilizado]

---

## O que é Flutter?

* **Definição:** É um kit de ferramentas de UI multiplataforma projetado para permitir a reutilização de código em sistemas operacionais como iOS e Android, ao mesmo tempo que permite que os aplicativos interajam diretamente com os serviços da plataforma.
* **Execução e Produtividade:** Os aplicativos Flutter são executados em uma VM que oferece recarga dinâmica (*hot reload*) de alterações com estado (*statefull* – as alterações são aplicadas sem afetar os dados em execução) sem a necessidade de uma recompilação completa.
* **Compilação:** São compilados diretamente em código de máquina.

---

## Flutter Framework

![Imagem: Esferas coloridas passando por uma barreira, representando a estrutura do framework]

* **Linguagem:** Framework escrito na linguagem Dart.
* **Estrutura:** Inclui um conjunto de plataforma, layout e bibliotecas fundamentais, composto por uma série de camadas:
    * **Classes básicas:** Serviços de blocos de construção, como animação, pintura e gestos, que oferecem abstrações comumente usadas.
    * **Camada de renderização:** Fornece uma abstração para lidar com o layout. Com esta camada, você pode construir uma árvore de objetos renderizáveis, que podem ser manipulados dinamicamente, com a árvore atualizando automaticamente o layout para refletir suas alterações.
    * **Camada de widgets:** É uma abstração de composição, onde cada objeto na camada de renderização possui uma classe correspondente. Permite definir combinações de classes reutilizáveis e é onde o modelo de programação reativa é introduzido.
    * **Bibliotecas Visuais:** As bibliotecas Material e Cupertino oferecem conjuntos abrangentes de controles para implementar as linguagens de design Material ou iOS.

---

## Estrutura de um App

![Imagem: Diagrama arquitetural mostrando a pilha do Flutter: Dart App, Framework, Engine, Embedder e Runner]

* **Dart App:** Pertence ao desenvolvedor do aplicativo, implementa a lógica de negócios e compõe widgets na UI desejada.
* **Framework:** Fornece API de nível superior para criar aplicativos de alta qualidade (como widgets e detecção de gestos) e compõe a árvore de widgets do aplicativo em uma cena.
* **Engine:** Responsável por rasterizar cenas compostas e fornecer a implementação de baixo nível das principais APIs (gráficos, tempo de execução Dart). Expõe sua funcionalidade usando a API `dart:ui` e integra-se à plataforma via API Embedder.
* **Embedder:** Coordena-se com o sistema operacional para acesso a serviços (superfícies de renderização, entrada), gerencia o loop de eventos e expõe API específica da plataforma.
* **Runner:** Parte do modelo gerado por `flutter create` (propriedade do desenvolvedor), compõe as partes expostas pelo Embedder em um pacote executável na plataforma de destino.

---

## Widgets

![Imagem: Cubos azuis se encaixando para formar um bloco maior, representando a composição de widgets]

* São os blocos de construção da interface do usuário de um aplicativo Flutter.
* Cada widget é uma declaração imutável de parte da interface do usuário.
* Os widgets formam uma hierarquia baseada na composição.
* Cada widget se aninha dentro do elemento pai, recebendo contexto dele, estruturando-se até o widget raiz (normalmente `MaterialApp` ou `CupertinoApp`).

---

## Instalação

1. **Acessar Extensões:** No VS Code, vá até a aba de extensões.
   ![Imagem: Tela do VS Code destacando o ícone de extensões no menu lateral]
2. **Buscar:** Na barra de pesquisa, busque por "Flutter".
   ![Imagem: Barra de pesquisa do VS Code com a palavra "flutter"]
3. **Instalar:** Selecione a opção Flutter com o símbolo de verificado e clique em instalar.
   ![Imagem: Página da extensão oficial do Flutter no VS Code]
4. **SDK e Verificação:** Execute o `flutter doctor` e instale o SDK acessando: `View > Command Palette…` ou `Ctrl / Cmd + Shift + P`.
   ![Imagem: Aviso do VS Code solicitando a localização ou download do SDK do Flutter]

---

## Resolver Alertas

Para o desenvolvimento, será necessário ajustar as configurações do Android Studio, que deve estar atualizado.

### Erro: `cmdline-tools component is missing`
* **Solução:** No Android Studio, abra o SDK Manager e marque a opção da ferramenta de linha de comando. Aplique a alteração para instalar e, após finalizar, execute o `flutter doctor` novamente.
  ![Imagem: Janela do SDK Manager no Android Studio com a opção "Android SDK Command-line Tools" destacada]

### Erro: `Some Android licenses not accepted`
* **Solução:** É necessário aceitar as licenças do Android. Vá para a pasta de instalação do Android e execute o comando `flutter doctor --android-licenses`.
  ![Imagem: Terminal integrado do VS Code executando o aceite de licenças do Android]

### Erro: `Unable to determine bundled Java version`
* **Solução:** Atualize as variáveis de ambiente e assegure que o Android está configurado para usar o mesmo JDK.

---

## Configurar Variáveis de Ambiente

No Windows 10 ou 11:
1. Selecione a opção **System (Sistema)** no menu iniciar. Ou, alternativamente, busque por "variáveis de ambiente" na busca do Windows.
   ![Imagem: Menu iniciar do Windows destacando a opção System]
2. Selecione **Configurações Avançadas (Advanced System Settings)**.
3. Em Propriedades de Sistema, selecione a aba **Avançado (Advanced)** e clique em **Variáveis de Ambiente (Environment Variables)**.
   ![Imagem: Janela de Propriedades do Sistema do Windows]
4. Em variáveis do sistema, selecione **Path** e clique em **Editar (Edit)**.
   ![Imagem: Janela de Variáveis de Ambiente com a variável Path selecionada]
5. Clique em **Novo (New)** e insira o diretório da pasta `bin` onde foi armazenado o JDK (Exemplo: `C:\Program Files\OpenJDK\jdk-19.0.2\bin`).
   ![Imagem: Edição da variável Path incluindo o diretório bin do JDK]
6. Crie uma nova variável de Sistema chamada `JAVA_HOME`. O valor deve ser o mesmo diretório, mas **sem** a pasta `bin` (Exemplo: `C:\Program Files\OpenJDK\jdk-19.0.2`).
   ![Imagem: Janela de criação de nova Variável de Sistema JAVA_HOME]

---

## Iniciar e Executar Novo Projeto

* Inicie um projeto a partir do modelo utilizando a paleta de comandos do VS Code.
  ![Imagem: VS Code mostrando o menu dropdown "Flutter: New Project"]
* Em seguida, você poderá executar o projeto.

---

## Referências

* Documentação GitBook Flutter
* Tutorial GeeksforGeeks
* Artigo Hackernoon: Why Flutter uses Dart