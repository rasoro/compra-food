# PRD — SaaS de Gestão de Delivery

**Versão:** 1.0  
**Status:** Documento inicial  
**Tipo:** Product Requirements Document (PRD)

---

# 1. Visão do produto

## 1.1. Resumo

O produto será uma plataforma SaaS multi-tenant que permitirá a estabelecimentos do segmento de alimentação criarem e gerenciarem suas próprias lojas de delivery.

Cada estabelecimento poderá cadastrar seus produtos, organizar categorias, configurar adicionais e opções de produtos, disponibilizar uma loja virtual por meio de um link público e receber pedidos diretamente dos clientes.

A plataforma oferecerá também um painel administrativo para gerenciamento de pedidos, clientes, pagamentos e atualização dos status dos pedidos.

O objetivo é oferecer uma solução simples e acessível para que pequenos e médios estabelecimentos tenham seu próprio canal de vendas online, sem depender exclusivamente de marketplaces.

## 1.2. Problema

Pequenos e médios estabelecimentos de alimentação frequentemente dependem de marketplaces ou processos manuais para receber pedidos.

Entre os principais problemas estão:

- Dependência de plataformas intermediárias.
- Custos e comissões sobre vendas.
- Falta de controle sobre o canal de vendas.
- Dificuldade para organizar produtos e adicionais.
- Pedidos recebidos por diferentes canais, sem centralização.
- Falta de uma experiência própria de compra para os clientes.
- Dificuldade para acompanhar o andamento dos pedidos.

## 1.3. Solução proposta

Disponibilizar uma plataforma na qual o estabelecimento possa:

1. Criar sua conta e cadastrar sua empresa.
2. Configurar sua loja de delivery.
3. Cadastrar categorias, produtos e adicionais.
4. Disponibilizar um link público para seus clientes.
5. Receber pedidos pelo próprio site.
6. Gerenciar pedidos em um painel administrativo.
7. Gerenciar clientes e consultar seu histórico de pedidos.
8. Registrar e acompanhar pagamentos.
9. Atualizar o andamento dos pedidos até a conclusão.

---

# 2. Objetivos do produto

## 2.1. Objetivos principais

- Permitir que estabelecimentos criem sua própria loja virtual de delivery.
- Centralizar o gerenciamento dos pedidos recebidos.
- Simplificar a administração de produtos, categorias e adicionais.
- Oferecer uma experiência de compra simples para os clientes.
- Permitir pagamentos online e pagamentos realizados na entrega.
- Reduzir a dependência de marketplaces.
- Oferecer uma plataforma escalável para diferentes estabelecimentos.

## 2.2. Indicadores de sucesso

| Indicador | Objetivo |
|---|---|
| Ativação de lojas | Lojas conseguem configurar e publicar sua loja |
| Conversão | Visitantes conseguem concluir pedidos |
| Disponibilidade | Loja e painel permanecem acessíveis |
| Confiabilidade | Pedidos não são duplicados ou perdidos |
| Usabilidade | Operadores conseguem gerenciar pedidos sem treinamento complexo |
| Retenção | Estabelecimentos continuam utilizando a plataforma |

As metas quantitativas serão definidas posteriormente, com base nos primeiros usuários e dados de utilização.

---

# 3. Público-alvo

## 3.1. Público principal

Estabelecimentos do segmento de alimentação que trabalham com delivery próprio, incluindo:

- Hamburguerias.
- Pizzarias.
- Lanchonetes.
- Restaurantes.
- Açaiterias.
- Docerias.
- Lojas de cookies.
- Sorveterias.
- Cafeterias.

## 3.2. Perfis de usuários

### Proprietário ou administrador

Responsável pela configuração e administração da loja.

Principais atividades:
- Configurar a empresa e a loja.
- Gerenciar usuários e permissões.
- Cadastrar produtos e categorias.
- Consultar pedidos e clientes.
- Configurar pagamentos e funcionamento da loja.

### Operador da loja

Responsável pela operação diária.

Principais atividades:
- Visualizar novos pedidos.
- Confirmar ou rejeitar pedidos.
- Atualizar status dos pedidos.
- Consultar informações dos clientes.
- Registrar pagamentos quando aplicável.

### Cliente final

Pessoa que acessa a loja pública para realizar um pedido.

Principais atividades:
- Visualizar produtos.
- Selecionar produtos e adicionais.
- Informar endereço de entrega.
- Escolher a forma de pagamento.
- Finalizar o pedido.
- Acompanhar o andamento do pedido.

---

# 4. Escopo do produto

## 4.1. Escopo do MVP

O MVP deverá contemplar os seguintes módulos:

1. Identidade e autenticação.
2. Gestão de empresas e multi-tenancy.
3. Gestão da loja.
4. Catálogo de produtos.
5. Categorias e grupos de opções.
6. Loja pública (storefront).
7. Carrinho e checkout.
8. Gestão de pedidos.
9. Gestão de pagamentos.
10. Gestão de clientes.
11. Gestão de status de entrega.
12. Acompanhamento público do pedido.

## 4.2. Fora do escopo do MVP

Os seguintes recursos não fazem parte da primeira versão:

- Cadastro e gerenciamento de entregadores.
- Aplicativo para entregadores.
- Atribuição de pedidos a entregadores.
- Rastreamento GPS.
- Otimização de rotas.
- Gestão de frota.
- Integração com marketplaces, como iFood.
- Gestão de estoque avançada.
- Emissão de notas fiscais.
- Programa de fidelidade.
- Cupons e campanhas promocionais avançadas.
- Relatórios financeiros avançados.
- Múltiplas lojas por empresa na interface comercial inicial.

**Observação sobre entregas:** a plataforma permitirá que a loja atualize manualmente o andamento da entrega. A logística será organizada pelo próprio estabelecimento, fora da plataforma.

---

# 5. Estrutura organizacional e multi-tenancy

## 5.1. Conceitos

A plataforma deverá separar três conceitos:

**Usuário:** pessoa que possui credenciais de acesso à plataforma.

**Empresa (Tenant):** organização responsável por uma operação comercial dentro da plataforma.

**Loja:** estabelecimento comercial pertencente a uma empresa.

Essa separação é importante para permitir que uma empresa tenha múltiplas lojas no futuro sem exigir uma mudança estrutural significativa.

## 5.2. Requisitos

- Um usuário poderá criar uma empresa.
- Um usuário poderá estar associado a uma ou mais empresas, conforme suas permissões.
- Uma empresa poderá possuir uma ou mais lojas no modelo de dados.
- No MVP comercial, cada empresa terá apenas uma loja ativa.
- Os dados de uma empresa deverão ser isolados dos dados de outras empresas.
- Usuários somente poderão acessar recursos das empresas às quais estão associados.
- As permissões deverão ser controladas por empresa.

## 5.3. Perfis de acesso

A plataforma deverá suportar, inicialmente:

- Proprietário.
- Administrador.
- Operador.

As permissões específicas de cada perfil serão definidas na especificação funcional de identidade e tenancy.

---

# 6. Requisitos funcionais

## 6.1. Identidade e autenticação

**RF-001:** O sistema deverá permitir o cadastro de usuários.

**RF-002:** O sistema deverá permitir autenticação por credenciais.

**RF-003:** O sistema deverá permitir encerramento de sessão.

**RF-004:** O sistema deverá permitir recuperação de senha.

**RF-005:** O sistema deverá permitir a criação de empresas.

**RF-006:** O sistema deverá permitir associação de usuários a empresas.

**RF-007:** O sistema deverá controlar permissões de acesso conforme o perfil do usuário.

**RF-008:** O sistema deverá impedir que usuários acessem dados de empresas às quais não possuem autorização.

## 6.2. Gestão da loja

**RF-009:** O sistema deverá permitir configurar os dados da loja.

**RF-010:** O sistema deverá permitir configurar nome, descrição, identidade visual e informações de contato.

**RF-011:** O sistema deverá permitir configurar endereço da loja.

**RF-012:** O sistema deverá permitir configurar horários de funcionamento.

**RF-013:** O sistema deverá permitir ativar ou desativar a loja.

**RF-014:** O sistema deverá permitir configurar o recebimento de pedidos.

**RF-015:** O sistema deverá permitir configurar informações e condições de entrega.

**RF-016:** O sistema deverá permitir configurar o valor da taxa de entrega.

**RF-017:** O sistema deverá permitir configurar regiões ou áreas atendidas pela loja, conforme as regras de entrega definidas pelo estabelecimento.

**RF-018:** O sistema deverá disponibilizar um endereço público exclusivo para cada loja.

## 6.3. Categorias e produtos

**RF-019:** O sistema deverá permitir cadastrar categorias de produtos.

**RF-020:** O sistema deverá permitir editar e excluir categorias.

**RF-021:** O sistema deverá permitir definir a ordem de exibição das categorias.

**RF-022:** O sistema deverá permitir cadastrar produtos.

**RF-023:** O sistema deverá permitir editar e excluir produtos.

**RF-024:** O sistema deverá permitir configurar nome, descrição, preço e imagem dos produtos.

**RF-025:** O sistema deverá permitir ativar ou desativar produtos.

**RF-026:** O sistema deverá permitir associar produtos a categorias.

**RF-027:** O sistema deverá permitir configurar a disponibilidade de produtos.

**RF-028:** O sistema deverá permitir criar grupos de opções e adicionais.

**RF-029:** O sistema deverá permitir configurar opções obrigatórias ou opcionais.

**RF-030:** O sistema deverá permitir configurar quantidade mínima e máxima de opções selecionáveis.

**RF-031:** O sistema deverá permitir definir preços adicionais para opções.

**RF-032:** O sistema deverá permitir associar grupos de opções aos produtos.

## 6.4. Loja pública

**RF-033:** O sistema deverá disponibilizar uma página pública para cada loja.

**RF-034:** O cliente deverá conseguir acessar a loja sem criar uma conta na plataforma.

**RF-035:** A loja deverá apresentar categorias e produtos disponíveis.

**RF-036:** A loja deverá apresentar imagens, descrições e preços dos produtos.

**RF-037:** O cliente deverá conseguir selecionar produtos e suas opções.

**RF-038:** O cliente deverá conseguir adicionar produtos ao carrinho.

**RF-039:** O cliente deverá conseguir alterar quantidades e remover itens do carrinho.

**RF-040:** O sistema deverá apresentar o resumo do pedido antes da finalização.

**RF-041:** O sistema deverá informar quando a loja estiver fechada ou temporariamente indisponível.

## 6.5. Carrinho e checkout

**RF-042:** O sistema deverá permitir que o cliente informe seus dados de contato.

**RF-043:** O sistema deverá permitir informar o endereço de entrega.

**RF-044:** O sistema deverá permitir informar uma referência ou observação para a entrega.

**RF-045:** O sistema deverá calcular o subtotal dos produtos.

**RF-046:** O sistema deverá calcular os valores adicionais dos produtos.

**RF-047:** O sistema deverá calcular a taxa de entrega conforme as regras da loja.

**RF-048:** O sistema deverá apresentar o valor total antes da confirmação.

**RF-049:** O sistema deverá permitir selecionar uma forma de pagamento disponível.

**RF-050:** O sistema deverá permitir concluir o pedido.

**RF-051:** O sistema deverá gerar um identificador público e seguro para acompanhamento do pedido.

## 6.6. Gestão de pedidos

**RF-052:** O sistema deverá disponibilizar um painel de pedidos para a loja.

**RF-053:** O sistema deverá apresentar novos pedidos recebidos.

**RF-054:** O sistema deverá permitir visualizar os detalhes de um pedido.

**RF-055:** O sistema deverá permitir aceitar ou rejeitar pedidos.

**RF-056:** O sistema deverá permitir atualizar o status de preparação.

**RF-057:** O sistema deverá permitir atualizar o status de entrega.

**RF-058:** O sistema deverá permitir consultar o histórico de pedidos.

**RF-059:** O sistema deverá permitir filtrar pedidos por status e período.

**RF-060:** O sistema deverá manter o histórico de alterações de status.

**RF-061:** O sistema deverá permitir registrar observações operacionais relacionadas ao pedido.

## 6.7. Gestão de pagamentos

**RF-062:** O sistema deverá permitir configurar formas de pagamento aceitas pela loja.

**RF-063:** O sistema deverá permitir pagamentos online.

**RF-064:** O sistema deverá permitir pagamentos realizados na entrega.

**RF-065:** O sistema deverá registrar o método de pagamento escolhido.

**RF-066:** O sistema deverá registrar o status do pagamento.

**RF-067:** O sistema deverá permitir registrar a confirmação de pagamentos realizados na entrega.

**RF-068:** O sistema deverá integrar-se a um provedor de pagamentos online.

**RF-069:** O sistema deverá processar notificações de pagamento do provedor.

**RF-070:** O sistema deverá permitir consultar o histórico de pagamentos relacionados a um pedido.

## 6.8. Gestão de clientes

**RF-071:** O sistema deverá cadastrar ou atualizar os dados do cliente a partir dos pedidos realizados.

**RF-072:** O sistema deverá permitir consultar clientes da loja.

**RF-073:** O sistema deverá permitir visualizar o histórico de pedidos de um cliente.

**RF-074:** O sistema deverá permitir consultar os dados de contato e endereços informados pelo cliente.

## 6.9. Gestão de entrega

**RF-075:** O sistema deverá permitir que a loja atualize manualmente o status da entrega.

**RF-076:** O sistema deverá permitir informar quando o pedido saiu para entrega.

**RF-077:** O sistema deverá permitir informar quando o pedido foi entregue.

**RF-078:** O sistema deverá permitir registrar falha na entrega.

**RF-079:** O sistema deverá permitir registrar observações relacionadas à entrega.

**RF-080:** O sistema deverá disponibilizar o status atualizado para acompanhamento pelo cliente.

A plataforma não deverá gerenciar entregadores nem controlar sua localização.

## 6.10. Acompanhamento público

**RF-081:** O sistema deverá disponibilizar uma página pública para acompanhamento do pedido.

**RF-082:** O cliente deverá conseguir consultar o andamento do pedido utilizando um link seguro.

**RF-083:** A página deverá apresentar o número do pedido e seu status atual.

**RF-084:** A página deverá apresentar atualizações relevantes do andamento do pedido.

**RF-085:** O sistema deverá impedir que o acesso ao acompanhamento exponha dados sensíveis do cliente.

---

# 7. Regras de negócio

## 7.1. Empresa e loja

**RN-001:** Toda loja deverá pertencer a uma empresa.

**RN-002:** Toda operação de dados deverá respeitar o isolamento entre empresas.

**RN-003:** No MVP, uma empresa poderá possuir apenas uma loja ativa na experiência comercial.

**RN-004:** O modelo de dados deverá permitir múltiplas lojas por empresa futuramente.

**RN-005:** Uma loja deverá possuir um identificador público exclusivo, como um slug.

## 7.2. Produtos e categorias

**RN-006:** Um produto deverá pertencer a uma loja.

**RN-007:** Uma categoria deverá pertencer a uma loja.

**RN-008:** Um produto somente poderá ser exibido na loja pública quando estiver ativo e disponível.

**RN-009:** Produtos indisponíveis não poderão ser adicionados a novos pedidos.

**RN-010:** As opções selecionadas deverão respeitar as quantidades mínimas e máximas configuradas.

**RN-011:** O preço do pedido deverá ser calculado com base nos preços e opções válidos no momento da confirmação.

## 7.3. Pedidos

**RN-012:** Todo pedido deverá pertencer a uma loja.

**RN-013:** Todo pedido deverá possuir um identificador único.

**RN-014:** O pedido deverá armazenar uma cópia dos dados relevantes dos produtos, preços e opções no momento da compra.

**RN-015:** Alterações posteriores no catálogo não deverão modificar pedidos já realizados.

**RN-016:** Um pedido deverá possuir um histórico de mudanças de status.

**RN-017:** Um pedido rejeitado ou cancelado não poderá avançar para etapas posteriores de preparação ou entrega.

**RN-018:** A loja deverá conseguir identificar pedidos novos e pedidos em andamento.

**RN-019:** O sistema deverá impedir a criação de pedidos duplicados em decorrência de reenvio da mesma solicitação de checkout.

## 7.4. Pagamentos

**RN-020:** Um pedido deverá possuir uma forma de pagamento selecionada.

**RN-021:** Um pagamento online deverá ser confirmado pelo provedor de pagamento ou por uma fonte confiável de confirmação.

**RN-022:** A confirmação de pagamento deverá ser idempotente.

**RN-023:** Pagamentos realizados na entrega deverão permanecer pendentes até que a loja registre sua confirmação.

**RN-024:** O pedido e o pagamento deverão possuir estados independentes, mas relacionados.

**RN-025:** O sistema não deverá considerar um pagamento online confirmado apenas porque o cliente retornou à página de sucesso do provedor.

## 7.5. Entrega

**RN-026:** A loja será responsável pela organização e execução da entrega.

**RN-027:** A plataforma somente registrará os estados operacionais informados pela loja.

**RN-028:** Um pedido somente poderá ser marcado como entregue após ter sido encaminhado para entrega, respeitando as transições de status permitidas.

**RN-029:** Falhas de entrega deverão ser registradas no histórico do pedido.

## 7.6. Segurança e privacidade

**RN-030:** Usuários não poderão consultar dados de outras empresas sem autorização.

**RN-031:** O link de acompanhamento deverá utilizar um token não previsível.

**RN-032:** Informações pessoais do cliente deverão ser protegidas.

**RN-033:** O sistema deverá seguir os princípios aplicáveis da LGPD.

**RN-034:** Senhas não poderão ser armazenadas em texto puro.

**RN-035:** Operações administrativas relevantes deverão possuir rastreabilidade.

---

# 8. Fluxos principais

## 8.1. Cadastro e configuração da loja

1. Usuário acessa a plataforma.
2. Realiza seu cadastro.
3. Cria uma empresa.
4. Configura sua loja.
5. Cadastra categorias.
6. Cadastra produtos e adicionais.
7. Configura pagamentos e condições de entrega.
8. Publica a loja.
9. Compartilha o link com seus clientes.

## 8.2. Realização de pedido

1. Cliente acessa o link público da loja.
2. Navega pelas categorias.
3. Seleciona produtos.
4. Configura opções e adicionais.
5. Adiciona produtos ao carrinho.
6. Informa seus dados e endereço.
7. Seleciona a forma de pagamento.
8. Confere o resumo.
9. Confirma o pedido.
10. Recebe um link para acompanhar o pedido.

## 8.3. Processamento do pedido pela loja

1. Loja recebe um novo pedido.
2. Operador visualiza os detalhes.
3. Pedido é aceito ou rejeitado.
4. Se aceito, entra em preparação.
5. Loja atualiza o status conforme a operação.
6. Quando estiver pronto, a loja registra que saiu para entrega.
7. Após a entrega, a loja marca o pedido como entregue.
8. Cliente acompanha as atualizações pelo link público.

---

# 9. Estados e ciclo de vida dos pedidos

Os estados deverão ser definidos de maneira explícita e controlada por transições válidas.

Estados iniciais propostos:

| Estado | Descrição |
|---|---|
| Aguardando confirmação | Pedido recebido e aguardando decisão da loja |
| Confirmado | Pedido aceito pela loja |
| Em preparação | Loja está preparando o pedido |
| Pronto | Pedido está pronto para sair |
| Saiu para entrega | Pedido está em processo de entrega |
| Entregue | Pedido foi entregue ao cliente |
| Rejeitado | Pedido não foi aceito pela loja |
| Cancelado | Pedido foi cancelado |
| Falha na entrega | Não foi possível concluir a entrega |

As transições permitidas, regras de cancelamento e tratamento de exceções serão detalhados na especificação funcional de gestão de pedidos.

---

# 10. Requisitos não funcionais

## 10.1. Segurança

- Autenticação e autorização obrigatórias nas áreas administrativas.
- Isolamento de dados por empresa.
- Proteção contra acesso indevido a recursos de outras empresas.
- Senhas armazenadas com algoritmo apropriado de hashing.
- Validação de entradas.
- Proteção contra ataques comuns em aplicações web.
- Controle de acesso baseado em permissões.
- Proteção dos endpoints públicos contra abuso.

## 10.2. Performance

- A loja pública deverá carregar rapidamente em dispositivos móveis.
- Consultas de catálogo deverão ser eficientes.
- O painel deverá apresentar pedidos recentes sem exigir recarregamento manual constante.
- Operações críticas deverão evitar consultas desnecessárias ao banco de dados.

Metas de latência e volume serão definidas após validação do MVP.

## 10.3. Disponibilidade e confiabilidade

- O sistema deverá preservar a integridade dos pedidos.
- Operações críticas deverão ser transacionais quando necessário.
- Integrações externas deverão possuir tratamento de falhas.
- Webhooks deverão suportar reprocessamento seguro.
- O sistema deverá registrar erros operacionais relevantes.

## 10.4. Escalabilidade

- A arquitetura deverá suportar crescimento no número de empresas e lojas.
- O modelo multi-tenant deverá evitar dependência de uma única empresa.
- A aplicação deverá permitir evolução incremental dos módulos.
- A arquitetura deverá permitir múltiplas lojas por empresa futuramente.

## 10.5. Usabilidade

- Interface administrativa simples e responsiva.
- Loja pública otimizada para dispositivos móveis.
- Fluxo de compra com poucas etapas.
- Estados dos pedidos apresentados de forma clara.
- Mensagens de erro compreensíveis.

## 10.6. Privacidade e LGPD

- Coletar somente os dados necessários à operação.
- Proteger dados pessoais e de endereço.
- Restringir o acesso a informações dos clientes.
- Definir políticas de retenção e exclusão de dados.
- Permitir atendimento aos direitos dos titulares conforme aplicável.

---

# 11. Arquitetura técnica de referência

A arquitetura técnica detalhada será definida nos planos de implementação das funcionalidades. Como direcionamento inicial, recomenda-se:

## 11.1. Backend

- Linguagem: Go.
- Arquitetura: monólito modular.
- API: REST.
- Banco de dados: PostgreSQL.
- Acesso a dados: SQLC.
- Migrações: ferramenta de migrations.
- Comunicação em tempo real: Server-Sent Events (SSE), quando aplicável.
- Documentação de API: OpenAPI.

## 11.2. Frontend

- React.
- TypeScript.
- Tailwind CSS.
- shadcn/ui.

A aplicação deverá possuir duas experiências principais:

- Painel administrativo da loja.
- Loja pública para clientes.

## 11.3. Infraestrutura

- Docker para ambiente de desenvolvimento e execução.
- PostgreSQL como banco de dados principal.
- Armazenamento de imagens em serviço compatível com S3.
- Provedor externo para pagamentos online.
- Logs estruturados.
- Monitoramento de erros e disponibilidade.

Redis e outros componentes de infraestrutura deverão ser adicionados somente quando houver necessidade concreta.

## 11.4. Organização arquitetural

O backend deverá ser organizado em módulos de domínio, mantendo responsabilidades separadas.

Módulos previstos:

- Identity.
- Tenancy.
- Store.
- Catalog.
- Customer.
- Cart.
- Order.
- Payment.
- Delivery.
- Storefront.

O módulo Delivery será responsável somente pelas informações e atualizações de status da entrega. Não deverá conter entidades ou funcionalidades de gestão de entregadores.

---

# 12. Estratégia de desenvolvimento

O produto deverá ser desenvolvido incrementalmente, utilizando especificações funcionais independentes.

Ordem inicial sugerida:

| Ordem | Spec | Objetivo |
|---|---|---|
| 001 | Identity & Tenancy | Usuários, autenticação, empresas e isolamento |
| 002 | Store Management | Configuração e gestão da loja |
| 003 | Product Catalog | Categorias, produtos e adicionais |
| 004 | Storefront | Página pública da loja |
| 005 | Cart & Checkout | Carrinho e finalização do pedido |
| 006 | Order Management | Recebimento e gestão dos pedidos |
| 007 | Payment Integration | Pagamentos online e na entrega |
| 008 | Delivery Management | Atualização manual dos status de entrega |
| 009 | Customer Tracking | Acompanhamento público dos pedidos |

A sequência poderá ser ajustada conforme dependências identificadas durante o planejamento.

Cada funcionalidade deverá passar por:

1. Especificação funcional.
2. Esclarecimento de requisitos.
3. Revisão e aprovação.
4. Planejamento técnico.
5. Geração de tarefas.
6. Análise de consistência.
7. Implementação.
8. Testes e validação.

---

# 13. Critérios de aceite do MVP

O MVP será considerado funcional quando:

- Um usuário conseguir criar uma conta.
- Um usuário conseguir criar e administrar uma empresa.
- Os dados de diferentes empresas estiverem isolados.
- Uma empresa conseguir configurar sua loja.
- A loja conseguir cadastrar categorias e produtos.
- A loja conseguir configurar adicionais e opções.
- A loja conseguir publicar seu link de vendas.
- Um cliente conseguir acessar a loja sem cadastro.
- Um cliente conseguir montar um carrinho e finalizar um pedido.
- O sistema conseguir registrar pedidos sem duplicidade por reenvio da mesma operação.
- A loja conseguir visualizar e gerenciar pedidos.
- O sistema conseguir registrar pagamentos online e na entrega.
- A loja conseguir atualizar manualmente o andamento da entrega.
- O cliente conseguir acompanhar seu pedido por um link seguro.
- O sistema preservar o histórico dos pedidos e suas alterações.
- A experiência funcionar adequadamente em dispositivos móveis.

---

# 14. Premissas e decisões pendentes

As seguintes premissas orientam o desenvolvimento inicial:

| Tema | Decisão atual |
|---|---|
| Segmento | Alimentação |
| Modelo de entrega | Entrega própria do estabelecimento |
| Gestão de entregadores | Fora do escopo |
| Pagamentos | Online e na entrega |
| Lojas por empresa | Uma no MVP; arquitetura preparada para múltiplas |
| Arquitetura | Monólito modular |
| Backend | Go |
| Frontend | React + TypeScript |
| Banco de dados | PostgreSQL |
| Interface | shadcn/ui + Tailwind |

Decisões que ainda precisam ser detalhadas nas respectivas specs:

- Provedor de pagamento online.
- Métodos de pagamento específicos aceitos.
- Regras de cálculo da taxa de entrega.
- Configuração de bairros, regiões ou raio de atendimento.
- Política de cancelamento e reembolso.
- Regras de funcionamento e agendamento de pedidos.
- Política de retenção de dados.
- Modelo de planos, cobrança e assinatura do SaaS.
- Regras de limites por plano.

Esses pontos não deverão ser tratados como requisitos já aprovados até que sejam definidos.

---

# 15. Princípios do produto

1. **Simplicidade operacional:** o sistema deverá facilitar a rotina dos estabelecimentos.
2. **Mobile first:** a experiência do cliente deverá priorizar dispositivos móveis.
3. **Segurança por padrão:** o isolamento entre empresas deverá ser garantido desde o início.
4. **Consistência dos dados:** pedidos e pagamentos deverão manter histórico confiável.
5. **Evolução incremental:** novas funcionalidades deverão ser incorporadas sem complexidade arquitetural desnecessária.
6. **Independência operacional:** o estabelecimento deverá controlar sua própria operação de vendas e entrega.
7. **Baixo custo operacional:** priorizar soluções simples e eficientes durante o MVP.

---

**Fim do documento.**