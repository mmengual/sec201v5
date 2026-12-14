# sec201v5 — SUSE Storage et SUSE Security par Fleet (SEC201 v5, exercice 3-2)

Manifestes Fleet de l'exercice 3-2 du cours SEC201 v5 (SUSE Security
Deployment and Operations) dans les labs ZenOps : SUSE Storage (Longhorn) puis
SUSE Security (NeuVector) sur les clusters qui portent le label
`needs-security=true`.

Copie de `https://github.com/peteingithub/sec201v5` (branche `master`), le dépôt
que cite le manuel de lab, avec 4 corrections :

- les charts se lisent en HTTP sur
  `https://raw.githubusercontent.com/rancher/charts/release-v2.15`. Depuis
  décembre 2026, l'index de `charts.rancher.io` pointe vers des charts OCI de
  `registry.suse.com` dont l'étiquette remplace `+` par `_`, et Fleet 0.16
  (Rancher 2.15) les refuse : « chart reference and version mismatch » ;
- le chart NeuVector est en `110.0.1+up2.11.1`, la version de l'exercice 3-1 :
  `110.0.0+up2.11.1` n'existe pas ;
- le domaine du lab est `example.com` (`rancher.example.com`) au lieu de
  `sec201v5.com`.
- `force: true` est retiré de `security/core/fleet.yaml` : avec lui, chaque
  mise à jour par Fleet fait un `helm upgrade --force`, qui vide le Secret
  `neuvector-internal-certs`. Le nouveau controller retombe sur la CA interne
  par défaut, expirée le 17/05/2026, et ne démarre plus (bonus 05-4 à 10-4).

L'App Bundle doit s'appeler `security-with-storage` : les clés `dependsOn`
citent ce nom.
