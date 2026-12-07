# EGEN Plugin Manager

Service qui est l'autorité d'installation, d'activation et d'exploitation des plugins (pour l'instance) : API `plugin-manager/v1`, store PostgreSQL, sources et bundles OCI, vérification cosign et politiques OPA (ADR-16), adaptateurs d'exécution, stockage d'assets (`AssetStore`, ADR-18), autorisations OpenFGA, Registre du Core.

- **Langage** : Go ≥ 1.23 (ADR-15)
- **Visibilité** : public

## Règles de travail

- Source normative : [étude technique et architecture cible](https://github.com/amourgit/Frontend-esm-framework/tree/main/docs/systeme-plugin-complet) et son Annexe A (règles de développement).
- Décisions d'architecture : [registre des ADR](https://github.com/amourgit/Frontend-esm-framework/tree/main/docs/systeme-plugin-complet/adr) (tous signés). Toute dérogation passe par un nouvel ADR.
- Un ticket = une branche = une demande de fusion (< 600 lignes hors tests) ; commits citant l'identifiant du ticket.
- `main` protégée : CI verte obligatoire. Aucun secret dans le dépôt (gitleaks en CI).
- Licence : Apache-2.0.

## Règle d'architecture (testée en CI dès `internal/runtime`)

Aucun import de Kubernetes ou de Flux hors de `internal/runtime/kubernetes`.

## Démarrage

Aucun code pour l'instant : ce dépôt démarre à la phase 4 (tickets PM-xx). Le contrat `api/openapi.yaml` est la source de vérité de l'API.
