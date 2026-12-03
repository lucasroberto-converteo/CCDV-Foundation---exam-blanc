# Examen blanc · Claude Certified Developer – Foundations (CCDV-F)

Examens blancs pour préparer la certification Claude Certified Developer – Foundations, au choix depuis la page d'accueil :

| Examen | Questions | Organisation | Base |
|---|---|---|---|
| Examen 1 · CCDV-F difficile | 53 (dont 9 à réponses multiples) | 8 domaines, répartis selon les poids officiels | Guide d'examen officiel CCDV-F v1.0 et documentation Anthropic (platform.claude.com, code.claude.com, modelcontextprotocol.io) |
| Examen 2 · Practice guide (non officiel) | 53 (une seule réponse par question) | Ordre d'origine, par blocs de 10 | Guide d'entraînement non officiel « Claude Certified Developer — Foundations » ; explications en anglais reprises telles quelles |

**Lancer l'examen :** https://lucasroberto-converteo.github.io/CCDV-Foundation---exam-blanc/

## Répartition des 53 questions

Le nombre de questions par domaine suit les poids du guide d'examen v1.0 (juillet 2026) :

| Domaine | Poids officiel | Questions |
|---|---|---|
| 1. Agents and Workflows | 14,7 % | 8 |
| 2. Applications and Integration | 33,1 % | 17 |
| 3. Claude Code | 3,1 % | 2 |
| 4. Eval, Testing, and Debugging | 2,6 % | 1 |
| 5. Model Selection and Optimization | 16,8 % | 9 |
| 6. Prompt and Context Engineering | 11,0 % | 6 |
| 7. Security and Safety | 8,1 % | 4 |
| 8. Tools and MCPs | 10,6 % | 6 |

## Qualité des distracteurs

Les mauvaises réponses sont écrites pour être crédibles : même longueur que la bonne réponse, même niveau de détail, pas de formulations absolues qui trahissent la réponse. Contrôle fait sur l'examen 1 :

- la bonne réponse est l'option la plus longue dans 14 questions sur 53, et la plus courte dans 14 sur 53 (le hasard donne environ 13) ;
- aucune option correcte ne dépasse de plus de 12 % la longueur moyenne des distracteurs.

Les énoncés et les options sont en anglais, comme le vrai examen. Les explications de la correction sont en français.

## Fonctionnement

- Sidebar avec toutes les questions, regroupées par domaine ; une question répondue y apparaît en couleur, et on peut revenir dessus à tout moment.
- Les réponses sont mélangées à chaque nouvel examen ; aucune correction n'est affichée avant la soumission.
- Questions à réponses multiples (« Select TWO ») : le nombre de réponses attendu est affiché, et le point n'est accordé que si toutes les bonnes réponses sont cochées.
- Chrono de 120 minutes, non bloquant : il passe en négatif une fois le temps écoulé. Un clic dessus le met en pause.
- Bouton « Soumettre l'examen » sur la dernière question, avec confirmation s'il reste des questions sans réponse.
- Résultats : score, pourcentage, verdict (seuil indicatif de 72 % ; le vrai examen utilise un score pondéré de 720/1000), temps passé, score par domaine et correction détaillée avec explications.
- La progression de chaque examen est sauvegardée séparément dans le navigateur (localStorage) : un rafraîchissement ne fait rien perdre, chrono compris.
- Raccourcis clavier : 1–5 (ou A–E) pour répondre, ← → pour naviguer.

## Ajouter un examen

Créer `data/<id>.js` sur le même modèle que `data/ccdvf-1.js` (`window.EXAMS.push({...})`), puis l'ajouter dans `index.html` avant `app.js`. Chaque question a un `scenario` (le domaine), une `situation`, une `question`, des `options` (A à E), `select` (nombre de réponses attendues), `correct` (une lettre ou une liste) et une `explanation`.

## En local

Aucune dépendance : ouvrir `index.html` dans un navigateur.

## Avertissement

Questions inédites rédigées pour l'entraînement. Ce ne sont pas des questions du vrai examen, et ce dépôt n'est pas affilié à Anthropic. Les faits techniques ont été vérifiés dans la documentation publique en novembre 2026 ; certaines réponses portent sur les modèles actuels (famille 5.x) et peuvent évoluer.
