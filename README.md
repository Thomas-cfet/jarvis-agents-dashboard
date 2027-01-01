# Jarvis, tableau de bord d'agents

Poste de pilotage pour une équipe de sept agents IA qui font tourner une agence d'automatisation : missions, tâches en retard, prospects, catalogue et validations, avec un assistant à qui l'on parle ou écrit.

![La page Commande](docs/apercu.jpg)

> Version de démonstration : les prospects et les tâches de ce dépôt sont **fictifs**. Les identifiants de mes documents ont été remplacés par des repères comme `ID_CATALOGUE`.

## Ce que fait la page

- **Commande** : un nuage de points réagit à la voix, chaque branche est un agent.
- **Missions** : une demande est découpée en étapes, confiées aux agents dans le bon ordre.
- **Validation humaine** : aucun email ne part sans un accord explicite. La page vérifie elle-même les mots du dernier message : ni le modèle, ni un texte lu sur le web, ne peut approuver à ma place.
- **Données** : un prospect est affiché sans ses coordonnées dans ce qui est envoyé au modèle.
- Thème clair ou sombre, français ou anglais, recherche rapide, notes et post-it.

## Où elle tourne

C'est un artefact Claude. Elle utilise `window.claude` pour le modèle, la mémoire partagée et les connecteurs. Ouverte ailleurs, elle passe en démonstration : on peut naviguer, mais Jarvis ne répond pas et rien n'est gardé.

Pour la relier à tes propres documents : remplace `SHEET`, `CAT`, `PLAN` et `REP` en haut du script, puis le chemin et l'identifiant de projet de la section « agents sur le PC ».

## Pas inclus

La copie des 20 pipelines open source que la page sait parcourir (`biblio/`). Leurs liens et leurs licences sont dans [pipelines-open-source-pme](https://github.com/Thomas-cfet/pipelines-open-source-pme).

## Limites

La voix, le micro et le pilotage du PC ont été testés avec des simulations, pas encore en usage réel prolongé.

Direction visuelle travaillée avec la skill Unslop de heydamir (CC BY 4.0).

---

Projet de Thomas Coiffet, réalisé avec Claude.
