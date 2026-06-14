## Atas de Reuniões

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