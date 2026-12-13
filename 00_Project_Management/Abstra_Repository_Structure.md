# Abstra — Investment Case Study

## Arquitectura del repositorio (sección 6)

Repositorio de investigación de inversiones organizado por módulos de trabajo. Los archivos del árbol representan entregables previstos, no archivos ya elaborados.

```text
Abstra-Investment-Case/
│
├── 00_Project_Management/
│   ├── Master_Plan.tex
│   ├── Deliverables_Tracker.xlsx
│   └── Sources_Register.xlsx
│
├── 01_Company_Intelligence/
│   ├── Company_Report.tex
│   ├── Funding_History.xlsx
│   └── Screening_Scorecard.xlsx
│
├── 02_Market_Intelligence/
│   ├── Market_Report.tex
│   ├── Market_Sizing.xlsx
│   └── Competitors.xlsx
│
├── 03_Technical_Due_Diligence/
│   ├── Technical_Report.tex
│   ├── prototype/
│   ├── synthetic_data/
│   └── Benchmark.ipynb
│
├── 04_Commercial_Due_Diligence/
│   ├── Business_Model.tex
│   ├── Customer_Analysis.xlsx
│   └── Customer_ROI.xlsx
│
├── 05_Financial_Model/
│   ├── Financial_Model.xlsx
│   ├── Valuation.xlsx
│   └── Risk_Simulation.ipynb
│
├── 06_Legal_Due_Diligence/
│   ├── Legal_Report.tex
│   ├── Risk_Matrix.xlsx
│   └── Data_Room_Request.xlsx
│
├── 07_Deal_Structuring/
│   ├── Cap_Table.xlsx
│   ├── Term_Sheet.tex
│   └── Fund_Returns.xlsx
│
└── 08_Investment_Committee/
    ├── Investment_Memo.tex
    ├── Executive_Summary.pdf
    ├── IC_Presentation.pptx
    └── Defense_Questions.tex
```

## Convenciones de trabajo

- Mantener el registro de fuentes y supuestos en `00_Project_Management/`.
- Distinguir datos públicos, datos sintéticos, hipótesis y resultados experimentales.
- Consolidar los 32 entregables del plan en los archivos correspondientes; no se requiere un archivo independiente para cada entregable.
- No incorporar datos confidenciales ni credenciales al repositorio público.
