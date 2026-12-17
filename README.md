# Distributed computing projects

**Ray Odian-Floyd** · [GitHub profile](https://github.com/rodian-floyd24)

These projects show two ways to build a service on AWS. Start with a small inventory API to follow a request from a browser to a database, or explore a claims application that connects distributed data processing to a predictive model.

## [Medicare claims risk application](https://github.com/rodian-floyd24/project2_high_cost_claim_classifier)

**Databricks · PySpark · MLflow · FastAPI · Streamlit**

A pipeline converts synthetic Medicare claims into yearly profiles. A scoring service estimates the risk of high costs in the following year. The dashboard lets an analyst compare simulated outreach scenarios.

The top 10% of records ranked by gradient boosting contained **43% of high-cost cases** on a held-out test set of 33,857 beneficiary-years.

[Preview the app](https://github.com/rodian-floyd24/project2_high_cost_claim_classifier/blob/main/report_artifacts/submission_evidence/live_app_home_2026-05-12.png) · [Compare the models](https://github.com/rodian-floyd24/project2_high_cost_claim_classifier/blob/main/report_artifacts/final_results_table.md) · [Inspect the pipeline](https://github.com/rodian-floyd24/project2_high_cost_claim_classifier/tree/main/databricks)

## [Serverless inventory API](https://github.com/rodian-floyd24/distributed-computed-wk3)

**Python · AWS Lambda · API Gateway · DynamoDB · AWS SAM**

A client writes an item with `POST /items` and retrieves it with `GET /items/{id}`. The infrastructure template defines the routes, permissions and storage. The browser tester displays the response status and JSON.

[Trace a request](https://github.com/rodian-floyd24/distributed-computed-wk3/blob/main/src/handler.py) · [Read the infrastructure template](https://github.com/rodian-floyd24/distributed-computed-wk3/blob/main/template.yaml) · [See the example requests](https://github.com/rodian-floyd24/distributed-computed-wk3/tree/main/events)

## More projects

[Renovation cost calculator](https://github.com/rodian-floyd24/realbooks-regional-cost-model) · [Flood mapping and claims](https://github.com/rodian-floyd24/Deep-Learning-Final-Project) · [Municipal bonds](https://github.com/rodian-floyd24/GATOR) · [NFL passing](https://github.com/rodian-floyd24/applied-stats) · [Online retail](https://github.com/rodian-floyd24/Project2-DataMunging)
