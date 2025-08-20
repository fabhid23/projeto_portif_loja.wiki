Requisitos Funcionais:

1. Autenticação e Autorização:
    - O sistema deve permitir que usuários (administradores e clientes) façam login com nome de usuário e senha.
    - O sistema deve gerar um token JWT após o login bem-sucedido.
    - O sistema deve proteger rotas específicas, exigindo autenticação via token JWT.
    - O sistema deve implementar controle de acesso baseado em função (RBAC), permitindo que apenas administradores acessem funcionalidades de gerenciamento de produtos e categorias.
2. Gerenciamento de Produtos:
    - O sistema deve permitir a listagem de todos os produtos, com opções de busca por nome e filtragem por categoria.
    - O sistema deve permitir a visualização de detalhes de um produto específico.
    - O sistema deve permitir que administradores criem novos produtos, fornecendo nome, descrição, preço, estoque e categoria.
    - O sistema deve permitir que administradores atualizem informações de produtos existentes (preço e estoque).
    - O sistema deve permitir que administradores excluam produtos.
3. Gerenciamento de Categorias:
    - O sistema deve permitir a listagem de todas as categorias de produtos.
    - O sistema deve permitir que administradores criem novas categorias.
    - O sistema deve permitir que administradores excluam categorias, com a devida manipulação de produtos associados (ex: reatribuir para 'Uncategorized').
4. Interface do Usuário (Frontend):
    - O frontend deve exibir uma lista de produtos.
    - O frontend deve permitir que usuários pesquisem produtos e filtrem por categoria.
    - O frontend deve ter uma funcionalidade de login/logout.
    - O frontend deve exibir o total do carrinho de compras (embora a funcionalidade de carrinho não esteja totalmente implementada no backend, a UI já prevê isso).
    - O frontend deve exibir mensagens de boas-vindas para usuários logados.
Requisitos de Desempenho:

- Tempo de Resposta: O sistema deve responder às requisições do usuário em menos de 2 segundos  para 90% das operações e nenhuma requisição deve ultrapassar 5 segundos, especialmente para carregamento de páginas e operações de login/cadastro.
- Capacidade: O sistema deve suportar no mínimo 100 usuários simultâneos sem degradação perceptível do desempenho. Em 1 segundo tem 1 usuário e durante 298 segundos 100 usuários e em 1 segundo reduz a carga para 0
- Escalabilidade: A arquitetura do backend deve permitir a adição de mais recursos (servidores, bancos de dados) para lidar com um aumento futuro na carga de usuários e dados.
Requisitos de Segurança:

- Autenticação e Autorização: O sistema deve garantir que apenas usuários autenticados e autorizados possam acessar funcionalidades restritas (ex: gerenciamento de produtos no backend).
- Proteção de Dados: Dados sensíveis dos usuários (senhas, informações pessoais) devem ser armazenados de forma criptografada.
- Validação de Entrada: Todas as entradas do usuário (tanto no frontend quanto no backend) devem ser validadas para prevenir ataques como injeção de SQL e Cross-Site Scripting (XSS).
- HTTPS: Todas as comunicações entre o frontend e o backend devem ser realizadas via HTTPS para garantir a confidencialidade e integridade dos dados.
Requisitos de Usabilidade:

- Interface Intuitiva: A interface do usuário (frontend) deve ser fácil de usar e navegar, mesmo para usuários iniciantes.
- Feedback ao Usuário: O sistema deve fornecer feedback claro e imediato sobre as ações do usuário (ex: mensagens de sucesso/erro, indicadores de carregamento).
- Acessibilidade: O frontend deve ser projetado com princípios de acessibilidade em mente, para ser utilizável por pessoas com diferentes necessidades.
Requisitos de Confiabilidade:

- Disponibilidade: O sistema deve estar disponível 99,9% do tempo, excluindo janelas de manutenção programadas.
- Recuperação de Falhas: Em caso de falha (ex: queda do servidor), o sistema deve ser capaz de se recuperar rapidamente e restaurar o estado anterior dos dados.
- Tratamento de Erros: O sistema deve tratar erros de forma graciosa, exibindo mensagens informativas ao usuário e registrando os erros para depuração.
Requisitos de Manutenibilidade:

- Código Limpo e Modular: O código-fonte (frontend e backend) deve ser bem organizado, modular e seguir padrões de codificação para facilitar a manutenção e futuras modificações.
- Documentação: A documentação técnica (APIs, arquitetura, etc.) deve ser mantida atualizada para auxiliar no entendimento e manutenção do sistema.
- Testabilidade: O sistema deve ser projetado de forma a facilitar a escrita de testes automatizados (como já visto com Cypress para e2e).
Requisitos de Portabilidade:

- Compatibilidade de Navegador: O frontend deve ser compatível com os principais navegadores web (Chrome, Firefox, Safari, Edge).
- Independência de Plataforma (Backend): O backend deve ser capaz de ser implantado em diferentes ambientes de servidor (ex: Linux, Docker).
Requisitos de Compatibilidade:

- Integração: Se houver necessidade futura, o sistema deve ser capaz de se integrar com outros sistemas (ex: gateways de pagamento, sistemas de estoque).

    
Épico 1: Gerenciamento de Usuários e Autenticação
- Objetivo: Permitir que usuários se autentiquem no sistema e que suas permissões sejam gerenciadas para acesso a funcionalidades específicas.
- User Stories Relacionadas: US-001, US-006, US-007, US-013.

Épico 2: Gerenciamento de Produtos
- Objetivo: Fornecer funcionalidades completas para a administração e visualização de produtos no catálogo da loja.
- User Stories Relacionadas: US-002, US-003, US-004, US-005, US-008, US-009, US-010.

Épico 3: Gerenciamento de Categorias
- Objetivo: Permitir a criação, organização e manutenção de categorias para classificar os produtos.
- User Stories Relacionadas: US-011, US-012.

Épico 4: Interface do Usuário (Frontend)
- Objetivo: Desenvolver uma interface intuitiva e funcional para que os usuários possam interagir com a loja, visualizar produtos e realizar ações.
- User Stories Relacionadas: US-001, US-002, US-003, US-004, US-005, US-006 (todas as user stories que envolvem interação direta do usuário com a interface).

User Stories:

Perspectiva do Cliente:
- US-001: Login de Cliente
    - Como um cliente , eu quero fazer login no sistema para acessar funcionalidades personalizadas e realizar compras .
- US-002: Visualizar Produtos
    - Como um cliente , eu quero visualizar uma lista de produtos disponíveis para encontrar o que desejo comprar .
- US-003: Buscar Produtos
    - Como um cliente , eu quero buscar produtos por nome para encontrar rapidamente itens específicos .
- US-004: Filtrar Produtos por Categoria
    - Como um cliente , eu quero filtrar produtos por categoria para navegar por tipos específicos de itens .
- US-005: Visualizar Detalhes do Produto
    - Como um cliente , eu quero ver os detalhes de um produto específico para obter mais informações antes de decidir comprar .
- US-006: Logout de Cliente
    - Como um cliente , eu quero fazer logout do sistema para proteger minha conta e informações pessoais .

Perspectiva do Administrador:
- US-007: Login de Administrador
    - Como um administrador , eu quero fazer login no sistema para gerenciar produtos e categorias .
- US-008: Criar Novo Produto
    - Como um administrador , eu quero adicionar novos produtos ao catálogo para expandir a oferta da loja .
- US-009: Atualizar Produto Existente
    - Como um administrador , eu quero modificar o preço e o estoque de produtos existentes para manter as informações atualizadas .
- US-010: Excluir Produto
    - Como um administrador , eu quero remover produtos do catálogo para gerenciar itens descontinuados ou indisponíveis .
- US-011: Criar Nova Categoria
    - Como um administrador , eu quero adicionar novas categorias de produtos para organizar melhor o catálogo .
- US-012: Excluir Categoria
    - Como um administrador , eu quero remover categorias de produtos para manter a organização do catálogo relevante .
- US-013: Gerenciar Usuários (Implícito)
    - Como um administrador , eu quero gerenciar usuários e suas permissões para controlar o acesso ao sistema (baseado na existência de roles 'admin' e 'client', embora sem rotas explícitas de gerenciamento de usuários).


***

