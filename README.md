# Hi, I'm Vijay

I build machine learning and data systems end to end: pipelines that run on a schedule, models
measured against an honest baseline, and services with tests and CI. Every number below links to
the run or file it came from.

## Selected work

| Project | What it is | Result | Stack |
|---|---|---|---|
| [GridPulse](https://github.com/vijaykrishna11/gridpulse) | Hourly US electricity-demand pipeline and day-ahead forecaster for 20 grid regions, scored against the EIA's own published forecast | 6.03% average error over 56 days, against 8.90% for EIA's forecast ([run](https://github.com/vijaykrishna11/gridpulse/actions/runs/49712401608)) | BigQuery, dbt, GitHub Actions, MLflow, FastAPI, $0 to run |
| [MovieMatch](https://github.com/vijaykrishna11/moviematch) | Two-stage recommender on MovieLens 32M with a strict time-based split, plus a simulated A/B test (power analysis, CUPED, mSPRT) | LambdaRank re-ranking: NDCG@10 0.1673 against 0.1302 for the best retrieval blend | PySpark ALS, LightGBM, FastAPI, Docker |
| [Fraud Detection System](https://github.com/vijaykrishna11/Fraud-Detection-System) | Fraud scoring treated as a decision system: cost-based thresholds, explainability, drift monitoring, real-time and batch paths | On the real IEEE-CIS transactions: test PR-AUC 0.546 against a 3.5% base rate; at a 1% review rate, precision 0.88 and recall 0.25 | XGBoost, scikit-learn |
| [DenialPath](https://github.com/vijaykrishna11/Denialpath) | Medicare Advantage denial-appeal copilot: extraction, a versioned deadline rules engine, retrieval from pgvector, and a cited draft that a verifier checks | Filing deadline right on 100% of the 40-letter test3 split; [live demo](https://denialpath-demo.onrender.com/) (synthetic letters) | FastAPI, Postgres + pgvector, Docker Compose |
| [Care Navigator Agent](https://github.com/vijaykrishna11/care-navigator-agent) | Plain-language provider search that maps everyday words to the NUCC taxonomy and refuses medical advice by design | Top-1 specialty routing 0.917 on 120 labelled queries; refusal accuracy 1.000; evals gate CI | BM25 + dense retrieval, TF-IDF baseline |
| [HPT-LA](https://github.com/vijaykrishna11/hpt-la) | Can software find LA County hospitals' price files the way CMS's rules intend? | 24 of 49 hospitals fully machine-discoverable ([dashboard](https://public.tableau.com/app/profile/vijay.krishna8665/viz/HPT-LACanamachinefindLAhospitalspricefiles/Dashboard1)) | Python, Tableau |

More: [DocFit AI](https://github.com/vijaykrishna11/docfit-ai) (provider search on real NPPES data,
React and PostgreSQL), [Medicare Part D spending prediction](https://github.com/vijaykrishna11/healthcare-drug-spending-prediction),
[human action recognition with a 3D CNN](https://github.com/vijaykrishna11/human-action-recognition-3dcnn)
and [IPL match analysis in Tableau](https://github.com/vijaykrishna11/IPL-Data-Analysis).

