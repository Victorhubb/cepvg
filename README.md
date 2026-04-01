# Meu segundo projeto; Consulta de CEP.

Fiz um projeto com aplicação levemente mais complexa que o meu primeiro, este para consulta de CEP utilizando API externa.

O usuário digita um CEP e recebe as informações automaticamente, para isso usei novas ferramentas.
## Tecnologias utilizadas
 - HTML5
 - CSS3
 - JavaScript (Vanilla)
 - Node.js
 - Express

## Estrutura do projeto (a seguir exemplificação feita por IA)
cepvg/
│
├── node_modules/
├── public/
│   └── assets/
│       ├── css/
│       │   └── main.css
│       └── js/
│           └── main.js
│
├── pages/
│   └── index.html
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
└── server.js

## Como funciona
- O usuário digita um CEP no campo de busca
- Ao pressionar Enter, a aplicação automaticamente:
Remove caracteres inválidos(que não sejam números), valida o CEP (precisa ter 8 dígitos)
- Em seguida faz uma requisição para a API de CEP.
- Por último exibe o resultado na tela.

# Para executar o projeto:

- Instale as dependências "npm install"
- Iniciar o servidor "npm start"
- Abrir no navegador "http://localhost:3002"
- Para reiniciar e rodar "npm run dev"

## API utilizada
- ViaCEP (https://viacep.com.br⁠)

## Melhorias futuras
- Histórico de buscas