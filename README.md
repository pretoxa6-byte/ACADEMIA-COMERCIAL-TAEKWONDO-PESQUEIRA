# Academia Comercial Taekwondo Pesqueira

Projeto inicial Flutter com a identidade visual da academia.

## O que já está incluído
- Tela de abertura preta com detalhes dourados.
- Logo recortada do lado direito da imagem enviada (emblema da academia).
- Tela demonstrativa de login por matrícula e senha.
- Nome e identificador técnico planejado: `com.academiacomercial.taekwondopesqueira`.

## Importante
Este pacote é um ponto de partida visual, não um aplicativo pronto para publicação.
O login ainda não autentica usuários. Não há banco de dados, cobrança PIX real,
confirmação bancária, notificações ou painel administrativo conectado.
A integração de pagamentos exige configuração e credenciais no servidor por um
adulto responsável pela academia. Nunca coloque chaves PIX/API ou senhas no app
nem compartilhe esses dados no chat.

## Abrir o projeto
É necessário um ambiente que tenha Flutter SDK instalado. No terminal, dentro
da pasta `app`, execute:

```bash
flutter pub get
flutter run
```

Para gerar o pacote de publicação Android, depois de concluir e testar o app:

```bash
flutter build appbundle --release
```

A compilação Flutter convencional normalmente exige computador ou ambiente
de desenvolvimento em nuvem compatível; apenas visualizar o código no celular
não gera automaticamente um AAB pronto para a Play Store.
