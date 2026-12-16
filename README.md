# Code secret en couleurs

Jeu solo inspiré du Mastermind : retrouver quatre couleurs en dix essais.

**[Jouer](https://oririii.github.io/Code-secret/) · [Tester l’API](https://oririii.github.io/Code-secret/?test=1) · [Dépôt](https://github.com/Oririii/Code-secret)**

Version du jeu : **0.4.0**. API : **0.2**. Règles : **code-couleurs-1.0**. La revue du 16 décembre 2026 part du commit `78465fa` ; les fichiers du jeu sont inchangés depuis cette version. Le tag `jalon-1` existe ; le tag `final` reste à créer sur la version retenue pour J2.

## Jouer et comprendre les règles

Cliquer sur **Nouvelle partie**, choisir quatre couleurs de gauche à droite, puis valider. Chaque choix peut être modifié avant validation. Utiliser les indices et l’historique pour ajuster la proposition suivante.

- Six couleurs : rouge, bleu, vert, jaune, orange, violet. Les répétitions sont autorisées dans le secret et les propositions.
- **Bien placées** : bonnes couleurs aux bonnes positions. **Mal placées** : couleurs présentes ailleurs, après retrait des bien placées. Chaque occurrence compte une seule fois ; les indices ne désignent pas les positions.
- Une proposition valide consomme un essai. Une proposition incomplète ou invalide est refusée avec un message, sans modifier le compteur ni l’historique.
- Quatre bien placées donnent la victoire, y compris au dixième essai. Sinon, dix propositions valides donnent la défaite. Les commandes sont ensuite bloquées ; le secret reste caché.
- Nouvelle partie efface les essais et relance un tirage. Avant le démarrage, aucun code n’est tiré et le temps reste à zéro. Recharger remet le jeu en attente.
- Le chronomètre devient rouge et clignote **au-delà de cinq minutes** ; il n’impose aucune défaite. Il se fige à la fin. Avec la réduction des animations, le rouge reste fixe.

Source des règles : [énoncé du projet](https://docs.google.com/document/d/17RUqUnEvIilitiNSY1kbK0QT7vBVcUeAT3L6ONJN8XU/edit), édition 2.2 du 3 novembre 2026, annexe `code-couleurs-1.0`. Le [résumé du contrat API fourni](docs/api-0.2.md) complète ces règles. La revue suit aussi les critères d’évaluation version 1.5 du 15 décembre 2026 fournis par l’étudiante.

## Mes décisions et le rôle de Codex

J’ai demandé une présentation sobre et élégante dans des tons bruns, rose poudré, noir et beige. J’ai aussi demandé un chronomètre qui clignote en rouge après cinq minutes pour donner un sentiment d’urgence, et un démarrage uniquement après le clic sur « Nouvelle partie ».

J’ai confié à Codex la mise en œuvre, l’intégration de l’API et les tests automatisés. J’ai également essayé le jeu et l’API à la main. Les contrôles automatisés ci-dessous ont été exécutés par Codex ; ils ne remplacent pas mes explications personnelles ni l’essai sur un téléphone réel.

Ce projet m’a fait découvrir le vibe coding et m’a appris à utiliser Codex.

## Vérifications : attendu et obtenu

**Le 16 décembre 2026, sous Windows, Node.js et Chromium/Playwright 1.65.0 : 14 tests du moteur et 36 tests navigateur réussis localement**, dont 21 scénarios API. Les tests navigateur utilisent le vrai HTML et le même moteur que le jeu. La version applicative contrôlée est 0.4.0, fichiers identiques au commit `78465fa`. Les tests complétés et les observations personnelles ont été fusionnés dans `main`.

| Comportement | Action et attendu | Obtenu le 16 décembre |
| --- | --- | --- |
| Répétitions et ordre | Secret rouge–rouge–bleu–vert, proposition rouge–bleu–rouge–vert : 2 bien placées, 2 mal placées, 1 essai. | Même résultat dans l’état API, les couleurs et les indices visibles ; les neuf cas du contrat réussissent. |
| Modification avant validation | Remplacer le deuxième bleu par rouge pour obtenir le secret. Aucun essai avant validation, puis une seule entrée gagnante. | Compteur 0 puis 1 ; seule la proposition finale est enregistrée, indices 4/0. |
| Refus | Après deux essais, soumettre une proposition incomplète par l’interface puis par l’API : refus, historique et derniers indices conservés. | Même erreur `invalid-length`, compteur à 2, historique inchangé, message visible. Types, couleurs et priorités testés aussi. |
| Une seule partie | Alterner API et interface ; terminer par chacun des deux accès puis redémarrer par l’autre. | Historique commun, victoire/défaite au dixième essai, blocage après la fin et remise à zéro cohérents dans les quatre scénarios. |
| Fin à dix | Neuf propositions incorrectes, refus sans consommation, puis réponse exacte ; autre partie avec dix erreurs. | `won` à 10 et `lost` à 10 ; `game-finished` après la fin. |
| Lectures et copies | Modifier tableaux d’entrée, configuration et états retournés ; lire après un refus. | Partie interne inchangée ; lecture sans effet ; aucune solution dans l’état public. Un démarrage invalide conserve aussi écran et temps. |
| Démarrage et temps | Charger sans cliquer, démarrer, avancer l’horloge à 04:59, 05:00, 05:01, finir et recommencer. | Aucun tirage avant clic ; urgence uniquement au-delà de 05:00 ; poursuite possible, arrêt en fin et remise à zéro. Temps simulé. |
| Commandes et petit écran | Sélectionner/valider au clavier ; afficher à 390 px de large. | Test clavier réussi ; noms accompagnant les couleurs ; aucun débordement horizontal mesuré. Simulation, pas un essai sur smartphone réel. |

**Sur GitHub Pages le même jour : les 21 scénarios API réussissent également**, dans Chromium sous Windows, sur [le jeu publié en mode test](https://oririii.github.io/Code-secret/?test=1). Ils comparent aussi les couleurs, indices, messages, compteurs et commandes visibles, et comprennent des actions dans l’interface. Un test réussi prouve le scénario observé, pas l’absence de tout défaut. L’outil enseignant n’est pas fourni ; son résultat reste inconnu.

### Une correction réelle et sa preuve avant/après

À la version 0.3.0, le code était tiré au chargement. Après ma demande de démarrage explicite, le même essai de [démarrage](tests/start.spec.cjs) observait **4 appels au générateur**, alors que l’attendu était **0 avant clic**. La correction 0.3.1 a déplacé le démarrage derrière « Nouvelle partie » : **0 appel avant clic, puis 4 après**. La version 0.4.0 vérifiée le 16 décembre conserve ce résultat, même après six minutes simulées sans action. C’est une adaptation réelle à une demande, pas un défaut de calcul des indices inventé pour l’évaluation.

Les [vérifications historiques](docs/historique-verifications.md) conservent les observations précédentes et les essais manuels déclarés. Aucun défaut fonctionnel supplémentaire n’a été reproduit pendant la revue actuelle. Les captures de test sont désormais écrites dans `test-results/`, à l’intérieur du dépôt et hors des fichiers suivis par Git.

## Essais personnels

- **Essai réel sur smartphone : iPhone 14, Safari.** J’ai essayé les choix tactiles, la lisibilité des textes et l’accès aux boutons : tout fonctionnait correctement. Observation rapportée par l’étudiante le 16 décembre 2026, sans observation directe de son écran par Codex. La version d’iOS et la version du jeu au moment de cet essai n’ont pas été relevées ; ce résultat ne vaut pas pour tous les appareils.
- **Retour reçu :** un camarade a essayé mon jeu et l’API ; aucun bug n’a été signalé. Il s’agit d’un retour reçu, distinct du retour demandé après mon propre essai du jeu d’un camarade.
- **Mon essai du jeu d’un camarade :** j’ai trouvé les indications utiles pour comprendre mes erreurs et avancer plus facilement vers la solution. Comme amélioration, je proposerais une présentation plus sobre visuellement. Retour personnel communiqué le 16 décembre 2026 ; le nom du camarade n’est pas publié.

## Reprendre le projet et relancer les tests

Ouvrir `index.html` dans un navigateur suffit pour jouer localement. Aucun serveur, compte ni clé n’est nécessaire. Les fichiers se répartissent ainsi : `engine.js` pour règles/état, `app.js` pour interface/API/temps, `style.css` pour la présentation, `tests/` pour les contrôles. [AGENTS.md](AGENTS.md) indique la méthode de travail.

Pour les tests, avec Node.js et npm :

```sh
npm ci
npx playwright install chromium
npm test
```

`npm run test:unit`, `npm run test:browser` et `npm run test:api` permettent de séparer les contrôles. Pour viser le site publié, dans PowerShell :

```powershell
$env:CODE_SECRET_URL = 'https://oririii.github.io/Code-secret/'
npm run test:api
Remove-Item Env:CODE_SECRET_URL
```

Les dépendances et Chromium déjà téléchargés ont été réutilisés pour cette revue ; l’installation depuis zéro n’a pas été revérifiée. Les diagnostics et captures restent dans `test-results/` (ou le dossier de sortie choisi), hors Git.

En mode `?test=1`, `window.codeSecretTest.version` vaut `"0.2"`. L’objet est absent sans ce paramètre. `getConfig()` et `getState()` sont synchrones ; `startGame()` et `submitGuess()` renvoient des promesses. Exemple dans la console du navigateur :

```js
const api = window.codeSecretTest;
await api.startGame({ secret: ["rouge", "rouge", "bleu", "vert"] });
await api.submitGuess(["rouge", "bleu", "rouge", "vert"]);
api.getState(); // 1 essai, lastResult : { wellPlaced: 2, misplaced: 2 }
```

## Limites et remise J2

Pas de sauvegarde de partie : recharger remet en attente. Aucun essai exhaustif de tous les navigateurs/téléphones, aucune validation par l’outil enseignant. Le jeu reste sans paiement, serveur applicatif, classement en ligne, données personnelles ni service d’IA. PWA et mode hors ligne sont facultatifs.

Avant la remise du **18 décembre 2026 au soir** (heure et espace exacts sur Cyberlearn) :

1. Les observations de l’essai sur iPhone 14 avec Safari et mon retour sur le jeu d’un camarade sont renseignés ci-dessus.
2. Les améliorations et les observations personnelles sont fusionnées dans `main`. Repérer la version retenue avec le tag **final**, puis vérifier que GitHub Pages sert les mêmes fichiers du jeu. Les 21 scénarios API ont aussi réussi après la première fusion ; la deuxième fusion modifie uniquement le README.
3. Déposer sur Cyberlearn **jalon2_nomdefamille.docx**, avec mon nom à la place de nomdefamille, contenant les liens du dépôt, du jeu publié et le tag **final**.
4. Ajouter séparément une capsule individuelle de **4 à 5 minutes** : écran et voix, ou PowerPoint avec captures et voix intégrée. Montrer le jeu, une règle vérifiée, un test et une correction ; expliquer une décision avec Codex, un apprentissage et une limite réelle.

Les critères C1, C2 et C3 portent aussi sur mes explications et les preuves remises ; les tests seuls ne garantissent pas la validation. Aucun ZIP, rapport d’audit ni extrait de conversation n’est demandé. Vidéo, Word de remise et conversations restent hors GitHub public. L’étudiante effectue les dépôts Cyberlearn. Depuis le 16 décembre 2026, elle autorise Codex à publier directement les modifications du projet sur `main`.
