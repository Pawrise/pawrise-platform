# deploy/

Ce qui tourne sur les machines.

| Dossier | Cible | Format |
|---|---|---|
| `preprod/<vps>/` | VPS de pré-prod | `compose.yaml` + `.env.example` |
| `k8s/` | Cluster de démo AWS | Manifestes / valeurs Helm, Applications Argo CD |

Les images viennent de GHCR (`ghcr.io/pawrise/<service>`), construites par la CI de
chaque repo. Les vrais `.env` ne sont jamais commités : seulement les `.env.example`.
