# LifeHub

Aplicativo web para organizar tarefas e acompanhar entradas, despesas e orçamento mensal.

## Executar localmente

O LifeHub é um site estático. Para executá-lo no próprio computador, inicie um servidor local:

- **Windows:** execute `init.bat` na pasta do projeto. O script usa Node.js ou, como alternativa, Python 3.
- **Windows, macOS ou Linux:** com Node.js instalado, abra um terminal na pasta do projeto e execute:

  ```sh
  node server.js
  ```

Depois que o servidor iniciar, abra [http://localhost:8000/](http://localhost:8000/) **no mesmo dispositivo em que o servidor está rodando**. Esse endereço só funciona enquanto o servidor estiver ativo; para encerrá-lo, pressione `Ctrl+C` no terminal.

### Abrir em outro dispositivo na mesma rede

1. Deixe o servidor rodando no computador.
2. Conecte o celular ou outro dispositivo à mesma rede Wi-Fi.
3. No dispositivo, abra o endereço de IP local do computador, na porta `8000` (por exemplo, `http://192.168.0.20:8000/`). No Windows, o `init.bat` mostra os endereços disponíveis.
4. Se o Windows solicitar, permita o acesso em redes privadas.

`localhost` sempre aponta para o dispositivo que está usando o navegador. O acesso por IP só funciona na rede local; não configure redirecionamento da porta do roteador para a internet.

## Publicar e obter um link pelo GitHub

O Git guarda e compartilha o código, mas não publica o site sozinho. Para criar um link que abra pela internet, publique o projeto no GitHub e ative o GitHub Pages:

1. Envie os arquivos do projeto para um repositório no GitHub.
2. No repositório, acesse **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch que contém os arquivos (por exemplo, `main`) e a pasta `/(root)`, depois salve.
5. Quando a publicação terminar, o GitHub mostrará o link do site, normalmente:

   `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`

Esse link abre a página inicial. As outras telas ficam disponíveis em:

- `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/app.html`
- `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/fnanceiro.html`

## Sobre os dados

As tarefas e os dados financeiros ficam salvos no armazenamento local do navegador. Eles não são enviados ao GitHub e não são sincronizados entre dispositivos; o celular e o computador terão dados separados.
