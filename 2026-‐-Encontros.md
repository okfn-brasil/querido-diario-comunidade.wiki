## Atas de Reuniões

<details>
<summary>2026-07-04</summary>

**Presentes**: Muriel, Rafael Freire, Gustavo e Diego

Diego:
Informe sobre a apresentação que Diego e Haydée farão na https://2026.sudeste.python.org.br/

Gustavo:
Conseguiu rodar os raspadores localmente (para rondonópolis) mas ainda não conseguiu descobrir qual é o problema que está acontecendo.

Rafael:
Fez uma proposta de Architecture.md no querido-diario-comunidade.

Muriel:
Em Junho focaram mais em arquitetura, sem colocar muito a mão na massa no código do QD, coisa que pretendem fazer agora em Julho.

Foi esclarecido que o repositório "querido-diario-deployment" contempla todos os componentes exceto os raspadores, que estão no seu próprio repositório e fluxo.

Para o desenvolvimento do trabalho, no repositório "querido-diario" eles podem seguir no fluxo que já existe do repo, para os raspadores.

Nos demais, se forem fazer mudanças arquiteturais que não sejam retro-compatíveis podem fazer numa branch à parte para o TCC e depois entendemos como migrar/unificar.

Propota de TCC: https://gabriela-vic.github.io/proposta-tcc/

Rafa: Apresentou a proposta de Architecture.md do projeto querido-diario-toolbox.

Apresentou também uma proposta de prompt para gerar o Architecture.md

Os presentes concordaram com a abordagem e que podemos seguir. Rafa subirá a proposta de prompt na Wiki também para referência.
O grande desafio é nós, humanos, revisarmos a documentação gerada para ver se faz sentido.

Gustavo: Conseguiu rodar o raspador local e deu certo.
Desconfiamos que possa ser a questão do IP do servidor aonde o raspador é executado, de ser de fora do país.

Gustavo rodou para Rondonópolis e o raspador funcionou.
Testamos também para Juazeiro do Norte, mas este retornou a página da cloudflare que havíamos mencionado no outro encontro.

O link que deu erro: https://juazeirodonorte.ce.gov.br/diariooficial.php?id=4336
Que redireciona para: https://juazeirodonorte.ce.gov.br/arquivos_download.php?id=4336&pg=diariooficial

aonde a cloudflare (via serviço "turnstile") identifica se o navegador é de um humano ou não.

Tentamos contornar usando "playwrite" e "patchright", com sessões "headless" do chromium e do chome, mas não tivemos sucesso.

</details>

<details>
<summary>2026-07-01</summary>

Alinhamento de Infraestrutura e Planejamento de Migração (OKBR)

**Participantes**:
Diego (voluntário OKBR), Haydée (Conselheira de Governança OKBR), Luti (Diretor Executivo OKBR) e Júnior (Opará)

Pauta:

- Alinhamento sobre a infraestrutura oferecida pelo CCSL (IME-USP) e migração do Querido Diário (QD).
- Diagnóstico da stack atual na AWS e desafios técnicos enfrentados.
- Definição do plano de migração, distribuição de serviços e próximos passos.

**1. Infraestrutura CCSL (IME-USP) e Migração do Querido Diário (QD)**

- **Oferta do CCSL:** O CCSL disponibilizou uma nuvem gerenciada com núcleo Kubernetes. A OKBR já possui credenciais ativas (usuário e namespaces). Também há viabilidade de provisionamento de uma Máquina Virtual (VM) dedicada nesta estrutura.
- **Foco Inicial (Diego):** O objetivo atual era migrar o Querido Diário (QD) para o cluster do CCSL dentro do projeto Revoada (utilizando Kubernetes). O Banco de Dados também rodará dentro do Kubernetes.
- **Armazenamento e Casos Especiais:**
  - **OpenSearch:** Devido ao seu volume de armazenamento (~400 GB), ele será alocado em uma VM dedicada na infraestrutura do CCSL, em vez do Kubernetes.
  - **Arquivos do S3:** Os arquivos armazenados no S3 (entre 3 e 4 TB) não serão migrados nesta etapa devido ao alto volume e ao baixo custo atual de manutenção na AWS.
  - **Planejamento Futuro:** Avaliar a migração dos PDFs dos Diários Oficiais (DOs) para uma categoria de armazenamento frio e mais barata (como o AWS Glacier).
  - **Demais Aplicações OKBR:** Diego ainda analisará o restante das aplicações. Contudo, a estimativa é que possam ser migradas (seja via Kubernetes ou VM), mantendo na AWS apenas o que for estritamente crítico.
  - **Raspadores:** Os raspadores atualmente hospedados na Zyte não farão parte do escopo desta migração.

**2. Migração de Domínio e Observabilidade**

- **Migração de Domínio:** Planeja-se a transição para queridodiario.org.br. Observou-se que o certificado gratuito oferecido pelo Cloudflare cobre apenas até o segundo nível de subdomínio, o que deixa o subdomínio da API do QD temporariamente descoberto. Como solução paliativa e sem urgência, poderá ser feito um redirecionamento do domínio atual para o novo.
- **Observabilidade:** Diego avaliará as ferramentas de monitoramento dentro do Revoada. A tendência é utilizar o plano gratuito do Grafana Cloud, ferramenta que já vem sendo usada pela equipe.

**3. Otimização de Custos na AWS**
Após mapear quais serviços permanecerão na AWS e definir o dimensionamento adequado das máquinas, pode-se avaliar a viabilidade de contratar uma reserva de instâncias de longo prazo. Esta modalidade pode gerar até 60% de economia se o pagamento for realizado integralmente e à vista (os descontos diminuem caso as condições de pagamento sejam parceladas ou flexibilizadas).

**4. Desafios Técnicos na Stack Atual (Júnior)**
Foram identificadas dificuldades técnicas e de desempenho nos dois serviços de maior criticidade rodando na AWS: o WordPress da Escola de Dados (ED) e o Moodle.
- **Moodle:** Apresenta problemas decorrentes da ausência de uma imagem oficial para Docker, somados à limitação de hardware da máquina atual.
Ajuste Técnico: Pontuou-se que é possível mitigar problemas de recursos configurando limites mínimos de memória por contêiner no Docker.

**5. Encaminhamentos**
- **Distribuição de Serviços na migração:**
  - **Manter na AWS:** Vaultwarden, Sendy, Moodle (fora do Docker), Site da Escola de Dados e Cominutas
  - **Migrar para CCSL / IME-USP:** Querido Diário (QD), Banco de Dados, OpenSearch (em VM dedicada), site OKBR e demais aplicações residuais da OKBR
- **Cronograma de Execução e Próximos Passos:**
  - Passo #0 (Prazo estimado: ~15 dias)
    Responsável: Diego
    Ação: Preparar a esteira de Integração e Entrega Contínuas (CI/CD) para o ambiente Revoada.
  - Passo #1
    Responsável: Júnior e Diego
    Ação: Júnior iniciará a migração das demais aplicações (o restante que está na máquina atual) para o Revoada. Diego fornecerá as credenciais necessárias e dará suporte ao processo.
  - Passo #2
    Responsáveis: Júnior e Diego
    Ações:
      - Remover a aplicação Moodle do ambiente Docker.
      - Diego apoiará Júnior na configuração do proxy reverso Traefik.
      - Avaliar futuramente a real necessidade de manter a versão gratuita do Portainer.
      - Plano B (se as configurações do Traefik não funcionarem): Adotar o Nginx para o gerenciamento de rotas.

</details>

<details>
<summary>2026-06-13</summary>

**Presentes**
 - Diego, Haydée e Gustavo Pessôa

***

**Anotações**

- Retomamos brevemente a conversa da reunião anterior.
- Investigamos um pouco os casos de raspadores com problemas
- Identificamos alguns casos como sendo "captcha da cloudflare"
- Enviamos um "mini-relatório" de quais municipios parecem estar com problemas
- Gustavo tentou entender e rodar os raspadores em sua máquina (ainda sem sucesso)
- Assim que conseguir vai documentar o processo
- Diego continuou trabalhando no processo de deploy do QD no Revoada (CCSL/IME-USP)

</details>

<details>
<summary>2026-05-23</summary>

**Presentes**
 - Diego, Rafael, Moisés, Gustavo Pessôa, Gabriela e Muriel

***

**Anotações**

Todos fizeram uma breve apresentação de si.
Gabriela e Muriel são alunos de Ciência da Computação no IME USP e terão o QD como foco do TCC.

Diego fez uma breve apresentação da dinâmica desses encontros de sábado, explicou um pouco do trabalho com Documentação dos projetos do QD, e mostrou o board de tarefas.

Em serguida Gabriela e Muriel falaram do objetivo deles com o TCC, que é desenvolver o QD Estados e, nesse processo, tentar também pensar em melhorias de arquitetura para o projeto.

Na sequência, Diego comentou que o CCSL/IME-USP disponibilizou uma infraestrutura para hospedar o QD, num cluster de K8s, e que nas últimas 2 semanas trabalhou no setup do QD para rodar em K8s.
Para tanto, no repositório [querido-diario-deployment](https://github.com/okfn-brasil/querido-diario-deployment) ele desenvolveu todo o setup do QD para rodar no K8s, tanto local quanto em produção.
Agora é possível rodar o QD localmente com apenas alguns poucos comandos!

Diego também comentou que começou a documentar decisões técnicas usando o instrumento de ADRs (Architecture Decision Records - Registros de Decisões Arquiteturais), no diretório "adrs" do repositório "querido-diario-deployment". Depois podemos avaliar se passamos essas ADRs para outro repositório.

Provavelmente vai ser necessário gerar uma "massa de dados" para popular os bancos locais (com dados reais ou não) para melhorar a experiência local, mas já é um avanço.

Sobre os trabalhos relacionados ao TCC, foi acordado que ele pode ser desenvolvido nos próprios repositórios dos projetos, não precisa ser num repositório à parte.

***

**Encaminhamentos**

Como próximas tarefas, os presentes concordaram nos seguintes focos:

- **Documentação**:
  - Gerais: Rafael vai seguir com o trabalho
  - Arquitetura dos projetos (raspadores, backend, api): Gustavo vai focar nestes arquivos
- **Revisão dos Crawlers/Raspadores** que estão falhando (Gustavo depois que terminar docs)
- **Update de versão do front** (PRs já abertos): Moisés vai revisar os PRs e demandar pontualmente à Haydée em caso de dúvida
- **TCC - QD Estados**:
  - Definir padrão para criação/organização das issues relacionadas aos trabalhos do TCC
  - Iniciar o planejamento
- **Migração CCSL / K8s** - Diego vai seguir com o processo para fazer o deploy do projeto na infraestrutura do CCSL/IME-USP.
</details>