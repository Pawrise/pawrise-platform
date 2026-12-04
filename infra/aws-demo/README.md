# infra/aws-demo/

Cluster de démo sur AWS (Paris, `eu-west-3`), en deux couches :

- `persistent/` : ce qui doit survivre entre deux démos (Elastic IP, disques de
  données, S3). Coût fixe faible même quand tout est éteint.
- `ephemeral/` : réseau et instances, créés avant une démo et détruits après pour
  économiser les crédits.

_À faire._
