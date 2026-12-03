# pawrise-platform

Infrastructure et déploiement de Pawrise : tout ce qu'il faut pour passer d'un clone
du repo à une plateforme qui tourne.

## Organisation

| Dossier | Rôle | Outil |
|---|---|---|
| `infra/` | **Créer** les machines (VPS, réseau, disques, IP) | OpenTofu |
| `ansible/` | **Configurer** les machines (sécurité, Docker, Kubernetes) | Ansible |
| `deploy/` | Décrire **ce qui tourne** dessus (compose, Kubernetes) | Docker Compose, Argo CD |
| `scripts/` | Enchaîner les étapes en une commande | Bash |
| `docs/` | Décisions (ADR), Delta Log, roadmap, schémas | |

## Environnements

- **Pré-prod** : quelques VPS en Docker Compose, allumés en continu.
- **Démo AWS** : cluster Kubernetes (kubeadm), allumé seulement pour les keynotes,
  les démos et les tests de toute la chaîne.

## Démarrage

_À écrire au fur et à mesure : prérequis, commandes, temps de mise en route._
