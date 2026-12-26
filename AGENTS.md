# Règles communes

Mission du réseau mobile multi-universitaire lancé à l’IUA — Découvrir. Rencontrer. Exister.
L’accès aux fonctions sociales essentielles reste gratuit. Identifier toute promotion payante. Préserver la visibilité des nouveaux venus.

## Travail à deux

- Un responsable de réalisation et un autre de revue par ticket. Inverser les rôles au ticket suivant. Une branche par tâche. Documenter les décisions dans docs/decisions.md.
- Consulter les conventions et composants avant toute modification. Si l’interface manque de clarté, étudier deux parcours comparables et consigner la décision avec les liens consultés. Ne jamais inventer une référence.
- Laisser à Emmanuel les arbitrages de marque, dépenses, fusion, mise en production et modifications sensibles. Utiliser des données fictives. Ne pas placer de secrets dans le client, les logs ou les captures.
- Après correction, rejouer le scénario défaillant. Ne déclarer que les tests réellement exécutés avec environnement et résultat.

## Review guidelines

- Bloquant si des données privées sont exposées, si un utilisateur accède sans autorisation aux données d’un autre ou si le parcours principal est cassé.
- Contrôler les états vide, erreur, chargement, hors connexion et le retour arrière. Tester les textes longs et les petites largeurs.
- Pour les changements visuels, comparer les captures Android avec les critères du ticket. Pour les données, vérifier les permissions avec deux comptes et deux campus de test.
- Si un désaccord persiste, proposer un test reproductible et transmettre uniquement l’arbitrage restant à Emmanuel.
