# DwK-2025-gitops

This repository contains the declarative approach for the project application developed for the DevOps with Kubernetes course. The main repository is https://github.com/dev0T/DwK-2025.

The application is setup to ArgoCD by using the following command from the root folder: 

`kubectl apply -n argocd -f the_project/production.yaml` for production

`kubectl apply -n argocd -f the_project/staging.yaml` for staging