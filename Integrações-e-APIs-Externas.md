# Integrações e APIs Externas

Para tornar o portal dinâmico e fornecer dados atualizados aos usuários, o projeto conta com o consumo de serviços externos de dados.

## Seção de Surfe (Últimas Notícias)
A página de Surfe implementa o consumo de APIs REST de notícias para trazer novidades do cenário do surf mundial de forma automatizada.

### Detalhes Técnicos da Integração
* Objetivo: Alimentar a seção de novidades com os últimos acontecimentos do circuito mundial de surfe.
* Funcionamento: O script realiza requisições assíncronas para o endpoint configurado e renderiza dinamicamente as manchetes na interface do usuário.