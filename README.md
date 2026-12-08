# 🥥 CocoSmart

**A Cross-Platform Decision Support System with Spatial GIS Farm Mapping, Yield Prediction, and Direct Trade for Partner Coconut Farming Organizations in Cavite**

---

## 📌 Overview

Smallholder coconut farmers and local agricultural organizations in upland Cavite still rely heavily on manual paper record-keeping, fragmented farm registries, and traditional estimation methods to monitor 45-to-60-day harvest cycles and coordinate supply chains. Without centralized spatial monitoring and direct market visibility, organizations struggle to forecast seasonal yield accurately, while smallholder farmers remain dependent on multi-layered middlemen—reducing farmgate profit margins.

**CocoSmart** addresses these operational and market gaps by unifying four core capabilities into a single cross-platform decision support system (DSS):

1. **Spatial GIS Farm Mapping** — Digitizes partner farm locations, GPS land boundary polygons, farm area, bearing-tree counts, and production heatmaps.
2. **Predictive Yield Analytics (ML)** — Forecasts seasonal coconut harvest outputs using historical harvest records, farm characteristics, and environmental/weather variables.
3. **Direct Trade Portal (B2B)** — Connects the partner organization directly with verified institutional buyers through consolidated inventory listings (whole nuts, husked nuts, copra), transparent pricing, projected harvest availability, and bulk order inquiry tracking.
4. **Cross-Platform DSS Dashboard** — Consolidates spatial insights, yield forecasts, inventory levels, and sales analytics into visual charts and summary reports for informed operational planning.

---

## 👥 User Roles & Platforms

| Role | Platform | Primary Capabilities |
| :--- | :--- | :--- |
| **Organization Administrator** | **Flutter Web** | Manages farmer & farm registries, views GIS production maps and DSS analytics, reviews ML yield forecasts, verifies institutional buyers, updates consolidated inventory listings, and approves/tracks buyer order inquiries. |
| **Field Officer** | **Flutter Android** | Conducts on-site farm visits to register partner smallholder farmers, plot GPS farm boundary polygons/coordinates, update bearing-tree counts, and encode periodic harvest records on behalf of farmers. |
| **Institutional Buyer** | **Flutter Web** | Browses verified consolidated coconut inventory, reviews transparent pricing and forecasted harvest schedules, and submits/tracks bulk order inquiries. |

> **Field Officer-Mediated Encoding:** To accommodate limited smartphone access and varying digital literacy among smallholder farmers, Field Officers encode farm and harvest records on behalf of partner farmers.

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend (Cross-Platform)** | **Flutter** (Dart) | Single codebase targeting **Web** (Admins & Buyers) and **Android** (Field Officers). |
| **GIS Mapping** | **`flutter_map`**, `latlong2`, OpenStreetMap, GeoJSON | Free, cross-platform interactive maps with farm polygons, tree-density styling, and production heatmaps. |
| **DSS Data Visualization** | **`fl_chart`** | Interactive KPI trends, actual-vs-predicted yield graphs, and sales analytics charts. |
| **Unified Backend & ML API** | **Python FastAPI** | Single REST API handling JWT authentication, 3-role RBAC, Farm/Harvest/Direct Trade/DSS endpoints, and ML yield prediction (`/predict`). |
| **Machine Learning** | **`scikit-learn`** (Regression) + **Open-Meteo API** | Supervised tabular regression (comparing Linear Regression, Random Forest, and Gradient Boosting) using historical harvest data + rainfall/temperature variables, evaluated with **MAE, RMSE, and $R^2$**. |
| **Spatial Database** | **Neon PostgreSQL + PostGIS** | Relational SQL storage for DSS/trade analytics + native PostGIS geometry columns (`Point`, `Polygon`, `ST_Area`) for GIS mapping. |

---

## 🎯 Scope, Limitations & Quality Evaluation

### Key Boundaries
* **Geographic & Organizational Coverage:** Scoped specifically to the registered partner farms and operations of the partner coconut NGO/cooperative in Cavite (not a province-wide census).
* **Direct Trade Inquiry Workflow:** Supports verified buyer accounts, product listings, transparent pricing, inventory allocation, and inquiry tracking. Automated online payment gateways/escrow and live delivery fleet GPS tracking are outside scope; payment settlement and logistics remain handled directly between the organization and buyers.
* **Platform Deployment:** Native mobile deployment targets **Android** (matching local field-officer devices); iOS and desktop users access the platform via the **Web** portal in modern browsers.
* **Offline ML Training & Exclusions:** ML models are trained offline on historical harvest and weather datasets (manually retrained as new seasonal data accumulates). IoT soil sensors, drone/satellite imagery analysis, pest/disease image detection, and payroll/accounting are excluded.

### Software Quality Evaluation
CocoSmart is evaluated among organization stakeholders (administrators, field officers, partner buyers) and IT experts using the **ISO/IEC 25010** software quality model across four characteristics:
1. **Functional Suitability**
2. **Usability**
3. **Performance Efficiency**
4. **Reliability**

---

## 📂 Repository Contents

### Current Files
```text
CocoSmart/
├── README.md                             # Project overview, architecture, scope & roadmap
└── .gitignore                            # Git exclusions for Flutter, Python, Node & Office files
```

### Planned Project Structure
```text
CocoSmart/
├── frontend/                             # Flutter cross-platform app (Web + Android)
│   ├── lib/
│   │   ├── core/                         # Theme, constants, API client & role routing
│   │   ├── features/
│   │   │   ├── auth/                     # Login & 3-role access flow
│   │   │   ├── gis_map/                  # flutter_map farm polygons, GPS pins & heatmaps
│   │   │   ├── yield_prediction/         # Seasonal ML forecast UI & weather simulator
│   │   │   ├── direct_trade/             # Inventory listings, buyer verification & order inquiries
│   │   │   ├── dss_dashboard/            # fl_chart analytics, KPIs & summary reports
│   │   │   └── field_officer/            # Mobile farm registration & harvest logger
│   │   └── main.dart
│   └── pubspec.yaml
├── backend/                              # Unified Python FastAPI + ML server
│   ├── app/
│   │   ├── api/                          # Auth, Farms/GIS, Harvests, Direct Trade, DSS & Predict routes
│   │   ├── models/                       # SQLAlchemy / PostGIS ORM models
│   │   ├── schemas/                      # Pydantic request/response schemas
│   │   └── ml/                           # Trained scikit-learn model (.joblib) & Open-Meteo client
│   └── requirements.txt
├── ml/                                   # Dataset cleaning scripts, model training & MAE/RMSE/R² evaluation
└── docs/                                 # Capstone documentation, ERD, system architecture & diagrams
```

---

## 🗓️ Project Timeline (Chapters 1–4)

| Phase | Target Window | Key Deliverables |
| :--- | :--- | :--- |
| **Phase 1: Pre-Capstone & Chapter 1** | Oct 6 – Dec 20, 2026 | Title Defense *(Oct 6)*, Advising Contract & Topic Approval *(Nov 9)*, Chapter 1 finalization, Partner NGO / PCA Cavite outreach. |
| **Phase 2: Chapters 2–3 & Data Gathering** | Dec 7, 2026 – Jan 24, 2027 | Beneficiary interviews, harvest & weather CSV cleaning, Chapters 2–3, ERD, UI prototype & Proposal Defense. |
| **Phase 3: Core Foundation & GIS** | Jan 18 – Feb 28, 2027 | Flutter Web/Android setup, Neon PostgreSQL + PostGIS, FastAPI JWT/RBAC, Field Officer logging & `flutter_map` GIS polygons/heatmaps. |
| **Phase 4: ML Yield, Direct Trade & DSS** | Mar 1 – Apr 18, 2027 | Python `scikit-learn` training + FastAPI `/predict`, Direct Trade Portal, DSS Dashboard, QA & **Feature Freeze**. |
| **Phase 5: UAT, ISO/IEC 25010 & Chapter 4** | Apr 19 – May 24, 2027 | Stakeholder UAT, ISO/IEC 25010 surveys, ML accuracy validation, Chapter 4 Results & Discussion, Adviser sign-off. |

Full interactive tracking is maintained in the team's internal project Gantt chart workbook.

---

## 👨‍💻 Project Team

| Role | Name | Primary Responsibilities |
| :--- | :--- | :--- |
| **Project Manager** | Earl Dumancas | NGO/PCA Cavite outreach, dataset collection & cleaning, timeline tracking, adviser coordination |
| **System Analyst** | Jiyan Panganiban | Chapters 1–4 documentation, client interviews, ERD & UI wireframes, ISO/IEC 25010 evaluation |
| **Programmer** | Tito Pontañeles | Flutter (Web + Android), Neon PostgreSQL/PostGIS, `flutter_map` GIS, Python FastAPI & ML |
| **Capstone Adviser** | **Mr. Michael C. Galo** | Topic approval, technical guidance, manuscript review & pre-defense endorsement |

---

## 📄 Academic Notice

This repository is developed strictly for academic capstone research purposes. All stakeholder and farm records collected during system prototyping and evaluation are handled in compliance with the **Philippine Data Privacy Act of 2012 (RA 10173)**.
