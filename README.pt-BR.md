# Gabriel Costa

[English](https://github.com/gmcosta94) | **Português**

**Analytics Engineer · Power BI e Microsoft Fabric** · Rio de Janeiro, trabalhando remotamente com times dos EUA

Cuido do caminho entre o dado bruto e a decisão: a fundação de dados, a camada de métricas que torna os números confiáveis e os relatórios que as pessoas realmente usam. O pedido quase sempre é um dashboard; o problema real costuma estar antes, numa regra de negócio que falta ou em dois sistemas que não batem.

[Portfólio](https://gmcosta94.github.io) · [LinkedIn](https://www.linkedin.com/in/gabriel-miranda-costa/) · [CV](https://gmcosta94.github.io/Gabriel_Costa_CV.pdf) · [gm.costa94@gmail.com](mailto:gm.costa94@gmail.com)

---

### Como eu vejo o trabalho

```
 Fontes       ──▶  Fundação       ──▶  Modelo      ──▶  Relatório
 apps, APIs,       camadas de          uma              dashboards
 logs de           warehouse e         definição        desenhados a partir
 eventos,          lakehouse,          por métrica      da decisão que
 planilhas         qualidade                            apoiam
                                         │
                                         └──▶  agentes de IA e ML leem o mesmo modelo
```

O modelo semântico é o contrato: pessoas, agentes e modelos devem receber a mesma resposta para a mesma pergunta. A maior parte do meu trabalho é acertar esse contrato e depois desenhar o relatório em cima dele.

---

### Trabalho para clientes

Relatórios públicos de Power BI feitos para o [Todos Pela Educação](https://todospelaeducacao.org.br), uma das principais organizações de política educacional do Brasil. Clique para abrir ao vivo.

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://app.powerbi.com/view?r=eyJrIjoiYWE4ODdmMTEtNWRhNS00ZDQ4LWI0ZmQtODExNjM4OWQ0YzhhIiwidCI6Ijk4Y2M4MTE3LTY5NDItNGZjMy1iMmFlLTMzZmRlMmJmM2IyMiJ9"><img src="https://raw.githubusercontent.com/gmcosta94/gmcosta94.github.io/main/img/coalizao-municipios.jpg" alt="Relatório Coalizão de Municípios"></a>
      <br><b>Coalizão de Municípios</b>
      <br><sub>27 instituições em cerca de 2.100 municípios: quem atua onde e em quais temas.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://app.powerbi.com/view?r=eyJrIjoiMTk1MjVkNGYtZWM0Yy00OTFjLTgzZTEtNGMwMTVmNjAyNWFkIiwidCI6Ijk4Y2M4MTE3LTY5NDItNGZjMy1iMmFlLTMzZmRlMmJmM2IyMiJ9"><img src="https://raw.githubusercontent.com/gmcosta94/gmcosta94.github.io/main/img/atores-politicos.jpg" alt="Relatório Matriz de Atores Políticos"></a>
      <br><b>Matriz de Atores Políticos</b>
      <br><sub>270 autoridades avaliadas por influência, poder de decisão e apoio, para priorizar o advocacy.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://app.powerbi.com/view?r=eyJrIjoiY2NlNDliZTUtMTlhNy00ZGI3LWI1ZTQtNDhkOTljNTUxNjQyIiwidCI6Ijk4Y2M4MTE3LTY5NDItNGZjMy1iMmFlLTMzZmRlMmJmM2IyMiJ9"><img src="https://raw.githubusercontent.com/gmcosta94/gmcosta94.github.io/main/img/educacao-ja.jpg" alt="Relatório de monitoramento do Educação Já"></a>
      <br><b>Monitoramento do Educação Já</b>
      <br><sub>Como uma agenda nacional de educação avança, tema a tema, mês a mês.</sub>
    </td>
  </tr>
</table>

Trabalhos de engenharia com dados confidenciais, descritos no [portfólio](https://gmcosta94.github.io/#engineering):

- **RealPlus, real estate em Nova York:** a camada analítica do primeiro data warehouse da empresa, em Azure SQL (arquitetura medalhão, mais de 11 milhões de anúncios e 14 milhões de eventos de usuários), e a responsabilidade pela camada de métricas.
- **Governo do Estado do Rio Grande do Sul:** uma camada semântica independente de ferramenta, com 121 definições de indicadores governadas e compartilhadas por 11 secretarias.
- **NEES, Universidade Federal de Alagoas:** relatórios de políticas educacionais nacionais sobre mais de 190 milhões de registros de frequência no Redshift, com RLS e deployment pipelines de dev para produção.
- **Homer, proptech brasileira:** primeiro profissional de dados e depois líder do time; construí o primeiro lakehouse da empresa em Azure Databricks.

---

### Em construção

**[Observatório de Escolas](https://github.com/gmcosta94/observatorio-escolas/blob/dev/README.pt-BR.md).** Um projeto de ponta a ponta no Microsoft Fabric com dados públicos da educação brasileira: lakehouse, star schema no Warehouse, um modelo semântico Direct Lake versionado em TMDL, um relatório e um Fabric data agent medido antes e depois de o modelo ser preparado para IA. A pergunta que ele responde: quais escolas entregam mais aprendizado do que o contexto socioeconômico delas prevê?

---

### Ferramentas que faço para mim

Apps que uso em casa, sem cliente e sem prazo. Seguem as mesmas regras do trabalho: uma definição por número, valores derivados em vez de digitados e telas desenhadas a partir da pergunta que respondem. As versões públicas usam dados inventados.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/gmcosta94/hub-financeiro-public/blob/main/README.pt-BR.md">
        <img src="https://raw.githubusercontent.com/gmcosta94/hub-financeiro-public/main/docs/imagens/paineis-computador.png" alt="Painéis do Galeão: patrimônio, metas e orçado versus realizado">
      </a>
      <br><b><a href="https://github.com/gmcosta94/hub-financeiro-public/blob/main/README.pt-BR.md">Galeão, finanças da casa</a></b>
      <br>Substituiu duas planilhas de longa data: orçado vs. realizado, metas de poupança projetadas com o CDI e uma carteira de investimentos com TIR. As regras vivem em 31 tabelas e mais de 80 funções no Postgres, e o histórico só foi carregado quando cada total mensal bateu com a planilha.
      <br><sub>Postgres · Supabase · React · TypeScript · dados abertos do Banco Central</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/gmcosta94/hub-produtividade-public/blob/main/README.pt-BR.md">
        <img src="https://raw.githubusercontent.com/gmcosta94/hub-produtividade-public/main/docs/imagens/hoje-computador.png" alt="Tela Hoje do Munin: a coisa única, os blocos de tempo e os hábitos">
      </a>
      <br><b><a href="https://github.com/gmcosta94/hub-produtividade-public/blob/main/README.pt-BR.md">Munin, planejamento e hábitos</a></b>
      <br>Guarda o mapa inteiro, mas limita o que pode estar em jogo ao mesmo tempo: passou do limite, o banco recusa ou avisa. O assistente, Huginn, lê tudo e só propõe: nada muda até eu aceitar, e todo número que ele cita na revisão semanal é conferido contra os dados.
      <br><sub>Postgres · Supabase · React · API do Claude · Deno</sub>
    </td>
  </tr>
</table>

Os dois são o argumento do modelo semântico em escala doméstica: a regra é escrita uma vez, no banco, e todas as telas a leem de lá. No Munin, o assistente de IA lê as mesmas views.

<table>
  <tr>
    <td width="40%" valign="top">
      <a href="https://github.com/gmcosta94/blotts-public/blob/main/README.pt-BR.md"><img src="https://raw.githubusercontent.com/gmcosta94/blotts-public/main/docs/imagens/estante.png" alt="Estante do Blotts: cada livro é uma lombada desenhada a partir dos dados"></a>
    </td>
    <td valign="top">
      <b>Side quest: <a href="https://github.com/gmcosta94/blotts-public/blob/main/README.pt-BR.md">Blotts</a></b> · <a href="https://gmcosta94.github.io/blotts-public/app/">experimente no navegador</a>
      <br>Um registro de leituras com cara de estante. Cada lombada é desenhada a partir dos dados: a cor é o gênero, a forma é o formato, o letreiro acompanha o autor. É treino para a outra ponta do trabalho: transformar uma tabela comum em algo que dá vontade de abrir.
      <br><br><b>E mais um: <a href="https://github.com/gmcosta94/toca-public/blob/main/README.pt-BR.md">Toca</a></b> · <a href="https://gmcosta94.github.io/toca-public/app/">experimente no navegador</a>
      <br>Tarefas, compras e lembretes de uma casa para dois. A próxima data conta do dia em que a tarefa foi feita, não de um calendário fixo.
      <br><sub>Os dois: JavaScript puro em um arquivo só · artifact do Claude</sub>
    </td>
  </tr>
</table>

---

### Como eu construo

- **Decisões antes do código.** Um briefing e as decisões por escrito vêm primeiro, e mudam quando a decisão muda.
- **Regras onde não dá para contorná-las.** Lógica de negócio no banco de dados ou no modelo semântico, não espalhada por telas e relatórios.
- **IA como par, não como autora.** Trabalho com o [Claude Code](https://claude.com/claude-code): eu defino o produto, as regras e a ordem, e reviso o que entra.
- **Dados pessoais e de clientes ficam fora do repositório.** As vitrines públicas usam dados fictícios.

### Stack

**Dados:** SQL (SQL Server / Azure SQL, PostgreSQL, Redshift, ClickHouse, MySQL) · Microsoft Fabric · Azure Databricks · Python (pandas)
**BI:** Power BI (DAX, Power Query, modelagem semântica, deployment pipelines) · Tableau
**App e IA:** TypeScript · React · Supabase · API do Claude · Git

---

<sub>Aberto a vagas remotas de Analytics Engineer e de Power BI / Microsoft Fabric com times dos EUA e da Europa. Disponibilidade total no horário da Costa Leste e Central dos EUA.</sub>
