# Automated data collection and reporting

A collection chain for the date-palm value chain: field form, online database, then analysis and reporting.

- **Program:** PAGIE project, Morocco
- **Tools and methods:** Google Forms · Google Sheets · Excel · Power Query · Power Automate
- **Author:** [Mohamed Taarabet](https://mohamedtaarabet.github.io/)

![From Google Forms to Google Sheets, then Excel. Records are blurred on purpose.](images/collection-flow.webp)

*From Google Forms to Google Sheets, then Excel. Records are blurred on purpose.*

## Context

PAGIE supported family date producers in the oases of Morocco, organized in economic interest groups and cooperatives. The project needed regular data from field staff, producers and public agencies, each with its own reports and calendar.

## Who provides the data

The project team, through technical assistants and field animators. Beneficiaries, meaning cooperatives, economic interest groups and entrepreneurs. Partners, including ANDZOA, the ORMVA offices, ADA and ONCA.

## What I did

As MEL specialist on the project from 2018 to 2023, I linked the action plan to expected results, wrote the data collection and management plan, and set up the chain from online form to database, analysis and reporting.

## Result

One monitoring system brings the three sources together and serves four purposes: steering, accountability, learning and communication.

## How it was built

| Stage | How it works |
|---|---|
| Data sources | Three sources: the project team, the beneficiaries (cooperatives, economic interest groups, entrepreneurs) and the partners. |
| Collection | Google Forms, following a plan that sets the type of data, the means of verification and the frequency for each source. |
| Storage | Google Sheets receives each answer directly, with its date and time. |
| Preparation | The data is prepared in Excel, with Power Query. |
| Dashboards | Excel dashboards and progress reports, such as the date storage dashboard, which compares stored quantities with the capacity of the units. |
| Automation | Form answers reach the database without manual entry. Power Query and Power Automate then reduce the manual steps between collection and reporting. |

```mermaid
flowchart LR
  A["Project team"] --> D["Google Forms"]
  B["Beneficiaries"] --> D
  C["Partners"] --> D
  D -->|"automatic, with date and time"| E[("Google Sheets")]
  E -->|"Power Query and Power Automate"| F["Excel<br/>preparation and analysis"]
  F --> G["Dashboards and<br/>progress reports"]
```

## From the field to the report

### 1. Start from the results

The action plan links each sub-activity to an activity, an intermediate result, a project result and the specific objective. This shows which data is needed to prove progress in the short, medium and long term.

![Results-based planning, with one branch filled in as an example](images/results-based-planning.webp)

*Results-based planning, with one branch filled in as an example*

### 2. Plan the collection

For each source, the plan sets the type of data, the means of verification and the frequency. The team reports monthly and quarterly. Producers are followed monthly, quarterly and yearly, with a survey every six months. Partners share data when needed.

![Data collection and management plan by source](images/collection-plan.webp)

*Data collection and management plan by source*

### 3. Collect with online forms

Data is entered in Google Forms. The date storage form, for example, starts with a map to choose the oasis area, then records what each cold storage unit holds.

See the image at the top of this page.

### 4. Store in one database

Answers arrive directly in Google Sheets, with a date and time for each entry. For storage, the fields include area, group or cooperative, unit capacity and quantities of dates.

### 5. Process and analyze

The data is then prepared, analyzed and charted in Excel. Power Query and Power Automate reduce manual steps between collection and reporting.

### 6. Report and visualize

Dashboards and progress reports turn the data into decisions. This one compares date storage with the capacity of the units, year by year.

![Excel dashboard on date storage. Details by group are blurred on purpose.](images/date-storage-dashboard.webp)

*Excel dashboard on date storage. Details by group are blurred on purpose.*

### 7. Use the information

The system supports strategic choices, progress reports and evaluations, feeds the knowledge series of the project, and gives a sound basis for communicating results.

## About the data

This repository is a case study. It has no source code or data files. Collected records are not shared here. Individual records and details by group are blurred in the images. A decorative photo is hidden.

Most screens shown here are in French.

## Résumé en français

**Collecte de données et reporting automatisés**

Une chaîne de collecte pour la filière du palmier dattier : formulaire de terrain, base de données en ligne, puis analyse et reporting.

**Qui fournit les données :** L’équipe du projet, par les assistants techniques et les animateurs de terrain. Les bénéficiaires, c’est-à-dire les coopératives, les groupements d’intérêt économique et les entrepreneurs. Les partenaires, dont l’ANDZOA, les ORMVA, l’ADA et l’ONCA.

**Ce que j’ai fait :** Spécialiste en suivi-évaluation du projet de 2018 à 2023, j’ai relié le plan d’action aux résultats attendus, rédigé le plan de collecte et de gestion des données, et mis en place la chaîne du formulaire en ligne à la base de données, à l’analyse et au reporting.

**Résultat :** Un seul dispositif de suivi réunit les trois sources et répond à quatre finalités : pilotage, redevabilité, apprentissage et communication.

**Comment il a été construit :** Les réponses de Google Forms arrivent directement dans Google Sheets, puis sont préparées et analysées dans Excel. Power Query et Power Automate réduisent les étapes manuelles entre la collecte et le reporting.

---

More projects: [portfolio](https://mohamedtaarabet.github.io/#projects) · [GitHub profile](https://github.com/mohamedtaarabet)
