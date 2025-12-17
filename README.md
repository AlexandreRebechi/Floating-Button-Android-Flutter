# floating_button_android_flutter

Flutter + Android Nativo – Floating Action Button (Java)

Este projeto demonstra uma integração prática entre Flutter e Android nativo (Java) utilizando Platform Channels, com o objetivo de criar e controlar um botão flutuante nativo por meio de uma biblioteca Android, acionado diretamente a partir do Flutter.

A proposta é mostrar como combinar a produtividade do Flutter com recursos nativos avançados do Android, mantendo uma arquitetura organizada e fácil de manter.

🚀 Objetivo do Projeto

Integrar Flutter com código Android nativo

Utilizar uma biblioteca Android nativa em Java

Criar e exibir um Floating Action Button nativo

Comunicar Flutter ↔ Android via MethodChannel

Demonstrar um caso real de uso para plugins e recursos específicos da plataforma

🛠️ Tecnologias Utilizadas

Flutter

Dart

Android SDK

Java

Platform Channels (MethodChannel)

Biblioteca nativa Android para botão flutuante

📱 Funcionamento

O aplicativo é iniciado em Flutter

Um evento no Flutter chama um método nativo via MethodChannel

O Android recebe a chamada no código Java

A biblioteca nativa cria e exibe o botão flutuante

O botão funciona de forma independente da UI Flutter

🔗 Comunicação Flutter ↔ Android

A comunicação é feita usando MethodChannel, permitindo que o Flutter invoque métodos específicos do Android nativo:

Flutter envia comandos

Android executa ações nativas

Possibilidade de retorno de dados para o Flutter

Essa abordagem é ideal quando:

Não existe plugin pronto

É necessário acesso direto a APIs nativas

O projeto exige alto nível de customização

/lib
└── main.dart
/android
└── app/src/main/java/
└── MainActivity.java

Como Executar

Clone o repositório

git clone https://github.com/seu-usuario/seu-repositorio.git

Instale as dependências

flutter pub get

Execute o projeto

flutter run

⚠️ Este projeto é focado em Android, pois utiliza código nativo Java.

📌 Casos de Uso

Integração com SDKs nativos

Criação de plugins Flutter

Recursos exclusivos do Android

Projetos híbridos com Flutter

🤝 Contribuição

Contribuições são bem-vindas!

Faça um fork do projeto

Crie uma branch (feature/minha-feature)

Commit suas alterações

Abra um Pull Request
