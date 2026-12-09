# Guide de contribution

Merci de l'intérêt porté à ce simulateur. Les contributions sont les bienvenues, dans le respect du cadre décrit ci-dessous.

---

## Signaler une erreur de calcul (Issue)

Si un résultat vous semble erroné par rapport à ensap.gouv.fr, info-retraite.fr ou aux textes applicables à la Fonction publique d'État, ouvrez une **Issue** en précisant :

1. **Le fichier concerné** : `simulateur_fonctionnaire_capitalisation_guide.html` ou `simulateur_fonctionnaire_capitalisation_expert.html`
2. **Les paramètres saisis** : date de naissance (valeur d'exemple), date du relevé, trimestres d'assurance et liquidables avec leurs jours résiduels, indice, quotité, date de départ
3. **Le résultat obtenu** par le simulateur
4. **Le résultat attendu** issu de ensap.gouv.fr, info-retraite.fr ou du texte réglementaire cité (avec capture d'écran si possible)

> ⚠️ Ne partagez jamais votre numéro de sécurité sociale, vos identifiants ou toute donnée d'identification personnelle (relevé de carrière complet, avis d'imposition, etc.) dans une Issue publique. Utilisez des valeurs d'exemple.

---

## Proposer une correction (Pull Request)

1. Forkez le dépôt
2. Créez une branche nommée explicitement : `fix/...` ou `feature/...`
3. Effectuez la modification dans le fichier HTML concerné (les modes guidé et expert doivent rester cohérents)
4. Documentez la modification dans votre PR :
   - Quelle règle est corrigée ou appliquée, et avec quelle source (texte officiel, circulaire SRE, résultat ENSAP ou info-retraite.fr)
   - Quels cas de test permettent de valider
5. Soumettez la Pull Request

Les modifications sont examinées par l'auteur, qui reste seul décisionnaire de leur intégration.

---

## Ce qui est hors périmètre

Ce simulateur est dédié aux **fonctionnaires d'État, catégorie sédentaire**. Les contributions concernant le régime général (Cnav), la CNRACL (territoriaux et hospitaliers), les catégories actives ou insalubres, ou la RAFP (non modélisée) ne sont pas dans le périmètre de ce projet.

---

## Licence

Ce projet est distribué sous licence **CC BY-NC-SA 4.0** (voir [LICENSE.md](LICENSE.md)). En proposant une contribution, vous acceptez qu'elle soit publiée sous la même licence.

---

## Code de conduite

Les échanges doivent rester courtois, factuels et centrés sur les aspects techniques et réglementaires. Ce projet traite de sujets qui peuvent avoir des implications financières importantes pour des personnes réelles — la rigueur et la prudence sont de mise.
