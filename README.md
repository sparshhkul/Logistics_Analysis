![Logistics Strategic Planning & Data Analytics](assets/project-banner-motion-v5.svg)

# Logistics Strategic Planning & Data Analytics

An end-to-end logistics analytics case study completed during my YuvaIntern internship. I turned shipment records into operational KPIs, explored delay patterns, and evaluated baseline prediction and segmentation approaches.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit-learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-2563EB?style=flat-square&logo=python&logoColor=white)

## Results at a glance

| Measure | Result |
|---|---:|
| Source records | 180,519 |
| Non-cancelled delivery records | 172,765 |
| Late delivery rate (non-cancelled) | **57.29%** |
| Actual vs. scheduled shipping | 3.50 vs. 2.93 days |
| Average schedule variance | +0.57 days |
| Baseline regression MAE / RMSE | 0.987 / 1.267 days |

[View KPI output](charts/kpi_summary.csv) · [Regression metrics](charts/regression_metrics.csv)

## Business question

How can historical logistics records reveal delivery-performance issues and help prioritize operational investigations?

## Visual findings

| Delivery status | Shipping-mode performance |
|---|---|
| ![Delivery status distribution](charts/01_delivery_status_distribution.png) | ![Late delivery by shipping mode](charts/02_late_delivery_rate_by_shipping_mode.png) |
| Actual vs. scheduled days | Logistics segmentation |
| ![Shipping durations](charts/03_actual_vs_scheduled_shipping_days.png) | ![Logistics clusters](charts/09_logistics_clusters.png) |

## Analytical workflow

```mermaid
flowchart LR
    A[Data quality] --> B[Cleaning]
    B --> C[KPIs and EDA]
    C --> D[Regression]
    C --> E[Clustering]
    D --> F[Recommendations]
    E --> F
```

- **Preparation:** Validate types and missing values, drop unnecessary and sensitive columns, derive the delivery delay flag.
- **Analytics:** Exclude cancelled shipments from delivery KPIs and compare performance across modes, regions and segments.
- **Regression:** Use a preprocessing pipeline with Linear Regression to estimate actual shipping duration.
- **Segmentation:** Compare MiniBatchKMeans configurations; five clusters achieved the highest tested silhouette score (0.2516 in the committed evaluation).
- **Recommendations:** Investigate recurring delays and monitor service levels by shipping mode before taking operational action.

## Repository guide

| Location | Purpose |
|---|---|
| [python/](python/) | Data checks, cleaning, KPIs, EDA, regression and clustering scripts |
| [charts/](charts/) | Generated plots, metrics and analytical tables |
| `dataset/` | Source and cleaned data |

## Reproduce the analysis

Use Python 3 and run from the repository root in a virtual environment.

```bash
git clone https://github.com/sparshhkul/Logistics_Analysis.git
cd Logistics_Analysis
python -m venv .venv
# Activate .venv (Windows: .venv\\Scripts\\activate; macOS/Linux: source .venv/bin/activate)
pip install pandas numpy matplotlib scikit-learn
python python/week1_data_check.py
python python/week1_cleaning.py
python python/week1_kpi_analysis.py
python python/week1_eda.py
python python/week1_relationship_analysis.py
python python/week1_regression.py
python python/week1_clustering.py
```

## Limitations

Records may represent individual order items rather than unique orders. The analysis shows associations, not causal effects. Clustering is exploratory; regression metrics are retrospective and not a guarantee of future accuracy. Do not redistribute raw customer-level data without reviewing its provenance and privacy terms.

## Related work

[Exploratory visual analytics](https://github.com/sparshhkul/Logistic_EDA_-_visualization) · [Predictive logistics](https://github.com/sparshhkul/Logistics_data_Predictive_Optimization)

---

**Sparsh Kulshrestha** · MCA · Applied data & AI

[GitHub profile](https://github.com/sparshhkul) · [LinkedIn](https://www.linkedin.com/in/sparsh-kulshrestha-95555124a)
