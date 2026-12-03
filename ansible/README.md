# ansible/

Configuration des machines créées par `infra/`.

| Dossier | Contenu |
|---|---|
| `inventories/preprod/` | VPS de pré-prod |
| `inventories/aws-demo/` | Instances de la démo AWS |
| `roles/` | `common` (utilisateurs, SSH, pare-feu), `docker`, `compose-deploy`, rôles Kubernetes |
| `playbooks/` | Un playbook par environnement : `preprod.yml`, `aws-demo.yml` |

_À faire._
