# Refonte Planner / Generator / Evaluator

**Date :** 2026-04-10
**Contexte :** Application du framework Anthropic Agent Harness (2026) à Powers4All
**Principe directeur :** Chaque composant d'un harness encode une hypothèse sur ce que le modèle ne sait pas faire seul. Avec Opus 4.6, la plupart de ces hypothèses sont caduques.

---

## Objectifs

1. **Élaguer** les skills/mécanismes devenus superflus avec Opus 4.6
2. **Restructurer** les skills pour correspondre au pattern Planner / Generator / Evaluator
3. **Ajouter l'évaluation graduée** avec rubrics — le composant manquant le plus impactant

---

## Décisions de design

### 1. Simplification de `writing-plans` (Planner)

Le skill passe de micro-tâches détaillées à un PRD léger.

| Avant | Après |
|---|---|
| Micro-tâches de 2-5 min avec chemins de fichiers | Objectifs produit avec user stories |
| Plan de 50+ lignes techniques | PRD de 10-15 lignes métier |
| Sprint contracts entre Planner et Generator | Le Generator reçoit le PRD et s'organise |
| Durées estimées par étape | Critères d'acceptation par fonctionnalité |

**Disparaît :** fragmentation en micro-tâches, durées, chemins de fichiers, sprint contracts.
**Reste :** plan écrit et commité, validation utilisateur, sauvegarde dans `docs/`.

### 2. Nouveau skill `evaluate` (Evaluator)

Un skill transversal d'évaluation graduée, toujours exécuté par un agent séparé de celui qui a implémenté.

**Principes :**
- Toujours un agent séparé du Generator (règle non-négociable)
- Scoring gradué 1-10 par critère (pas de binaire pass/fail)
- Feedback structuré renvoyé au Generator pour itération
- Résumé simplifié en langage métier dans le navigateur

**Rubrics par workflow :**

| Workflow | Critères |
|---|---|
| Feature (évolution) | Adéquation fonctionnelle, qualité du code, cohérence UX, robustesse |
| Bug fix (investigate) | Correction effective, non-régression, défense en profondeur, couverture du cas |
| Style (preview) | Fidélité au preview approuvé, cohérence visuelle, absence d'effets de bord |

**Boucle d'itération :**
- Score moyen < 8/10 : feedback au Generator, nouvelle itération
- Score moyen >= 8/10 : validé, résumé poussé dans le navigateur

**Audience des scores :**
- Scores détaillés : internes à la boucle agent (pilotent l'itération)
- Résumé simplifié : visible dans le navigateur ("Qualité vérifiée" + points forts/faibles en langage métier)

### 3. Nouveau skill `implement` (Generator)

Fusion de `executing-plans`, `subagent-driven-development` et `dispatching-parallel-agents`.

**Principes :**
- Reçoit le PRD du Planner, implémente feature par feature
- Trouve son propre chemin technique (pas de micro-guidance)
- Utilise des subagents quand c'est réellement utile (tâches parallèles indépendantes), pas par défaut
- Passe le relai à `evaluate` après chaque feature
- Itère sur le feedback de l'Evaluator jusqu'à score >= 8/10

**Disparaît :**
- Sélection de modèle par tâche (cheap/standard/capable)
- Prompts dédiés par rôle (implementer-prompt.md, spec-reviewer-prompt.md, code-quality-reviewer-prompt.md)
- Statuts complexes (DONE_WITH_CONCERNS, NEEDS_CONTEXT, BLOCKED) — remplacés par le score gradué
- Human-in-loop obligatoire entre chaque batch
- `dispatching-parallel-agents` comme skill séparé

### 4. Impact sur les workflows existants

L'évaluation graduée est greffée uniquement là où elle apporte de la valeur — quand du code est produit.

| Workflow | Produit du code ? | Évaluation graduée ? |
|---|---|---|
| `investigate` (diagnostic seul) | Non | Non |
| `investigate` (avec fix) | Oui | Oui — rubric "bug fix" |
| `explain` | Non | Non |
| `preview` (aperçu seul) | Non | Non |
| `preview` (avec application) | Oui | Oui — rubric "style" |
| Évolution (via `start`) | Oui | Oui — rubric "feature" |

---

## Cartographie des skills

### Skills supprimés (5)

| Skill | Raison |
|---|---|
| `executing-plans` | Absorbé par `implement` |
| `subagent-driven-development` | Absorbé par `implement` |
| `dispatching-parallel-agents` | Absorbé par `implement` |
| `requesting-code-review` | Absorbé par `evaluate` |
| `verification-before-completion` | Absorbé par `evaluate` |

### Skills modifiés (2)

| Skill | Modification |
|---|---|
| `writing-plans` | Micro-tâches → PRD léger (user stories + critères d'acceptation) |
| `investigate` / `preview` | Ajout d'un appel à `evaluate` quand ils produisent du code |

### Skills ajoutés (2)

| Skill | Rôle |
|---|---|
| `implement` | Generator — implémente feature par feature, itère sur le feedback |
| `evaluate` | Evaluator — agent séparé, rubrics graduées, feedback + résumé navigateur |

### Skills inchangés (3)

| Skill | Raison |
|---|---|
| `start` | Orchestrateur d'entrée |
| `explain` | Ne produit pas de code |
| `using-pa` | Injection de contexte session |

### Architecture résultante

```
start (orchestrateur)
  |-- investigate --(si fix)--> implement --> evaluate
  |-- explain                    (pas de code)
  |-- preview ----(si apply)--> implement --> evaluate
  +-- évolution --> writing-plans --> implement --> evaluate
                     (Planner)      (Generator)   (Evaluator)
```

**De 11 skills à 7 skills.**

---

## Ce qui est explicitement conservé des anciens frameworks

| Origine | Ce qu'on garde |
|---|---|
| BMAD | Génération de PRD (via `writing-plans` simplifié) |
| Superpowers | Évaluation séparée, mentalité test-first (via `evaluate`) |
| BMAD | Review multi-angles (via rubrics de `evaluate`) |
| Powers4All | Workflows investigate/explain/preview, communication métier, interface navigateur |

## Ce qui est explicitement supprimé

| Pattern | Raison |
|---|---|
| Task sharding (micro-tâches 2-5 min) | Opus 4.6 gère la décomposition seul |
| Context resets | Opus 4.6 ne perd pas la cohérence en contexte long |
| Sprint contracts | Opus 4.6 n'a pas besoin de contrats pré-négociés |
| Sélection de modèle par tâche | Un seul modèle capable suffit |
| Évaluation binaire pass/fail | Remplacée par scoring gradué |
| Self-evaluation | Remplacée par agent séparé |
