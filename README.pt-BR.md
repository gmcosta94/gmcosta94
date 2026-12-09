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

### Projetos no GitHub

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/gmcosta94/hub-financeiro-public/blob/main/README.pt-BR.md">
        <img src="https://raw.githubusercontent.com/gmcosta94/hub-financeiro-public/main/docs/imagens/paineis-computador.png" alt="Painéis do Hub Financeiro">
      </a>
      <br><b><a href="https://github.com/gmcosta94/hub-financeiro-public/blob/main/README.pt-BR.md">Hub Financeiro</a></b>
      <br>Substituiu duas planilhas domésticas de longa data. Orçado vs. realizado, metas de poupança projetadas com o CDI e uma carteira de investimentos com TIR. Toda regra de negócio vive no Postgres: 30 tabelas, 64 funções, row-level security e uma migração que se recusava a carregar se qualquer total mensal divergisse da planilha.
      <br><sub>Postgres · Supabase · React · TypeScript · dados abertos do Banco Central</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/gmcosta94/hub-produtividade-public/blob/main/README.pt-BR.md">
        <img src="https://raw.githubusercontent.com/gmcosta94/hub-produtividade-public/main/docs/imagens/plano-semana.png" alt="Plano da semana do Hub de Produtividade">
      </a>
      <br><b><a href="https://github.com/gmcosta94/hub-produtividade-public/blob/main/README.pt-BR.md">Hub de Produtividade</a></b>
      <br>Sistema de planejamento e hábitos em que o banco de dados impõe os limites. Uma única camada semântica alimenta as telas e um assistente com a API do Claude, que lê tudo, propõe mudanças e nunca as executa: saídas estruturadas, ferramentas com schema estrito e todo número citado conferido contra os dados.
      <br><sub>Postgres · Supabase · React · API do Claude · Deno</sub>
    </td>
  </tr>
</table>

**Em construção: [Observatório de Escolas](https://github.com/gmcosta94/observatorio-escolas/blob/dev/README.pt-BR.md).** Um projeto de ponta a ponta no Microsoft Fabric com dados públicos da educação brasileira: lakehouse, star schema no Warehouse, um modelo semântico Direct Lake versionado em TMDL, um relatório e um Fabric data agent medido antes e depois de o modelo ser preparado para IA. A pergunta que ele responde: quais escolas entregam mais aprendizado do que o contexto socioeconômico delas prevê?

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
