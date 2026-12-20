**English**　/　[Русский](https://github.com/mihnin/mihnin/blob/master/README.ru.md)　　　 [LinkedIn](https://www.linkedin.com/in/aleksei-mikhnin-49143825/)

![Aleksei Mikhnin, AI Solutions Architect. Industrial AI, SAP, 1C, Excel and forecasting.](https://raw.githubusercontent.com/mihnin/mihnin/master/portfolio.svg?v=industrial-ai)

🎬 [**Meet me in 30 seconds**](https://www.linkedin.com/feed/update/urn:li:activity:7540502867493711872/) · LinkedIn · English 0:00 / Русский 0:15

[**BaseModel · 89-second demo**](https://github.com/mihnin/BaseModel/releases/download/demo-v1/BaseModel-Brief-EN.mp4)　·　[**Check 12 forecasts**](https://github.com/mihnin/mihnin/blob/master/working-capital.md)　·　[**How I design AI agents**](https://www.linkedin.com/feed/update/urn:li:activity:7540469645993132032/)

I’m an **AI Solutions Architect** for industrial finance and operations teams. I’ve supported 35 reporting units in SAP and built an on-premises platform that connects SAP, 1C and Excel.

I live and work between **Moscow and Kuala Lumpur**. I’m currently in Moscow and open to fully remote work.

## [BaseModel](https://github.com/mihnin/BaseModel)　·　Finance and operations

**When should treasury question a better forecast?** I tested 60 one-month forecasts across five indicators on synthetic data. For net working capital, the ensemble lowered annual error (WAPE) from **8.17% to 6.56%** compared with repeating the previous month. It still lost to that simple baseline in five months.

[![Explore the BaseModel demonstration. The plot compares actuals, the ensemble and the previous month on synthetic data.](https://raw.githubusercontent.com/mihnin/BaseModel/main/assets/cover-en.png)](https://github.com/mihnin/BaseModel)

[**Check January and July side by side**](https://github.com/mihnin/mihnin/blob/master/working-capital.md) to see how the ensemble can help in one month and underestimate working capital in another. The full study covers inventory, EBITDA, freight and production volume. It explains how the ensemble weights statistical models and a transformer. I also outline how I’d extend the workflow to tax planning and financial reporting. The application code is private.

[**View the case study**](https://github.com/mihnin/BaseModel)　·　[Demo · 2:17](https://github.com/mihnin/BaseModel/releases/download/demo-v1/BaseModel-EN.mp4)　·　[Architecture](https://github.com/mihnin/BaseModel#architecture)　·　[Interface gallery](https://github.com/mihnin/BaseModel/blob/main/GALLERY.md)

## How I decide where to use agents

**If one fact changes, which decisions do we have to revisit?** Imagine a delivery at a factory. A camera records a delivery at 23:55 on 31 December. A clerk enters the receipt in SAP at 00:07 on 1 January.

- **At the dock**, agents can check the gate, unloading and pallet labels independently. An orchestrator matches event IDs and timestamps to the delivery and flags missing pallets for the shift supervisor.
- **At year-end**, one reporting agent can check the contract, acceptance documents and SAP posting against the same version of the records. Code runs the reconciliations. An accountant reviews the evidence and approves any correction.

<p align="center">
  <a href="https://github.com/mihnin/mihnin/blob/master/assets/agents-en.png"><img src="https://raw.githubusercontent.com/mihnin/mihnin/master/assets/agents-en.png" alt="One shipment arrives at 23:55 on 31 December and is entered in SAP at 00:07 on 1 January. On the factory floor, three camera agents send gate, unloading and label events to an orchestrator. For the annual report, a single finance agent checks the contract, acceptance documents and SAP entries to investigate the reporting period." width="420"></a>
</p>

[**Read the full example on LinkedIn**](https://www.linkedin.com/feed/update/urn:li:activity:7540469645993132032/)

## Three mobile apps I built

The hosted services have closed. Each project includes an architecture walkthrough, videos in English and Russian and a prototype you can explore offline.

| Project | A design decision | Explore |
| :--- | :--- | :--- |
| [**PlateIQ**](https://github.com/mihnin/PlateIQ-AI) | A food photo produces a draft. You adjust portions before the calories enter the diary. | [Run it locally](https://github.com/mihnin/PlateIQ-AI/blob/main/SETUP.md) · [Video](https://github.com/mihnin/PlateIQ-AI/releases/tag/guides-v1) |
| [**NODA**](https://github.com/mihnin/NODA-AI) | Correct a transcript once, then use it to produce meeting notes, action items and narration. | [Architecture](https://github.com/mihnin/NODA-AI/blob/main/architecture/README.md) · [Video](https://github.com/mihnin/NODA-AI/releases/tag/guides-v1) |
| [**Stellara**](https://github.com/mihnin/Stellara-AI) | An ephemeris engine calculates positions. A language model writes the interpretation. MCP clients can request the numbers directly. | [Architecture](https://github.com/mihnin/Stellara-AI/blob/main/architecture/README.md) · [Video](https://github.com/mihnin/Stellara-AI/releases/tag/guides-v1) |

PlateIQ includes the Flutter and FastAPI source, PostgreSQL schema and instructions for connecting a model. NODA and Stellara are architecture case studies. **MIKHEEVA NATALIIA** designed the three app interfaces.

## Enterprise AI under NDA

I also build bots, agent systems and digital avatars. For on-premises deployments, I run open-weight models and keep calculations and access checks in dedicated tools. Many projects are covered by confidentiality agreements. I’ll publish selected examples here and on LinkedIn as I obtain permission.

I teach Python, big data analytics and machine learning at MISIS University.

[**Talk to me on LinkedIn**](https://www.linkedin.com/in/aleksei-mikhnin-49143825/) about the decision you want to automate, the systems it depends on and how you verify the result. No company data is needed to start.

[Books in Russian](https://www.litres.ru/author/aleksey-mihnin/)　·　[AI in use on Telegram](https://t.me/ai_inuse)
