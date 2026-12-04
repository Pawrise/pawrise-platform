# deploy/

Ce qui tourne sur les clusters Kubernetes : **k3s** en pré-prod, **kubeadm** sur la
démo AWS. Les deux environnements partagent les mêmes descriptions d'applications ;
seuls les réglages changent.

| Dossier | Contenu |
|---|---|
| `apps/<service>/` | Description commune d'une application (déploiement, service, ingress) |
| `envs/preprod/` | Réglages de la pré-prod : tags d'images, tailles, URL |
| `envs/aws-demo/` | Réglages de la démo AWS |
| `argocd/` | Applications Argo CD : quel dossier déployer sur quel cluster |

Argo CD surveille ce dossier et applique tout changement mergé sur `main` (GitOps).
Les images viennent de GHCR (`ghcr.io/pawrise/<service>`), construites par la CI de
chaque repo. Aucun secret en clair : ils seront chiffrés avec SOPS + age.
