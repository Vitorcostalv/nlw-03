# Happy | NLW #03

Projeto de estudo baseado na terceira Next Level Week da Rocketseat (2020). A proposta do Happy é apresentar instituições de acolhimento num mapa, exibir detalhes de visitas e cadastrar novas instituições. O código está separado em três aplicações.

| Pasta | Stack |
| --- | --- |
| [server/](server/) | Node.js, TypeScript, Express, TypeORM, SQLite, Multer e Yup |
| [web/](web/) | React 16, TypeScript, React Router e Leaflet |
| [mobile/](mobile/) | React Native, Expo SDK 39, TypeScript e mapas |

## Execução histórica em desenvolvimento

As dependências são de 2020. Use um ambiente isolado com versões compatíveis de Node e Yarn Classic; os arquivos `yarn.lock` registram as dependências. Não há garantia de instalação nos runtimes mais recentes.

Backend (terminal na raiz do repositório):

```sh
cd server
yarn install --frozen-lockfile
yarn typeorm migration:run
yarn dev:server
```

A API escuta na porta 3333; o SQLite é local. As rotas são `GET /orphanages`, `GET /orphanages/:id` e `POST /orphanages` (upload de imagens). Use apenas registros fictícios.

Em outro terminal:

```sh
cd web
yarn install --frozen-lockfile
yarn start
```

Para o protótipo mobile:

```sh
cd mobile
yarn install --frozen-lockfile
yarn start
```

O Expo SDK 39 precisa de ferramentas compatíveis com aquela versão; o cliente Expo Go atual pode não funcionar.

## Estado e limites

As interfaces web/mobile contêm telas de mapa, detalhes e cadastro; parte dos dados é demonstrativa e a integração ponta a ponta com a API não está completa. Mapas externos dependem da disponibilidade dos respectivos serviços e de configuração própria. Não utilize dados pessoais reais nem exponha esta API de estudo à internet: não há autenticação nessa versão. Comandos conferidos pelos manifests do projeto, sem validar instalação ou execução nesta revisão de documentação.

## Créditos

Projeto original: **Rocketseat**, Next Level Week #03. Preserve o aviso de copyright de 2020 e a [licença MIT](LICENSE.md).
