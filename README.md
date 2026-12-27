# Rede social para jogadores de League of Legends

Aplicativo para publicar, criar grupos e conversar com amigos, com visual inspirado no League of Legends. Foi desenvolvido entre fevereiro e setembro de 2023.

**Tecnologias:** TypeScript, React Native, Expo 47, Firebase, React Navigation e styled-components.

## O que o app faz

- **Conta:** cadastro por e-mail com verificação e login com Google ou Facebook.
- **Publicações:** texto, imagens e um arquivo anexo, com edição, exclusão e comentários.
- **Grupos:** nome, descrição, foto, regras, membros e publicações próprias.
- **Amigos:** busca de pessoas e pedidos de amizade.
- **Chat:** conversas entre amigos, atualizadas em tempo real.
- **Avisos:** uma aba para aceitar ou recusar pedidos de amizade e convites de grupo.
- **Perfil:** nome, `@`, descrição, foto e imagem de fundo.

A conexão com a API da Riot está preparada em `src/configs/riot.ts`, mas ainda não aparece em nenhuma tela.

## Como os dados são guardados

| Serviço do Firebase | Uso |
|---|---|
| Authentication | Contas e login |
| Cloud Firestore | Usuários, amigos e a lista de grupos e conversas de cada um |
| Realtime Database | Publicações, grupos, mensagens e avisos |
| Storage | Imagens e arquivos |

## Como executar

As chaves não ficam no repositório, então você precisa de um projeto próprio no [Firebase](https://console.firebase.google.com), com os quatro serviços da tabela ativados. Também são necessários Node.js, Yarn e o ambiente de desenvolvimento Android.

**1. Baixe o projeto e instale as dependências**

```bash
git clone https://github.com/ZeroPirata/MobileApp.git
cd MobileApp
yarn install
```

**2. Coloque os dados do seu projeto**

- `src/configs/firebase.ts`: configuração do app web
- `google-services.json` e `android/app/google-services.json`: arquivo do app Android
- `src/configs/google.ts` e `src/configs/facebook.ts`: identificadores de login, se for usar

**3. Compile e abra no Android**

```bash
yarn android
```

Nas próximas vezes, `yarn start` basta.

## Organização

| Pasta | Conteúdo |
|---|---|
| `src/screens/auth` | Login, cadastro e verificação de e-mail |
| `src/screens/tab` | Abas principais: início, perfil, chat, grupos, avisos e ajustes |
| `src/screens/app` | Telas de publicação, grupo, conversa e busca |
| `src/components` | Componentes reutilizados |
| `src/configs` | Firebase, logins e API da Riot |
| `src/utils` | Envio de arquivos, consultas e mensagens de erro |
