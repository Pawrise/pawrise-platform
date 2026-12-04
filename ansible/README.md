# ansible/

Configuration des machines créées par `infra/`.

| Dossier | Contenu |
|---|---|
| `inventories/preprod/` | VPS de pré-prod |
| `inventories/aws-demo/` | Instances de la démo AWS |
| `roles/` | `common` (utilisateurs, SSH, pare-feu), `k3s` pour la pré-prod, rôles kubeadm pour la démo AWS |
| `playbooks/` | Un playbook par environnement : `preprod.yml`, `aws-demo.yml` |

_À faire._
