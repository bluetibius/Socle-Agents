# Modèle commun de rapport critique

Utilisé par `analyse-critique` et `verification-apres-chantier`. Adapter la
longueur à la matière vérifiée ; aucun quota de pages ou de constats.

## Preuves et appréciation

Chaque constat porte un identifiant stable (par exemple SEC-01, LOG-01,
QUAL-01, UX-01, OPS-01), un titre, l'axe, le périmètre/version concerné,
le statut de preuve (mesuré, déduit ou à confirmer), l'impact et ses conditions,
une preuve localisable (fichier et lignes au commit lu, requête datée, journal
ou capture expurgée), une recommandation et un critère de fermeture observable.
Une hypothèse ne devient pas une vulnérabilité confirmée. Une recherche sans
résultat ne prouve pas une absence dans tout le produit.

Séparer gravité et ordre de traitement : critique, majeure, modérée ou mineure
selon l'impact et l'exposition ; P0 à P3 selon l'urgence et les dépendances.
Expliquer le classement, notamment tout P0. Une préférence visuelle se présente
comme telle ; un risque financier ou de sécurité précise son scénario.

Toute métrique donne sa source, sa méthode et son périmètre. Un volume de tests
n'est pas une couverture ; du code trouvé n'est pas une fonction exercée.
Les notes par axe sont facultatives : si utilisées, expliciter l'échelle et
les preuves qui motivent le jugement, sans fausse précision ni note pour un
axe non vérifié. Une comparaison chiffrée exige une méthode et un périmètre
comparables. Ne jamais inventer une mesure, un contrôle ou une capture.

## Composition du rapport

1. **Couverture et tableau de bord** : produit, auteur, date et fuseau, type
   de rapport, périmètre, commit/tag lu, fraîcheur, états servis observés ou
   inconnus ; appréciation des cinq axes et verdict global motivé.
2. **Synthèse décisionnelle** : risques dominants, points solides, limites
   majeures et décisions proposées. Distinguer ce qui bloque dans le périmètre
   d'un jugement sur tout le produit.
3. **Constats par axe** : fiches identifiées selon le contrat de preuve ci-dessus.
   Référencer les mêmes identifiants dans la synthèse et les tableaux.
4. **Plan proposé** : P0 à P3, identifiant, action, dépendances, effort estimé
   avec incertitude, critère de fermeture. Ne pas attribuer de date ou de
   responsable sans décision.
5. **Méthode, sources et limites** : surfaces lues et échantillons, commandes
   réellement exécutées, résultats et échecs, contrôles non réalisés et raison.
   Pour une gate, reprendre les preuves de `verification-et-terminaison`.

Pour une vérification après chantier, insérer après la synthèse la matrice
avant/après définie par `verification-apres-chantier` ; remplacer la feuille
de route initiale par les restes et nouveaux risques. Conserver les références
du rapport d'origine sans le réécrire.

## PDF

Reprendre les conventions visuelles des exemples fournis lorsqu'elles sont
utiles : couverture synthétique, sections hiérarchisées, tableaux lisibles,
couleurs cohérentes par gravité, pagination et annexes de preuves. Garder une
police lisible et des contrastes suffisants ; la couleur ne porte pas seule
le sens. Un tableau long répète ses en-têtes et ne coupe pas son contenu.

Utiliser les outils de production PDF disponibles ; aucune dépendance à un
service, une extension ou une police propriétaire. Rendre le PDF puis inspecter
les pages, notamment tableaux et fins de section ; corriger débordements,
chevauchements, glyphes manquants, pages vides et coupures gênantes. Vérifier
aussi l'extraction du texte, les identifiants et les références. Si le rendu
ne peut pas être inspecté, déclarer cette limite ; ne pas annoncer le contrôle
visuel réussi. Si la génération est indisponible, livrer une source exportable
hors projet et signaler explicitement que le PDF demandé reste à produire.

Le PDF final se suffit à lui-même : aucune preuve essentielle uniquement dans
le chat ou un fichier temporaire. Expurger secrets et données personnelles,
y compris des captures et métadonnées. Fournir un lien vers le livrable.
