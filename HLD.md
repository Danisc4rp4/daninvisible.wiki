GCP Account:
there is a single account with many Projects.

- cicd: Project with:
  1. Kubernetes cluster Dev to deploy on Dev clusters all projects.
  2. Kubernetes cluster Test to deploy on Test clusters all projects.
  3. Kubernetes cluster Prod to deploy on Prod clusters all projects.
  Domain: daninvisible.space
  All clusters have their own Observability Stack [Observability Stack](https://grafana.com/about/grafana-stack/).
  Grafana cicd dev: grafana.dev.daninvisible.space
  Grafana cicd test: grafana.test.daninvisible.space
  Grafana cicd prod: grafana.daninvisible.space
  
- daninvisible.me: Project with:
  1. Kubernetes cluster Dev
  2. Kubernetes cluster Test
  3. Kubernetes cluster Prod
  Domain: daninvisible.me
  All clusters have their own Observability Stack [Observability Stack](https://grafana.com/about/grafana-stack/).
  Grafana dev: grafana.dev.daninvisible.me
  Grafana test: grafana.test.daninvisible.me
  Grafana prod: grafana.daninvisible.me
  Frontend Dev: www.dev.daninvisible.me
  Frontend Test: www.dev.daninvisible.me
  Frontend Prod: www.dev.daninvisible.me



  
  