# Guia de Contribuição: Invicta HUB

Bem-vindo à equipa de desenvolvimento da **Invicta HUB**! Estamos entusiasmados por tê-lo a bordo para construir a infraestrutura tecnológica do nosso grupo empresarial (AGAR Construction, AGICO e Nord Invicta).

Este documento define as regras e processos que todos os desenvolvedores devem seguir para garantir que o nosso código é escalável, seguro e fácil de manter. Lembre-se: o nosso objetivo final (Exit Strategy) é construir empresas sólidas e auditáveis para uma futura venda. A qualidade do seu código e documentação é fundamental para esse objetivo.

## 1. Princípios de Desenvolvimento

Antes de escrever a primeira linha de código, por favor interiorize os nossos princípios:

1.  **Documentação First:** Todo o código, API e processo deve ser documentado em Markdown. Se não está documentado, não existe.
2.  **Modularidade:** Construa sistemas modulares. As empresas do grupo podem ser vendidas separadamente no futuro; os sistemas devem poder ser separados sem quebrar a infraestrutura.
3.  **Segurança e Compliance:** Trate todos os dados (especialmente dados de investidores da Nord Invicta e clientes da AGAR) com o máximo rigor de segurança (RGPD).
4.  **Tecnologias Standard:** Utilize as stacks aprovadas pela Invicta HUB (ex: React, Node.js, Python, PostgreSQL). Evite frameworks obscuras ou experimentais.
5.  **Single Source of Truth (SSOT):** Evite duplicar dados entre os sistemas das diferentes empresas.

## 2. Fluxo de Trabalho (Git Workflow)

Utilizamos um fluxo de trabalho baseado em *Feature Branches* e *Pull Requests*.

### 2.1. Branches

*   `main`: A branch principal. Contém apenas código estável e pronto para produção. **Nunca faça commits diretamente para a `main`.**
*   `feature/nome-da-feature`: Para desenvolver novas funcionalidades (ex: `feature/crm-login`).
*   `fix/nome-do-bug`: Para corrigir bugs (ex: `fix/calculo-tir-nord`).
*   `docs/nome-da-doc`: Para atualizações exclusivas de documentação.

### 2.2. Commits

*   Escreva mensagens de commit claras e descritivas em **Inglês**.
*   Use o formato convencional: `tipo(escopo): descrição curta`.
    *   Exemplos: `feat(auth): add JWT login`, `fix(api): resolve timeout issue`, `docs(readme): update setup instructions`.

## 3. Como Submeter um Pull Request (PR)

1.  Certifique-se de que a sua branch está atualizada com a `main` (`git pull origin main`).
2.  Faça push da sua branch para o repositório remoto.
3.  Abra um Pull Request no GitHub.
4.  Preencha o template de PR fornecido automaticamente. Descreva claramente o que foi feito, porquê e como testar.
5.  Associe o PR à *Issue* correspondente (ex: `Closes #12`).
6.  Aguarde a revisão de pelo menos um outro desenvolvedor ou do Gestor de Projeto (Caio Gregório).
7.  Após aprovação, o PR será feito *merge* (preferencialmente usando *Squash and Merge* para manter o histórico limpo).

## 4. Reportar Bugs e Sugerir Funcionalidades (Issues)

Utilize a aba "Issues" do GitHub para reportar bugs ou sugerir novas funcionalidades.

*   **Bugs:** Utilize o template de "Bug Report". Forneça o máximo de detalhes possível: passos para reproduzir, comportamento esperado vs. atual, screenshots e logs de erro.
*   **Funcionalidades:** Utilize o template de "Feature Request". Explique qual é o problema que a funcionalidade resolve e como ela se alinha com os objetivos de negócio da empresa em questão (AGAR, AGICO ou Nord Invicta).

## 5. Padrões de Código

*   **Idioma:** O código (variáveis, funções, classes, comentários no código) deve ser escrito em **Inglês**. A documentação de alto nível (README, Contexto, Manuais) deve ser escrita em **Português de Portugal (PT-PT)**.
*   **Linting e Formatação:** Siga as regras de linting e formatação definidas no projeto (ex: ESLint, Prettier, PEP 8). O código que não passar no CI/CD não será aceite.

Obrigado por contribuir para o sucesso da Invicta HUB!
