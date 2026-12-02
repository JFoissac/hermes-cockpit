---
titre: CONTEXT — HermesCockpit
projet: HermesCockpit
statut: actif
last_reviewed: 2026-11-19
context_for_commit: caeeb0e71cd6c57e390e08414f077395e9ccd929
genere_le: 2026-12-02T17:39:13+01:00
genere: scripts/devbrain/memory.py
---

# CONTEXT — HermesCockpit

> À lire **avant** de modifier ce projet. Généré depuis la fiche, git,
> les décisions et les statuts ; ne pas éditer à la main.

## Reprise

GUI desktop de supervision des agents Hermes/OpenCode + chat + dictée + aperçu

- État : **actif** · fiche revue le 2026-11-19
- Validation : non renseigné (aucun `status.json`)
- Bloquants / pièges : non renseigné

## Stack

Rust (axum, sqlx, reqwest) · React 18 · Vite · vitest

## Commandes

Voir `FICHE.md` (démarrage, tests, diagnostic).

## Décisions à respecter

- non renseigné (aucune ADR)

## Problèmes connus

- non renseigné

## En cours / à venir

- Inventaire exhaustif avec état FAIT / EN CHANTIER / À VENIR / MOCK et une preuve par ligne. Une note par feature complexe si utile.

## Derniers changements

- caeeb0e 2026-10-28 ci(macos): binaire universel au lieu de deux runners
- bf863fb 2026-10-28 ci: la release peut être complétée par plateforme
- 645f1f8 2026-10-28 chore(server): supprime un mut inutile (build sans avertissement)
- 6752345 2026-10-28 docs: documentation complète et captures de démonstration neutres
- f522eed 2026-10-28 Hermes Cockpit — cockpit local pour agents Hermes

## Références

- `FICHE.md` — présentation, démarrage, diagnostic
- `RUNBOOK.md` — absent
- `decisions/` — ADR (lecture seule via MCP)
- `bugs/`, `features/`, `architecture/` — détail
