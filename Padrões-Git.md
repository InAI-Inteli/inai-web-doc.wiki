# Padrões de versionamento no com Git

## Branches

A priori, o padrão utilizado nos projetos da diretoria de web dev seguem um padrão customizado do famoso Github Flow, o qual está demonstrado na figura abaixo.

![image](https://github.com/InAI-Inteli/inai-web-doc/assets/86068797/83cc026c-d4aa-4585-b300-8426f5ac687a)

Sendo assim, tal padrão não tem como base a branch `main`, mas sim uma branch chamada `develop`. Tal branch é auxiliar, de modo que novas features e correções são lançadas nelas e depois - somente quando toda a rotina de testes for aceita - há um merge da develop para main, reiniciando o ciclo de desenvolvimento.

Nesse sentido, o padrão abordado pressupõe uma convenção de nomenclatura:

* **Adição de funcionalidades** - `feature/funcionalidade-x`. A título de exemplo, caso um desenvolvedor front-end faça um novo componente para a aplicação que sirva como botão principal, o nome da branch de desenvolvimento será: `feature/componente-botao-principal`;
* **Correção de erros** - `hotfix/funcionalidade-x`. Com base no exemplo acima, nesse caso, se outro desenvolvedor fosse corrigir um erro de renderização: `hotfix/componente-botao-principal`;
* **Documentação** - `docs/assunto-x`. Neste caso, se uma parte da documentação está sendo desenvolvida, o assunto específico abordado pelo desenvolvedor deve ser explicitado, bem como: `docs/relatorio-de-testes`

## Commits

O padrão de commits seguido pela equipe de desenvolvimento web foi estabelecido originalmente pelo Angular no '[Commit Message Guidelines](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)'. Todavia, será comum a utilização de apenas alguns dos tipos de commits, sendo eles:

* **docs**: Mudanças na documentação
* **feat**: Nova funcionalidade
* **fix**: Correção de bugs
* **refactor**: Refatoração de código (não adiciona funcionalidade nem corrige erro)
* **style**: Alteração na formatação do código
* **test**: Adição ou correção de testes

Ademais, o padrão de escrita de commits segue o modo verbal indicativo no tempo presente. Por exemplo, o commit a seguir demonstra uma adição de um componente ao front-end de uma aplicação:

`feat: **adiciona** componente para o botão principal`