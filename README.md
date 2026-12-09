# Gabriel Costa

**English** | [Português](https://github.com/gmcosta94/gmcosta94/blob/main/README.pt-BR.md)

**Analytics Engineer · Power BI & Microsoft Fabric** · Rio de Janeiro, working remotely with US teams

I own the path from raw data to decision: the data foundation, the metrics layer that makes numbers trustworthy, and the reports people actually use. The ask is almost always a dashboard; the real problem is usually upstream, in a missing business rule or two systems that disagree.

[Portfolio](https://gmcosta94.github.io) · [LinkedIn](https://www.linkedin.com/in/gabriel-miranda-costa/?locale=en_US) · [CV](https://gmcosta94.github.io/Gabriel_Costa_CV.pdf) · [gm.costa94@gmail.com](mailto:gm.costa94@gmail.com)

---

### How I see the work

```
 Sources  ──▶  Foundation  ──▶  Model  ──▶  Report
 apps, APIs,   warehouse and    one          dashboards built
 event logs,   lakehouse        definition   around the decision
 spreadsheets  layers, quality  per metric   they support
                                  │
                                  └──▶  AI agents and ML read the same model
```

The semantic model is the contract: people, agents and models should all get the same answer to the same question. Most of my work is making that contract right, then designing the report on top of it.

---

### Projects on GitHub

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/gmcosta94/hub-financeiro-public">
        <img src="https://raw.githubusercontent.com/gmcosta94/hub-financeiro-public/main/docs/imagens/paineis-computador.png" alt="Personal Finance Hub dashboards">
      </a>
      <br><b><a href="https://github.com/gmcosta94/hub-financeiro-public">Personal Finance Hub</a></b>
      <br>Replaced two long-lived household spreadsheets. Budget vs. actual, savings goals projected with the CDI rate, and an investment portfolio with IRR. Every business rule lives in Postgres: 30 tables, 64 functions, row-level security, and a migration that refused to load if any monthly total diverged from the spreadsheet.
      <br><sub>Postgres · Supabase · React · TypeScript · Central Bank open data</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/gmcosta94/hub-produtividade-public">
        <img src="https://raw.githubusercontent.com/gmcosta94/hub-produtividade-public/main/docs/imagens/plano-semana.png" alt="Productivity Hub weekly plan">
      </a>
      <br><b><a href="https://github.com/gmcosta94/hub-produtividade-public">Productivity Hub</a></b>
      <br>Planning and habits system where the database enforces the limits. One semantic layer feeds both the screens and a Claude-powered assistant that reads everything, proposes changes and never executes them: structured outputs, strict-schema tools, every quoted number checked against the data.
      <br><sub>Postgres · Supabase · React · Claude API · Deno</sub>
    </td>
  </tr>
</table>

**In progress: [Observatório de Escolas](https://github.com/gmcosta94/observatorio-escolas).** An end-to-end Microsoft Fabric project on public Brazilian education data: lakehouse, star schema in the Warehouse, a Direct Lake semantic model versioned in TMDL, a report, and a Fabric data agent measured before and after preparing the model for AI. The question it answers: which schools deliver more learning than their socioeconomic context predicts?

---

### Client work

Public Power BI reports built for [Todos Pela Educação](https://todospelaeducacao.org.br), one of Brazil's leading education-policy organizations. Click to open them live.

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://app.powerbi.com/view?r=eyJrIjoiYWE4ODdmMTEtNWRhNS00ZDQ4LWI0ZmQtODExNjM4OWQ0YzhhIiwidCI6Ijk4Y2M4MTE3LTY5NDItNGZjMy1iMmFlLTMzZmRlMmJmM2IyMiJ9"><img src="https://raw.githubusercontent.com/gmcosta94/gmcosta94.github.io/main/img/coalizao-municipios.jpg" alt="Municipalities Coalition report"></a>
      <br><b>Municipalities Coalition</b>
      <br><sub>27 institutions across about 2,100 municipalities: who works where, on which themes.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://app.powerbi.com/view?r=eyJrIjoiMTk1MjVkNGYtZWM0Yy00OTFjLTgzZTEtNGMwMTVmNjAyNWFkIiwidCI6Ijk4Y2M4MTE3LTY5NDItNGZjMy1iMmFlLTMzZmRlMmJmM2IyMiJ9"><img src="https://raw.githubusercontent.com/gmcosta94/gmcosta94.github.io/main/img/atores-politicos.jpg" alt="Political Actors Matrix report"></a>
      <br><b>Political Actors Matrix</b>
      <br><sub>270 officials scored on influence, decision power and support, to prioritize advocacy.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://app.powerbi.com/view?r=eyJrIjoiY2NlNDliZTUtMTlhNy00ZGI3LWI1ZTQtNDhkOTljNTUxNjQyIiwidCI6Ijk4Y2M4MTE3LTY5NDItNGZjMy1iMmFlLTMzZmRlMmJmM2IyMiJ9"><img src="https://raw.githubusercontent.com/gmcosta94/gmcosta94.github.io/main/img/educacao-ja.jpg" alt="Educação Já monitoring report"></a>
      <br><b>Educação Já monitoring</b>
      <br><sub>How a national education agenda progresses, theme by theme, month by month.</sub>
    </td>
  </tr>
</table>

Engineering work on confidential data, described on the [portfolio](https://gmcosta94.github.io/#engineering):

- **RealPlus, NYC real estate:** the analytics layer of the company's first data warehouse on Azure SQL (medallion architecture, 11M+ listings, 14M+ user events) and ownership of the metrics layer.
- **Rio Grande do Sul State Government:** a tool-agnostic semantic layer with 121 governed indicator definitions shared by 11 state departments.
- **NEES, Federal University of Alagoas:** nationwide education-policy reporting over 190M+ attendance records on Redshift, with RLS and dev → prod deployment pipelines.
- **Homer, Brazilian proptech:** first data hire, later data team lead; built the company's first lakehouse on Azure Databricks.

---

### How I build

- **Decisions before code.** A brief and written decisions come first, and they change when the decision changes.
- **Rules where they can't be bypassed.** Business logic in the database or the semantic model, not scattered across screens and reports.
- **AI as a pair, not an author.** I work with [Claude Code](https://claude.com/claude-code): I define the product, the rules and the order, and review what goes in.
- **Personal and client data stay out of the repo.** Public showcases use fictional data.

### Stack

**Data:** SQL (SQL Server / Azure SQL, PostgreSQL, Redshift, ClickHouse, MySQL) · Microsoft Fabric · Azure Databricks · Python (pandas)
**BI:** Power BI (DAX, Power Query, semantic modeling, deployment pipelines) · Tableau
**App and AI:** TypeScript · React · Supabase · Claude API · Git

---

<sub>Open to remote Analytics Engineer and Power BI / Microsoft Fabric roles with US and European teams. Full overlap with US Eastern and Central hours.</sub>
