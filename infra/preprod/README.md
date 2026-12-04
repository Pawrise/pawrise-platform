# infra/preprod/

Machines de la pré-prod (hébergeur à confirmer), sur lesquelles tourne un cluster
**k3s** : un Kubernetes léger, installé par Ansible.

- Un VPS principal (12 à 16 Go) : serveur k3s, Argo CD, monitoring et applications.
- D'autres machines peuvent rejoindre le cluster comme nœuds supplémentaires,
  à travers le réseau privé.

_À faire._
