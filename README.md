# Sistema de Gestão e Pedidos - Hamburgueria Artesanal (MVP)

**Autor:** Danilo Machado de Melo - IESTI 
**Disciplina:** ECOT11A - Laboratório de Engenharia de Software  
**Professor:** Dr. Edvard Martins de Oliveira

---

## 📌 Descrição do Projeto

Este repositório contém a **Prova de Conceito (MVP)** referente ao **Sistema de Gestão e Pedidos para Hamburgueria Artesanal**.

O objetivo principal é solucionar as falhas operacionais do atendimento manual via WhatsApp, disponibilizando um cardápio interativo com customização de lanches para os clientes e um painel digital para a cozinha (chapeiro) e para o caixa.

O projeto atinge o **Nível Intermediário de Complexidade** exigido no Roteiro do Projeto Final, contemplando:

- Autenticação e perfis (Cliente, Cozinha e Caixa).
- Interface gráfica com o fluxo central completo (Seleção, Customização, Carrinho e Pedido).
- Persistência dinâmica de dados local em formato JSON (`localStorage`), simulando operações CRUD.
- Atualização automática dos pedidos da cozinha por polling a cada 5 segundos.
- Alertas de alto contraste para personalizações importantes, como "EXTRA CHEDDAR".
- Painel de gestão para acompanhamento dos pedidos, finalização, cancelamento e controle dos valores recebidos.

---

## 🛠️ Stack Tecnológico Utilizado

- **Front-end:** HTML5, CSS3 nativo e JavaScript Vanilla (ES6+).
- **Persistência de Dados:** Web Storage API (`localStorage`).
- **Arquitetura:** Single Page Application (SPA) monolítica client-side.

---

## 🚀 Como Executar o Projeto Localmente

O sistema foi construído utilizando tecnologias web nativas, não necessitando da instalação de dependências ou servidores como Node.js, Python ou Apache.

### Passo a passo

1. Baixe ou clone este repositório para o seu computador.
2. Localize o arquivo `index.html`.
3. Abra o arquivo `index.html` em um navegador moderno, como Google Chrome, Microsoft Edge, Firefox, Brave ou Safari.

---

## 🧪 Como Testar o Fluxo Completo (Simulação em Paralelo)

Para testar o fluxo entre Cliente, Cozinha e Caixa:

1. Abra três abas ou janelas do navegador utilizando o mesmo arquivo `index.html`.

### Aba 1 — Cliente

1. Acesse a opção **Área do Cliente**.
2. Preencha o nome completo e o telefone.
3. Escolha a modalidade do pedido: **Retirada no Balcão** ou **Delivery**.
4. Caso escolha Delivery, informe o endereço completo e aceite os termos de uso e a política de privacidade.
5. Monte seu lanche, selecionando as personalizações desejadas. Por exemplo, marque a opção *Extra Cheddar (+R$ 4,00)*.
6. Clique em **+ Adicionar** para incluir o produto no carrinho.
7. Confira os itens, as personalizações e o valor total.
8. Clique em **Confirmar e Enviar Pedido**.

Após a confirmação, o sistema registra o pedido no `localStorage`, atribui um identificador e define seu status inicial como `RECEBIDO`.

### Aba 2 — Cozinha

1. Selecione a opção **Equipe Interna**.
2. Faça login com as seguintes credenciais:
   - **Usuário:** `cozinha`
   - **Senha:** `123`
3. Observe que o pedido enviado pela Aba 1 aparecerá no painel da cozinha em até 5 segundos.
4. Confira o número do pedido, o nome do cliente, a modalidade e os itens solicitados.
5. Caso existam personalizações, elas serão destacadas em vermelho, em letras maiúsculas e negrito, com o aviso **ATENÇÃO**.
6. Clique em **Iniciar Preparo** para alterar o status do pedido para `EM PREPARO`.
7. Quando o preparo terminar, clique em **Marcar como PRONTO**.

Ao ser marcado como `PRONTO`, o pedido deixa de aparecer na fila ativa da cozinha e fica disponível para acompanhamento no painel do caixa.

### Aba 3 — Caixa e Gestão

1. Selecione a opção **Equipe Interna**.
2. Faça login com as seguintes credenciais:
   - **Usuário:** `caixa`
   - **Senha:** `123`
3. Após entrar, será exibido o **Painel do Caixa & Gestão**, que apresenta os pedidos registrados no sistema.
4. Localize o pedido enviado pela Aba 1 e processado pela Aba 2. Caso a alteração de status ainda não esteja visível, clique em **Atualizar Lista** para recarregar as informações.
5. Confira os dados apresentados na tabela:
   - **ID:** identificador do pedido.
   - **Cliente:** nome e telefone de contato.
   - **Modalidade:** retirada no balcão ou delivery.
   - **Total:** valor completo do pedido, incluindo os adicionais.
   - **Status:** situação atual do pedido.
   - **Ações:** botões para finalizar ou cancelar o pedido.
6. Para pedidos na modalidade Delivery, o sistema também exibe o endereço de entrega.
7. Quando o pedido estiver pronto para ser concluído, clique em **Finalizar**. O status será alterado para `ENTREGUE`.
8. Observe o campo **Total Recebido (Entregues)**, que será atualizado considerando somente os pedidos com status `ENTREGUE`.
9. Caso seja necessário cancelar um pedido, clique em **Cancelar**. O status será alterado para `CANCELADO`, e o valor desse pedido não será incluído no total recebido.
10. O botão **Atualizar Lista** permite atualizar manualmente as informações exibidas no painel.

**Atenção:** o painel do caixa não possui atualização automática por polling. Para visualizar alterações feitas em outra aba, utilize o botão **Atualizar Lista**.

O botão **Zerar Caixa** permite apagar todos os pedidos armazenados no sistema após uma confirmação. Essa ação não pode ser desfeita e deve ser utilizada com cuidado durante os testes.

---

## 🔄 Fluxo de Status dos Pedidos

Os pedidos seguem o fluxo de estados abaixo:

`RECEBIDO` → `EM PREPARO` → `PRONTO` → `ENTREGUE`

Também é possível cancelar um pedido, alterando seu status para `CANCELADO`.

- **RECEBIDO:** pedido enviado pelo cliente e aguardando o início do preparo.
- **EM PREPARO:** pedido que está sendo preparado pela cozinha.
- **PRONTO:** pedido cujo preparo foi concluído.
- **ENTREGUE:** pedido finalizado pelo caixa, contabilizado no total recebido.
- **CANCELADO:** pedido cancelado, não contabilizado no total recebido.

---

## 🔐 Credenciais de Teste

| Perfil | Usuário | Senha |
|---|---|---|
| Cozinha | `cozinha` | `123` |
| Caixa | `caixa` | `123` |

O acesso do cliente é realizado mediante preenchimento dos dados solicitados no formulário inicial.

---

## ⚠️ Limitações do MVP

- Os dados são armazenados localmente por meio do `localStorage`.
- O sistema não utiliza um banco de dados centralizado ou um servidor de aplicação.
- A sincronização foi concebida para testes no mesmo navegador e dispositivo. O sistema não garante compartilhamento de pedidos entre computadores diferentes.
- A cozinha atualiza seus pedidos automaticamente a cada 5 segundos, enquanto o caixa utiliza atualização manual.
- As credenciais internas são demonstrativas e não representam um mecanismo de autenticação seguro para uso em produção.
- A limpeza do caixa apaga todos os pedidos registrados no armazenamento local.

Essas limitações são compatíveis com o objetivo do projeto: demonstrar os principais fluxos de pedidos, preparação e gestão em uma Prova de Conceito (MVP).

---

## ✅ Conclusão

O Sistema de Gestão e Pedidos para Hamburgueria Artesanal demonstra como tecnologias web nativas podem organizar o fluxo operacional de uma hamburgueria, desde a escolha e personalização dos produtos pelo cliente até o preparo na cozinha e a finalização pelo caixa.

A divisão das interfaces por perfil facilita o acompanhamento dos pedidos, enquanto a persistência local permite simular o armazenamento dos dados e a comunicação entre as etapas do processo.

O projeto atende à proposta de um MVP funcional, servindo como base para futuras melhorias, como integração com banco de dados, autenticação segura, sincronização entre dispositivos e atualização automática do painel do caixa.
