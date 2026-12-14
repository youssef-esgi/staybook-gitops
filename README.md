# staybook-gitops — dépôt de configuration (TP Argo CD, ESGI)

Ce dépôt est la **source de vérité** de l'application StayBook sur Kubernetes.

| Dossier | Contenu |
|---------|---------|
| `kind-config.yaml` | cluster kind avec les redirections de ports (8080 Argo CD, 8081 StayBook) |
| `build-images.sh` | construit les 5 images StayBook et les charge dans kind |
| `argocd-install/` | installation d'Argo CD (manifests officiels + patchs Kustomize) |
| `apps/staybook/` | manifests du site : 2 PostgreSQL, hotels, reservations, gateway, front |
| `apps/concierge/` | manifests de l'IA métier : Ollama, Qdrant, rag-service |
| `argocd/` | les objets `Application` qui relient ce dépôt au cluster |

Les manifests sont **fournis** : le travail du TP porte sur Argo CD et la boucle GitOps.
