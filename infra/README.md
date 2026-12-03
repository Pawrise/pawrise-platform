# infra/

Création des machines avec OpenTofu. Une étape = un dossier = un state.

| Dossier | Contenu | Cycle de vie |
|---|---|---|
| `bootstrap/` | Bucket S3 et verrou du remote state | Lancé une seule fois |
| `preprod/` | VPS de pré-prod, pare-feu, DNS | Permanent |
| `aws-demo/persistent/` | Elastic IP, disques de données, S3, budget, IAM | Permanent, jamais détruit |
| `aws-demo/ephemeral/` | VPC, security groups, instances EC2 | `apply` avant une démo, `destroy` après |

Le state de chaque dossier est stocké dans le bucket créé par `bootstrap/`.
Aucun state ni `*.tfvars` réel n'est commité.
