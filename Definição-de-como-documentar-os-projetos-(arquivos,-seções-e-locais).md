Aqui definimos quais são os principais arquivos de documentação que precisamos ter nos projetos, as principais seções que esperamos e localização destes arquivos.

- **Todos os arquivos indicados nesta página wiki devem ficar na raiz do respectivo repositório.**
- O README.md (pt-br) deve sempre referenciar o README-en-US.md
- O README deve sempre referenciar os demais arquivos no mesmo idioma
- As imagens a serem utilizadas nos arquivos markdown listados abaixo devem ficar no diretório `.github/images` de cada projeto

## Arquivo esperados

- CODE_OF_CONDUCT.md
- CONTRIBUTING.md
- LICENSE.md
- README.md
- SUPPORT.md

e suas respectivas versões em inglês:

- CODE_OF_CONDUCT-en-US.md
- CONTRIBUTING-en-US.md
- LICENSE-en-US.md
- README-en-US.md
- SUPPORT-en-US.md

## Arquivos "fixos"

Alguns dos arquivos acima sempre devem ter o mesmo conteúdo, independente do repositório.

- CODE_OF_CONDUCT.md
- LICENSE.md
- SUPPORT.md

## Conteúdo dos arquivos "variáveis"

Os arquivos `CONTRIBUTING.md` e `README.md` podem variar entre repositório conforme a necessidade, mas precisam ter no mínimo as seguintes seções, respectivamente:

### README.md

#### Cabeçalho

```md
**Português (BR)** | [English (US)](/docs/README-en-US.md)

<p align="center">
  <a href="https://queridodiario.ok.org.br/sobre" target="_blank"> <img alt="Querido Diário" src=".github/images/querido-diario-logo.png" width="200">
  </a>
</p>
<p>
  <a href="https://www.catarse.me/queridodiario-okbr" target="_blank">
    <img alt="catarse" src="https://img.shields.io/badge/Catarse-Apoie%20o%20projeto-orange?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB2ZXJzaW9uPSIxLjIiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyIgdmlld0JveD0iMCAwIDMyNSA0NTUiIHdpZHRoPSIzMjUiIGhlaWdodD0iNDU1Ij4KCTx0aXRsZT5sb2dvLXYtY29yLXBvc2l0aXZvLWFpPC90aXRsZT4KCTxzdHlsZT4KCQkuczAgeyBmaWxsOiAjMTdhMzM4IH0gCgkJLnMxIHsgZmlsbDogIzdkYjkzZCB9IAoJCS5zMiB7IGZpbGw6ICNmMmJmMDAgfSAKCQkuczMgeyBmaWxsOiAjZjE5MTA2IH0gCgkJLnM0IHsgZmlsbDogI2VhNjYwYiB9IAoJCS5zNSB7IGZpbGw6ICNkZTMyODEgfSAKCTwvc3R5bGU+Cgk8ZyBpZD0iTGF5ZXIgMSI+CgkJPGcgaWQ9IiZsdDtHcm91cCZndDsiPgoJCQk8cGF0aCBpZD0iJmx0O1BhdGgmZ3Q7IiBjbGFzcz0iczAiIGQ9Im01Ni40IDI1Ni40cS0xLjggMy4xLTMuNCA2LjRjLTE1LjQgMzMuMS00LjcgNjMuMSAxNC44IDkyLjQgMTEuNiAxNy40IDguNiAzNi40LTEuOSA0Ny4zLTYgNi4zLTE0LjUgOS44LTIzLjIgOS43LTQuNSAwLTkuMS0wLjktMTMuNS0zLTYuMy0yLjktMTUuMS05LjEtMjIuMi0yOC43LTguOS0yNC4yLTkuMS01MS42IDIuNi03Ni44IDEwLjEtMjEuNiAyNi45LTM3LjggNDYuOC00Ny4zeiIvPgoJCQk8cGF0aCBpZD0iJmx0O1BhdGgmZ3Q7IiBjbGFzcz0iczEiIGQ9Im00Ni41IDMwNS44YzAuNSAyLjYgMSA1LjIgMS43IDcuOCAxMC41IDM4LjcgNDAuNyA1Ni41IDc3LjggNjcuNCAyMi4xIDYuNSAzMyAyNC43IDMxLjkgNDEuMi0wLjcgOS42LTUuMyAxOC41LTEyLjcgMjQuNi0zLjggMy4yLTguNCA1LjctMTMuNSA3LTcuNCAyLTE5LjIgMy0zOS4xLTguNC0yNC41LTE0LjItNDQuMS0zNy4yLTUyLTY2LjctNi44LTI1LjItNC4xLTUwLjggNS45LTcyLjl6Ii8+CgkJCTxwYXRoIGlkPSImbHQ7UGF0aCZndDsiIGNsYXNzPSJzMiIgZD0ibTczLjIgMzU0LjVjMi4yIDEuOCA0LjUgMy42IDYuOSA1LjMgMzYuMiAyNS4zIDc0LjMgMTguOSAxMTMuMiAxLjggMjMuMi0xMC4xIDQ1LjMtMi41IDU2IDEyLjIgNi4zIDguNiA4LjYgMTkuNCA2LjggMjkuNy0xIDUuNC0zLjEgMTAuNy02LjUgMTUuNS00LjggNi45LTE0IDE2LjEtMzguOSAyMC41LTMwLjcgNS40LTYzLjQtMC4xLTkwLjktMTkuNC0yMy42LTE2LjUtMzkuNC0zOS45LTQ2LjYtNjUuNnoiLz4KCQkJPHBhdGggaWQ9IiZsdDtQYXRoJmd0OyIgY2xhc3M9InMzIiBkPSJtMTMwLjEgMzc2LjZxNC43IDAuMSA5LjUtMC40YzQ4LjQtNC4zIDc2LTM2LjUgOTYuNy03OC41IDEyLjQtMjUgMzYuNC0zNC4xIDU1LjgtMjkuMyAxMS40IDIuOCAyMSAxMC4yIDI2LjcgMjAuMyAzIDUuMiA1IDExLjEgNS41IDE3LjYgMC45IDkuMi0wLjQgMjMuNC0xOC4zIDQ0LjctMjIgMjYuMy01My41IDQ0LjgtOTAuMyA0OC0zMS41IDIuOC02MS40LTUuOC04NS42LTIyLjR6Ii8+CgkJCTxwYXRoIGlkPSImbHQ7UGF0aCZndDsiIGNsYXNzPSJzNCIgZD0ibTE5My42IDM1NS4xYzIuNy0yLjIgNS4zLTQuNiA3LjgtNy4xIDM3LjctMzcuOCAzOC4xLTg0LjUgMjUuOS0xMzQuNS03LjItMjkuOCA2LjUtNTQuNSAyNi4zLTY0LjIgMTEuNS01LjYgMjQuOS02LjEgMzYuOC0xLjggNi4zIDIuMyAxMi4xIDUuOSAxNy4xIDExIDcuMiA3LjEgMTYuMiAyMC4xIDE2LjMgNTAuNiAwIDM3LjctMTMuNSA3NS42LTQyLjIgMTA0LjMtMjQuNiAyNC43LTU1LjkgMzguNi04OCA0MS43eiIvPgoJCQk8cGF0aCBpZD0iJmx0O1BhdGgmZ3Q7IiBjbGFzcz0iczUiIGQ9Im0yMzEuOSAyOTJjMC44LTQuNCAxLjQtOC45IDEuOC0xMy41IDYtNjkuMi0zMi42LTExNi04Ni41LTE1NS43LTMyLjItMjMuNi0zOS4xLTU5LjYtMjcuNS04NS44IDYuNy0xNS4zIDE5LjctMjcgMzUuMi0zMi42IDguMS0yLjkgMTctNC4yIDI2LjEtMy40IDEzLjIgMS4xIDMzIDYuNSA1OC42IDM2LjkgMzEuNSAzNy41IDQ5LjcgODYuNSA0NS4xIDEzOS4xLTMuOSA0NS4xLTIzLjQgODUuMS01Mi44IDExNXoiLz4KCQk8L2c+Cgk8L2c+Cjwvc3ZnPg==">
  </a>
  <a href="https://go.ok.org.br/discord" target="_blank">
    <img alt="Discord Invite" src="https://img.shields.io/badge/Discord-Entre%20no%20servidor-blue?style=for-the-badge&logo=discord" >
  </a>
</p>
```

#### Nome e descriçao do projeto
```md
# <NOME_DO_PROJETO>

<Descrição do projeto do repositório atual>
<Como ele se encaixa no contexto do projeto Querido Diário como um todo>

Conheça mais sobre as [tecnologias](https://queridodiario.ok.org.br/tecnologia) e a [história](https://queridodiario.ok.org.br/sobre) do projeto.

<mais informações necessárias>
```

#### Sumário

"Table of contents" da página (com possíveis links diretos para os demais arquivos obrigatórios e outros opcionais).

#### Como Contribuir
```md
Agradecemos por considerar contribuir com o Querido Diário! :tada:

Você encontra como fazê-lo no [CONTRIBUTING.md](/CONTRIBUTING.md)!

Além disso, consulte a [documentação do Querido Diário](https://docs.queridodiario.ok.org.br/pt-br/latest/) para te ajudar.
```

#### Suporte
```md
Ingresse em nosso [canal de comunidade](https://go.ok.org.br/discord) para trocas sobre os projetos, dúvidas, pedidos de ajuda com contribuição e conversar sobre inovação cívica em geral.
```

#### Open Knowledge Brasil
```md
<p>
  <a href="https://bsky.app/profile/ok.org.br" target="_blank">
    <img alt="Bluesky Follow" src="https://img.shields.io/badge/Bluesky-_-0285FF?style=for-the-badge&logo=bluesky">
  </a>
  <a href="https://www.instagram.com/openknowledgebrasil/" target="_blank">
    <img alt="Instagram Follow" src="https://img.shields.io/badge/Instagram-_-red?style=for-the-badge&logo=instagram">
  </a>
  <a href="https://www.linkedin.com/company/open-knowledge-brasil" target="_blank">
    <img alt="LinkedIn Follow" src="https://img.shields.io/badge/LinkedIn-_-9cf?style=for-the-badge&logo=linkedin">
  </a> 
  <a href="https://mastodon.social/@okbr" target="_blank">
    <img alt="Mastodon Follow" src="https://img.shields.io/badge/mastodon-_-6364FF?style=for-the-badge&logo=mastodon">
  </a>
</p>

A [Open Knowledge Brasil](https://ok.org.br/) é uma organização da sociedade civil sem fins lucrativos, cuja missão é utilizar e desenvolver ferramentas cívicas, projetos, análises de políticas públicas, jornalismo de dados para promover o conhecimento livre nos diversos campos da sociedade.

Todo o trabalho produzido pela OKBR está disponível livremente.
```

#### Código de Conduta
```md
Nossos projetos contam com um Código de Conduta que deve ser respeitado por todas as pessoas que se envolvam com o projeto.
Conheça nosso [Código de Conduta](/CODE_OF_CONDUCT.md)
```

#### Licença
```md
Código licenciado sob a [Licença MIT](/LICENSE.md).
```

### CONTRIBUTING.md

**Português (BR)** | [English (US)](/CONTRIBUTING-en-US.md)

O Querido Diário possui um [Guia para Contribuição](https://docs.queridodiario.ok.org.br/pt-br/latest/contribuindo/guia-de-contribuicao.html#contribuindo) principal que é relevante para todos os seus repositórios. Este guia traz informações gerais sobre como interagir com o projeto, o código de conduta que você adere ao contribuir, a lista de repositórios do ecossistema e as primeiras ações que você pode tomar. Recomendamos sua leitura antes de continuar.

Já leu? Então vamos às informações específicas deste repositório:

<!-- Mantenha apenas as seções que se aplicam ao repositório -->
- [Estrutura](#estrutura)
- [Arquitetura](#arquitetura) <!-- para repositórios de API/backend/serviços -->
- [Labels](#labels)
- [Como escolher uma issue para fazer](#como-escolher-uma-issue-para-fazer)
- [Como configurar o ambiente de desenvolvimento](#como-configurar-o-ambiente-de-desenvolvimento)
  - [Em Linux](#em-linux)
  - [Em Windows](#em-windows) <!-- incluir quando relevante -->
- [Formatação automática de código](#formatação-automática-de-código)
- [Testes](#testes)
- [Mantendo](#mantendo)



## Estrutura

<!-- Use esta seção para repositórios com estrutura de arquivos/diretórios relevante para quem vai contribuir.
     Omita em repositórios muito simples. -->

Uma breve descrição da estrutura do repositório:

| **Diretório** | **Descrição** |
| ------------- | ------------- |
| [`.github`](/.github) | Configurações do repositório para o GitHub |
| [`docs`](/docs) | Arquivos de documentação do repositório |
| [`src`](/src) | _[Descreva o diretório principal de código-fonte]_ |
<!-- Adicione ou remova linhas conforme a estrutura real do repositório -->



## Arquitetura

<!-- Use esta seção para repositórios de API, raspadores, backend ou serviços com componentes interdependentes.
     Omita em repositórios de ferramentas simples. -->

Consulte o [ARCHITECTURE.md](/ARCHITECTURE.md) do projeto para entender a estrutura e os componentes desta aplicação.



## Labels

<!-- Descreva as labels usadas para organizar as issues, com link para a listagem.
     Omita se o repositório não tiver uma taxonomia própria de labels. -->

As *issues* são marcadas com etiquetas (*labels*) para classificá-las quanto ao tipo e destacar diferentes aspectos de interesse. Navegar pela seção de [labels](https://github.com/okfn-brasil/[nome-do-repositorio]/labels) facilita encontrar uma *issue* mais do perfil do que gostaria de fazer.



## Como escolher uma issue para fazer

<!-- Oriente quem vai contribuir sobre como navegar e escolher issues, especialmente se houver
     diferentes tipos de tarefas com diferentes níveis de complexidade.
     Omita se as orientações do guia geral forem suficientes. -->

_[Descreva os tipos de tarefas disponíveis, suas complexidades e como encontrá-las. Indique quais labels identificam boas primeiras tarefas (`good first issue`) e tarefas mais avançadas.]_



## Como configurar o ambiente de desenvolvimento

<!-- Esta seção é obrigatória. O passo-a-passo abaixo é apenas um exemplo de estrutura —
     adapte os passos, comandos e subseções conforme as necessidades reais do projeto.
     Descreva brevemente as tecnologias principais antes dos passos. -->

_[Nome do repositório]_ é desenvolvido em _[linguagem/framework principal]_. Você pode conferir _[link para documentação relevante]_ para conhecer mais. Com _[pré-requisito]_ em seu computador, siga o passo-a-passo:

### Em Linux

1. Faça um fork deste repositório e, com o terminal aberto em um diretório de preferência no seu computador, clone-o e acesse o novo diretório criado:

```console
git clone <repositorio_fork>
cd [nome-do-repositorio]
```

2. _[Próximo passo de configuração — ex: criar ambiente virtual, instalar dependências, configurar containers, etc.]_

```console
[comando]
```

<!-- Continue numerando os passos até o ambiente estar pronto -->

N. Seu ambiente de desenvolvimento está pronto! 🎉

> **Atenção:** Estas etapas precisam ser executadas apenas na primeira vez. Depois disso, _[instrução para uso recorrente — ex: basta ativar o ambiente virtual]_.

### Em Windows

<!-- Inclua esta subseção quando o projeto for usado ou desenvolvido em Windows.
     Omita se o projeto for exclusivamente para Linux/WSL. -->

#### Pelo terminal do Windows

_[Instruções específicas para Windows, destacando diferenças em relação aos passos do Linux.]_

#### Utilizando WSL

_[Instrução para usar WSL e link para tutorial de instalação quando aplicável.]_



## Formatação automática de código

<!-- Descreva as ferramentas de formatação e lint usadas, como ativá-las e o que acontece na CI se o código
     não estiver formatado. Omita se o repositório não tiver ferramentas de formatação configuradas. -->

O projeto usa _[ferramenta — ex: Black, isort, ESLint]_ para formatar e verificar o estilo do código. A integração contínua (CI) falhará se seu código não estiver adequadamente formatado.

Se você seguiu as orientações de configuração do ambiente, o `pre-commit` cuidará da formatação automaticamente a cada `commit`. Caso queira verificar ou aplicar a formatação manualmente:

```console
make format   # aplica a formatação em todos os arquivos
make check    # apenas verifica sem aplicar
```

> **Observação:** `make` não é disponibilizado nativamente em Windows, sendo necessário instalá-lo separadamente.


## Testes

<!-- Descreva como executar os testes e verificar a cobertura.
     Omita apenas em repositórios muito simples sem suíte de testes. -->

Este projeto foi desenvolvido com foco em cobertura de testes. Não deveria haver mudanças sem testes correspondentes.

Para executar os testes:

```console
make test
```

Para verificar a cobertura de código:

```console
make coverage
```

<!-- Adicione observações específicas sobre o ambiente de testes quando necessário,
     como bancos de dados que precisam estar rodando, comandos para reinicialização, etc. -->



## Mantendo

As pessoas mantenedoras devem seguir as diretrizes do [Guia para Mantenedoras](https://docs.queridodiario.ok.org.br/pt-br/latest/contribuindo/guia-de-contribuicao.html#mantendo) do Querido Diário.

<!-- Adicione aqui orientações específicas para mantenedoras deste repositório, como:
     - Checklist de revisão de PRs
     - Critérios de qualidade específicos
     - Aspectos que vão além da checklist padrão
     Omita o bloco abaixo se as diretrizes gerais forem suficientes. -->