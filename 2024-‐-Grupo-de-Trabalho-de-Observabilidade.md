- **Data de início**: 27/02/2024
- **Data de encerramento**: 20/12/2024
- **Canais de interação**:
  - [Discord](https://go.ok.org.br/discord) - Trocas, dúvidas e reuniões
  - [Quadro de tarefas](https://github.com/orgs/okfn-brasil/projects/31/views/1) - Acompanhamento de issues e PRs
  - Esta wiki - Registro de atas e documentação para sincronização/onboarding
- **Reuniões**: Terças às 18h (semanalmente ou quinzenalmente, dependendo da fase do GT)

## Descrição

Neste Grupo de Trabalho temos como objetivo construir a pilha de observabilidade do QD focada em métricas, rastreamento e logs. Apenas tecnologias de código aberto serão usadas como [OpenTelemetry](https://opentelemetry.io/), [Grafana](https://grafana.com/) e [Prometheus](https://prometheus.io/). Idealmente, toda a arquitetura de produção do QD deve ser coberta, mas as prioridades são: [API](https://github.com/okfn-brasil/querido-diario-api/) e [processamento de dados](https://github.com/okfn-brasil/querido-diario-data-processing/).

### Metas

O desenvolvimento da atividade tem como metas:

1. Desenvolver prova de conceito de pilha de observabilidade usando a API;
2. Colocar em produção um MVP desta pilha;
3. Cobrir monitoramento da API e do processamento de dados;
4. Cobrir outras etapas da arquitetura como: backend, raspadores e frontend.

### Requisitos mínimos

**API**

Rastreamento por endpoints, capturando especialmente requisições a bancos. Logs da aplicação nível INFO+.

Métricas:
- N de requisições recebidas total
- N de requisições por endpoint
- Tamanho da resposta
- Tempo de resposta

## Formato

O GT ocorre principalmente de forma assíncrona, por meio dos canais de interação listados acima. Porém, videochamadas também acontecem para onboarding e sincronização.

No início do GT teremos pelo menos três conversas semanalmente para:

1. Apresentar o GT - para nos apresentarmos, conhecermos as pessoas que querem contribuir e propôr o formato da atividade;
2. Onboarding da API - para nivelar o conhecimento sobre a primeira base de código que será monitorada;
3. Apresentar uma demonstração de projeto de observabilidade - para nivelar o conhecimento sobre algumas ferramentas.

Após as conversas iniciais, a rotina de conversas passa a ser principalmente quinzenal, onde são acompanhadas as issues e PRs. Eventualmente, onboardings para outros repositórios também serão necessários e serão agendados na medida que a etapa anterior estiver próxima de ser finalizada.

## Referências

* Grafana
  * [Começando com o Grafana (inglês)](https://grafana.com/go/webinar/getting-started-with-grafana-dashboard-design/?pg=webinar-building-advanced-grafana-dashboards&plcmt=body-txt): um conteúdo introdutório sobre como desenhar dashboards no Grafana e seguir melhores práticas.

* FastApi
  * [FastApi do Zero! (livro online)](https://fastapidozero.dunossauro.com/): Curso com o objetivo de facilitar o aprendizado e desenvolvimento de APIs usando o FastAPI.

* Observabilidade
  * [Playlist "Observabilidade com OpenTelemetry e Python"](https://www.youtube.com/playlist?list=PLOQgLBuj2-3IL2SzHv1CHaBBHJEvHZE0m)
     * [Live de Python: Introdução à Observabilidade](https://www.youtube.com/live/9mifCIFhtIQ?si=zAx82X9d2p9Rd2TS): Uma introdução abrangente sobre os conceitos de observabilidade.
  * [Observabilidade de APIs na prática (video)](https://www.youtube.com/watch?v=bSU_O9JAibs&ab_channel=FullCycle): Master class com Elton Mineto sobre observabilidade de apis.
 
## Atas


<details>
  <summary>18/12/2024 - Ata da reunião de mantenedoras </summary>

### Ata da reunião de mantenedoras - 18/12/2024

Presentes:
 - Giulio (@ogecece)
 - Moisés (@moisesmsa)
 - Juliana Trevine (@trevineju)
 - Guima (@lguima)
 - JReagle (@jreagle)

Pauta:
 - Como cada pessoa está na equipe do QD (< 10 min) [Giulio + individual]
 - Panorama de como a equipe já se organizou (< 10 min) [Giulio]
 - Como desejamos nos organizar (< 30 min) [livre]

#### Tópicos

##### Como cada pessoa entrou na equipe do QD

Giulio
- Como entrou: começou a contribuir em 2019, se tornou mantenedor em 2020 e líder técnico / product owner em 2021
- Papel atual: líder técnico / product owner
- Responsabilidades atuais: o que precisar, mas principalmente direcionamentos para contribuição e manutenção do processamento e backend do projeto; auxiliar na definição dos próximos passos do projeto

Juliana
- Como entrou: em 2019, como Embaixadora de Inovação Cívica da OKBR (voluntária) e, em 2021, para a equipe da OKBR. Começou a tocar no código do QD em 2022 com documentação/raspadores.
- Papel atual: mantenedora de raspadores e documentação
- Responsabilidades atuais: interação com comunidade e código do QD; desenvolvimento de raspadores e documentação; desenvolvimento do novo modelo de dados do QD; avaliação do desenvolvimento de outras pessoas em raspadores e documentação; auxiliar na definição dos próximos passos do projeto

Moita
- Como entrou: conheceu o projeto na Hacktoberfest de 2023, se tornou mantenedor por meio da trilha de frontend em 2024
- Papel atual: mantenedor de frontend
- Responsabilidades atuais: interação com comunidade e código do frontend; desenvolvimento de novas funcionalidades; avaliação do desenvolvimento de outras pessoas; auxiliar na definição dos próximos passos do projeto

Guima
- Como entrou: conheceu o projeto pela Serenata em 2022, se tornou mantenedor de frontend em 2023
- Papel atual: mantenedor de frontend
- Responsabilidades atuais: interação com comunidade e código do frontend; desenvolvimento de novas funcionalidades; avaliação do desenvolvimento de outras pessoas; auxiliar na definição dos próximos passos do projeto

JReagle
- Como entrou: 
- Papel atual: mantenedor de raspadores (triagem)
- Responsabilidades atuais: interação com comunidade e código de raspadores; avaliação de raspadores-padrão desenvolvidos por outras pessoas; auxiliar na definição dos próximos passos do projeto

##### Panorama de como a equipe já se organizou

1. Uso de issues e milestones no Github
2. Grupo do QD no Telegram
3. Chats privados (!)
4. Servidor do Discord
5. Reunião mensal de mantenedoras
6. Quadro de tarefas do Github
7. Roadmap do QD
8. Wiki da comunidade
9. E agora como estamos?

##### Como desejamos nos organizar

Definição, realinhamento e compartilhamento de prioridades do projeto
- Quadro de tarefas geral do QD, podendo filtrar por frente
- Roadmap do QD gerido pelas pessoas mantenedoras
- Github Discussions para sugerir ideias, melhorias, próximos passos e priorizações

Canais de comunicação (terminar pauta em 2025)
- Por enquanto, segue o discord

Liberdades e regrinhas da equipe para a equipe e para a comunidade (terminar pauta em 2025)
- Por enquanto, segue sem pisar no pé do amiguinho, evitar deixar outras pessoas mantenedoras no vácuo é desejável, mas, se ninguém estiver com tempo, cada pessoa mantenedora tem autonomia para fazer as mudanças que julga necessárias (e se der problema, revertê-las)

</details>


<details>
  <summary>04/06/2024 - GT de Observabilidade</summary>

### GT de Observabilidade - 04/06/2024

Presentes:
 - Giulio
 - Gabriel Oliveira

Pauta:
 - Sincronização (60 min) [Giulio]

#### Tópicos

##### Sincronização

Continuação do [PR](https://github.com/okfn-brasil/querido-diario-api/pull/71).

</details>

<details>
  <summary>21/05/2024 - GT de Observabilidade</summary>

### GT de Observabilidade - 21/05/2024

Presentes:
 - Giulio Carvalho
 - Rebeca Almeida

Pauta:
 - Sincronização (60 min) [Giulio]

#### Tópicos

##### Sincronização

Continuação do [PR](https://github.com/okfn-brasil/querido-diario-api/pull/71).

</details>

<details>
  <summary>07/05/2024 - GT de Observabilidade</summary>

### GT de Observabilidade - 07/05/2024

Presentes:
 - Giulio
 - Juliana
 - Rebeca

Pauta:
 - Sincronização (60 min) [Giulio]

#### Links

 - [Instalando container Loki](https://grafana.com/docs/loki/latest/setup/install/docker/)
 - [Conectando OTel Collector -> Loki](https://grafana.com/docs/loki/latest/send-data/otel/)
 - [Conectando Loki -> Grafana](https://grafana.com/docs/grafana/latest/datasources/loki/#configure-the-datasource-with-provisioning)

#### Tópicos

##### Sincronização

[PR #70](https://github.com/okfn-brasil/querido-diario-api/pull/70) foi mesclado na branch `dev`. Não foi feito rebase pois será feito ao final da infra de logs.

Próximo desafio: configurar Loki e Grafana.

#### Decisões

 - [PR #71](https://github.com/okfn-brasil/querido-diario-api/pull/71) foi aberto para configuração inicial do Loki e Grafana 
 - Próximo passo é configurar novos logs por endpoint, uso de autenticação, variáveis de ambiente e documentação

</details>

<details>
  <summary>23/04/2024 - GT de Observabilidade</summary>

### GT de Observabilidade - 23/04/2024

Presentes:
 - Giulio
 - Paulo Nascimento
 - Luísa Coelho

Pauta:
 - Sincronização (60 min) [Giulio]

#### Links

 - [L1](https://exemplo1.ok.org.br)
 - [L2](https://exemplo2.ok.org.br)

#### Tópicos

##### Sincronização

Continuamos o [PR da configuração do OTel Collector para logs](https://github.com/okfn-brasil/querido-diario-api/pull/70). Resolvemos o problema de configuração dos logs e métricas, agora falta resolver o problema do nível de log.

#### Decisões

 - Quem conseguir resolver o problema do nível de log vai avisar no canal

</details>

<details>
  <summary>09/04/2024 - GT de Observabilidade</summary>

### GT de Observabilidade - 09/04/2024

Presentes:
 - Giulio 
 - Rebeca

Pauta:
 - Sincronização (60 min) [Giulio]

#### Links

 - 

#### Tópicos

##### Sincronização

[PR](https://github.com/okfn-brasil/querido-diario-api/pull/70) foi aberto para configuração do OTel Collector.


#### Decisões

 - Continuaremos a implementação assincronamente. Próxima reunião daqui a 15 dias

</details>

<details>
  <summary>02/04/2024 - GT de Observabilidade</summary>

### GT de Observabilidade - 02/04/2024

Presentes:
 - Giulio
 - Juliana
 - Luísa Coelho
 - Paulo Nascimento
 - 

Pauta:
 - Dúvidas iniciais: Iremos usar Open Telemetry Collector para armazenar as métricas;
 - Dúvidas iniciais: O podman que acessa cada um dos Dockerfiles e permite a entrada nas portas;
 - Repositório: https://github.com/okfn-brasil/querido-diario-api
 - Pontapé inicial da issue #69 da API (120 min) [Giulio]

#### Links


 - https://opentelemetry.io/docs/languages/python/automatic/logs-example/
 - https://opentelemetry.io/docs/collector/installation/
 - https://opentelemetry.io/docs/collector/configuration/
 - https://opentelemetry.io/docs/languages/python/getting-started/
 - https://docs.python.org/3/library/logging.html

#### Tópicos

##### Pontapé inicial da issue #69 da API

[Gravação](https://drive.google.com/file/d/1eHbaDlXhE77VTbQBx4p-1h9THmAdWaW-/view?usp=drive_link)

- *Paulo irá colocar timestamps aqui a medida que for assistindo a gravação*


#### Decisões

 - Giulio sobe código para a branch `dev` para que outras pessoas possam continuar a partir dali
 - Próximo passo é fazer com que os logs que estão sendo exportados para o console pelo opentelemetry sejam exportados para o otel-collector (importante que possamos verificar que de fato estão sendo exportados para o otel-collector, então, também documentar como fazer isso)
 - Também é necessário verificar se os logs de nível INFO não estão aparecendo nos exports do otel por conta de configuração de logs do otel ou do python
 - Quaisquer avanços (ou dúvidas) por qualquer pessoa será relatado na thread "[API] Desenvolvimento inicial da infra de logs" do canal `#qd-observabilidade`
 - Na próxima sincronização vamos conferir se já temos o otel-collector recebendo os dados exportados

</details>

<details>
  <summary>26/03/2024 - GT de Observabilidade</summary>

### GT de Observabilidade - 26/03/2024

Presentes:
 - Giulio
 - Luísa
 - Juliana
 - Paulo Nascimento
 - Hylan Silva

Pauta:
 - Sincronização e organização de tarefas (60 min) [Giulio]

#### Links

 - [Issue de monitoramento de logs da API](https://github.com/okfn-brasil/querido-diario-api/issues/69)

#### Tópicos

##### Sincronização e organização de tarefas

- Foi apresentada a issue [#69](https://github.com/okfn-brasil/querido-diario-api/issues/69) da API.
- Foram discutidas possíveis dinâmicas para endereçar a issue. Como é uma issue inicial e estruturante, idealmente faremos tudo muito mais colaborativamente e com mais momentos síncronos para nivelar
    - Podemos marcar chamadas para que uma pessoa esteja liderando e desenvolvendo enquanto vai explicando o raciocínio e ouvindo contribuições e dúvidas das outras
    - Podemos fazer dojo onde uma pessoa está como piloto compartilhando a tela e escrevendo o código, porém o desenvolvimento é ditado por todas as outras pessoas na chamada, que são co-piloto
- Há poucas pessoas nessa reunião e na última. Talvez tenhamos problemas com falta de pessoas para liderar as tarefas
- Vamos marcar um pontapé inicial nessa tarefa para a próxima terça, iniciando mais tarde para ver se mais pessoas aparecem

#### Decisões

 - Faremos uma chamada de pontapé inicial na próxima terça (02/04), 19h-21h (horário de Brasília)

</details>

<details>
  <summary>12/03/2024 - GT de Observabilidade</summary>

### GT de Observabilidade - 12/03/2024

Presentes:
 - Giulio 
 - Hylan Silva
 - Julia Trevine
 - Paulo Nascimento
 - Luísa
 - Jeferson Alves
 - Guilherme Vanz
 - Rebeca Almeida
 - Luiz
 - Luizinho Galicioli
 - Cesar Calafrioli

Pauta:
 - Apresentação com projeto de exemplo de FastAPI + OTel + Prom + Grafana (60 min) [Giulio]

#### Links

 - [Projeto de exemplo usado](https://github.com/blueswen/fastapi-observability)
 - [Live de Python #261 - Introdução à Observabilidade](https://github.com/dunossauro/live-de-python/tree/main/codigo/Live261/)

#### Tópicos

##### Apresentação com projeto de exemplo de FastAPI + OTel + Prom + Grafana

[Link da gravação](https://drive.google.com/file/d/1vbTkLu_It1grchpJ2NN19JmFhFs2SzXn/view?usp=sharing)

#### Decisões

 - Giulio vai criar thread para definirmos as próximas tarefas e começarmos a nos organizar
 - Giulio vai colocar o desenho de requisitos inicial de métricas, rastreamento e logs na wiki

</details>

<details>
  <summary>05/03/2024 - GT de Observabilidade</summary>

### GT de Observabilidade - 05/03/2024

Presentes:
 - Giulio Carvalho
 - Rebeca Almeida 
 - Juliana Trevine
 - Carine
 - Ester
 - Gyl Monteiro
 - Hylan Silva
 - Lidy Monteiro
 - Paulo Nascimento
 - Raissa Oliveira
 - Jeferson Alves
 - Tuzin

Pauta:
 - Configuração de ambiente e apresentação da base de código da API (60 min) [Giulio]

#### Links

 - [Repositório da API](https://github.com/okfn-brasil/querido-diario-api)

#### Tópicos

##### Configuração de ambiente e apresentação da base de código da API


- Resumo: 
    1. Retomou [documentação de arquitetura](https://docs.queridodiario.ok.org.br/pt-br/latest/entendendo/arquitetura.html) do QD para localizar a API na arquitetura; 
    2. Mostrou a [documentação da API](https://queridodiario.ok.org.br/api/docs) e seus endpoints
        - Dúvida: pq tem endpoint sobre CNPJs?
            - O site [Querido Diário: Tecnologias na Educação](https://queridodiario.ok.org.br/educacao) que, ao buscar, cruza com os excertos identificando CNPJs (reconhecimento de entidades) para facilitar apuração e investigação.
    3. Mostrou Makefile do repositório da API e contextualizou a configuração do ambiente
        - Não estamos focando em ambientes de desenvolvimento que não sejam Linux, mas quem quiser se aventurar, pode tentar, só não vamos conseguir apoiar nas dúvidas e problemas encontrados
        - Hoje, para configurar o ambiente de desenvolvimento da API está sendo melhor levantar o ambiente do [processamento de dados](https://github.com/okfn-brasil/querido-diario-data-processing/) primeiro e executar o contêiner da API dentro do pod criado pelo data-processing
            - Para isso, está sendo necessário modificar os dois Makefiles (api e data-processing). No data-processing, adicionar a porta 8080 no `create-pod` e execute `make build` e `make setup`. Na api, modificar o `POD_NAME` para o mesmo usado no data-processing e executar `make build` e `make rerun`
        - Para que o índice `querido-diario` seja populado pelo data-processing, também é necessário que arquivos existam para ser processados. Esses arquivos podem ser colocados usando o [repositório de raspadores](https://github.com/okfn-brasil/querido-diario)
            - Para isso, crie um arquivo `.env` em `data_collection` com as variáveis de ambiente abaixo:
                - ```
                  FILES_STORE=s3://queridodiariobucket/
                  AWS_ACCESS_KEY_ID=minio-access-key
                  AWS_SECRET_ACCESS_KEY=minio-secret-key
                  AWS_ENDPOINT_URL=http://localhost:9000
                  AWS_REGION_NAME=us-east-1
                  QUERIDODIARIO_DATABASE_URL=postgresql://queridodiario:queridodiario@localhost:5432/queridodiariodb
                  ```
            - Então, execute um raspador qualquer como `am_manaus` (dica: use filtros de data para limitar o número de arquivos baixados)
            - Por fim, execute `make run` no data-processing e os arquivos serão processados, disponibilizados no motor de busca e assim estarão disponíveis na API
    4. Explicou a base de código da API
        - A base de código é organizada principalmente por:
            - Aplicação - `main`, `api`
            - Configuração - `config`
            - Serviços - `gazettes`, `companies`, `themed_excerpts`, etc.
            - Recursos - `index`, `database`
        - Começando do `main` é possível entender como a aplicação é configurada e executada
        - `api` contém os endpoints da API e seus modelos de entrada e saída
            - Cada função de endpoint foca mais nas declarações de entrada e saída e casos de fronteira. O corpo da funcionalidade principal fica mais para o serviço utilizado
        - Um bom exemplo para entender como os serviços estão estruturados é o `gazettes` para fornecer resultados a partir de buscas no índice principal de conteúdo de diários oficiais
        
#### Decisões

 - Sem decisões

</details>

<details>
  <summary>27/02/2024 - GT de Observabilidade</summary>

### GT de observabilidade - 27/02/2024

Presentes:
 - Giulio Carvalho
 - Juliana Trevine
 - José Guilherme Vanz 
 - Ana Paula Gonzaga
 - Clarissa
 - Rebeca Almeida
 - Gyl Monteiro
 - Paulo Nascimento
 - Tiago Henrique
 - Luisa Coelho
 - Hylan Silva
 - Rafael Oliveira
 - Laura Spoladore

Pauta:
 - Descrição das atividades do GT (30-40 min)
 - Onboarding da API do QD (20-30 min)

#### Links:
- [Wiki com a documentação do GT](https://github.com/okfn-brasil/querido-diario-comunidade/wiki/2024-%E2%80%90-Grupo-de-Trabalho-de-Observabilidade)
- [Documentação do QD](https://docs.queridodiario.ok.org.br/pt-br/latest/entendendo/arquitetura.html)
- [Documentação da API](https://github.com/okfn-brasil/querido-diario-api)

#### Tópicos

##### Descrição das atividades do GT

- Grupo de trabalho direcionado com escopo definido para garantir trabalho contínuo e organizar melhor as participações
- Dinâmica a ser definida dependendo dos perfis dos contribuidores
- O QD está expandindo, por isso a necessidade de preparar o terreno em termos de infraestrutura e monitoramento
- A expectativa é terminar antes do São João ou no final de Julho
- O calendário estará disponível no Discord ou no [calendário de atividades da comunidade](https://go.ok.org.br/agenda-comunidade)
- Comunicação assíncrona no Discord a ser decidida:
    - Criar um canal efêmero que será arquivado depois ou
    - comunicar no canal `#qd-backend`.
- O Giulio reforçou a necessidade de transparência dos contribuidores em relação a disponibilidade
- O Discord tem salas pra uso livre, mesmo fora do horário "oficial" do GT. Podemos combinar chamadas "sob demanda" para endereçar questões específicas ou resolver dúvidas.
- Menor nível de dependências possível: se pudermos não usar o Prometheus, seria melhor
- Vamos partir da API como POC (prova de conceito) e a partir daí passar para outras etapas
- Para a próxima reunião: leitura da [documentação do QD](https://docs.queridodiario.ok.org.br/pt-br/latest/entendendo/arquitetura.html)

##### Onboarding da API do QD

Não rolou. Giulio perdeu a aposta. Vai ficar pra terça que vem.

#### Decisões

 - Vamos criar um canal de comunicação no Discord (que será arquivado ao fim do GT): `#qd-gt-observabilidade`

</details>