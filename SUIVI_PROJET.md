# Exile Atlas 2 | Suivi de projet et transmission à Claude

**État du dossier : 30 décembre 2026**  
**Responsable du projet : Benoît Gouvart**  
**Site public :** https://gouvart1.github.io/exile-atlas-2/  
**Dépôt GitHub :** `gouvart1/exile-atlas-2`  
**But de ce fichier :** transmettre le contexte, les décisions, l'avancement, les tests et la prochaine action à un autre assistant (Claude, Copilot, etc.). Ce document décrit l'état connu de la conversation, pas un audit complet du dépôt actuel.

## 1. Objectif du projet
Créer une application **Exile Atlas 2** consacrée à Path of Exile 2 : choix des meilleurs builds par classe, guide de leveling étape par étape et par acte, gemmes actives et de soutien, équipements, arbre de talents et endgame. Première priorité : **Druide, Plant Oracle / Entangle Oracle** du niveau 1 à l'endgame.

**Règles de travail décidées par Benoît**
- Le guide doit s'afficher **entièrement dans l'application**. Les sites de référence sont des crédits en fin de guide, pas des redirections obligatoires.
- Interface et explications **en français** ; noms de talents français suivis du nom anglais entre parenthèses.
- Conserver les fonctionnalités validées, ne pas modifier au hasard ; travailler par petites étapes et tester avant la suite.
- PC et téléphone Android ; application installable avec sa propre fenêtre ; interface adaptée au tactile.
- Préserver les données et la progression utilisateur lors des mises à jour.
- Utiliser les données officielles de l'arbre et ses connexions ; ne pas présenter un chemin de passifs calculé comme le parcours vérifié du build.

## 2. Architecture actuelle
- Dépôt GitHub public, publication via **GitHub Pages**, branche `main`, dossier `/(root)` (configuration déclarée et vérifiée par l'utilisateur).
- Application initialement autonome dans `index.html` (environ 1,5 Mo dans la version transmise), avec catalogue de classes, guide Plant Oracle, arbre SVG interactif et icônes intégrées.
- PWA Android préparée avec cinq fichiers **à la racine** :
  1. `index.html` : interface, guide et arbre.
  2. `manifest.webmanifest` : nom Exile Atlas 2, `display: standalone`, démarrage `./`.
  3. `service-worker.js` : cache des ressources de base et navigation hors ligne.
  4. `icon-192.png`.
  5. `icon-512.png`.
- `README.md` est également présent dans le dépôt.
- L'archive PWA produite précédemment s'appelait `Exile_Atlas_2_PWA_GitHub.zip` ; **le dépôt GitHub en ligne est la source de vérité actuelle**, car l'utilisateur a publié les fichiers.
- Un ancien QR code pointe vers https://gouvart1.github.io/exile-atlas-2/ ; l'URL n'a pas changé.

## 3. Plan d'action et état des étapes

| Étape | État | Faits et limites |
|---|---|---|
| Définir le concept du site et le premier build | ✅ Décidé | Guide par classe/acte/niveau ; premier build Plant Oracle. |
| Afficher les informations dans la page, sources en crédits | ✅ Principe appliqué | Le contenu complet et la précision des guides restent à enrichir. |
| Traduire l'interface et les talents | 🟡 Partiel | Français majoritaire ; certains effets complexes peuvent rester imparfaits. |
| Intégrer l'arbre officiel et les connexions | ✅ Base validée par Benoît | Arbre interactif issu des données de Grinding Gear Games. |
| Intégrer les icônes officielles | ✅ Base visuelle validée | Certaines correspondances peuvent manquer ; ne pas refaire sans besoin. |
| Afficher les noms/effets au clic | ✅ Test utilisateur positif | Fenêtre de description sur l'arbre. |
| Plein écran, zoom et déplacement | ✅ Premier test positif | Contrôles PC et téléphone ; améliorations possibles ultérieurement. |
| Ne laisser que les numéros sur l'arbre | ✅ Modifié | Noms/effets dans la fenêtre au clic. |
| Finaliser le parcours exact des passifs de l'acte 1 | 🔴 À faire | Chemin actuel **provisoire/calculé**, pas validé contre le planificateur de Raxxanterax. |
| Adapter l'affichage au téléphone | ✅ Premier test validé | L'utilisateur indique que le fonctionnement semble correct, ajustements possibles plus tard. |
| Publier sur GitHub Pages | ✅ Confirmé | Déploiements GitHub Actions verts selon Benoît. |
| Installer la PWA sur Android | ✅ Confirmé | Après résolution d'un problème d'icône/cache, Benoît dit : « ok maintenant sa fonctionne ». |
| Vérifier la PWA hors ligne | 🟡 Non testé explicitement | Le service worker existe, mais aucun test de fermeture/réouverture sans réseau confirmé. |
| Fiabiliser les mises à jour | 🔴 **Prochaine priorité choisie** | Versioning du cache, détection d'une nouvelle version, bouton de mise à jour, préservation des données. |
| Étendre aux autres actes/builds et endgame | 🟡 En cours/à compléter | Ne pas confondre présence de sections et guide exhaustif validé. |

## 4. Historique des incidents importants
1. Dans certains aperçus sécurisés, `localStorage` déclenchait `SecurityError` : l'application doit rester utilisable même lorsque le stockage est indisponible.
2. Les premiers arbres étaient des bulles sans descriptions ; le clic et la fenêtre d'informations ont été corrigés par itérations.
3. L'utilisateur voulait une représentation proche de Mobalytics, avec vraies connexions, icônes, zoom et description au clic.
4. Sur Android, un simple raccourci ouvrait Chrome et l'installation échouait ; une PWA avec manifeste, icônes et service worker a été préparée.
5. `icon-192.png` renvoyait initialement 404 sur Android ; le fichier est ensuite devenu accessible sur PC, et l'utilisateur a confirmé que l'installation Android fonctionne.
6. **Important :** la publication GitHub Pages n'assure pas à elle seule que le service worker met immédiatement à jour les fichiers déjà mis en cache. Ne pas promettre une actualisation instantanée.

## 5. Prochaine intervention : fiabiliser les mises à jour
**Objectif :** après un commit sur GitHub, l'application installée sur Android doit pouvoir détecter la nouvelle version et la charger sans réinstallation ni perte de progression.

### Travail technique proposé (à réaliser, pas encore fait)
1. **Sauvegarder** le dépôt ou créer une branche de test avant modification.
2. Examiner les versions réellement publiées de `index.html`, `manifest.webmanifest` et `service-worker.js`.
3. Définir un **identifiant de version** unique, visible dans l'application (ex. `1.1.0`).
4. Faire évoluer le service worker : cache versionné, nettoyage des anciens caches, stratégie de navigation cohérente, éviter les mélanges de versions.
5. Ajouter une **détection de mise à jour** via `registration.update()` et les événements du service worker (`updatefound`, `waiting`, `controllerchange`).
6. Afficher une bannière **« Nouvelle version disponible »** avec bouton **« Mettre à jour »** ; n'actualiser qu'après action utilisateur pour éviter de couper une consultation.
7. Préserver les données utilisateur (ne jamais vider automatiquement `localStorage`/IndexedDB ; tester le comportement réel du suivi de progression).
8. Tester sur PC et Android : version A installée → publication version B → détection → clic Mettre à jour → nouvelle version visible, progression conservée.
9. Tester séparément le hors ligne : ouvrir une fois en ligne, couper Wi-Fi et données mobiles, fermer/réouvrir l'application, vérifier guide/arbre/icônes.
10. Faire valider le résultat par Benoît avant d'ajouter d'autres fonctions.

**Attention technique :** dans le service worker initial, la stratégie de navigation est de type réseau d'abord avec repli vers `index.html` en cache. Les mises à jour de l'interface peuvent donc ne pas être atomiques ; il faut examiner et améliorer cette logique plutôt que seulement changer le nom du cache.

## 6. Sources et crédits à conserver
- Guide Plant Oracle de Raxxanterax : https://mobalytics.gg/poe-2/builds/plant-oracle-druid-leveling-build-guide
- Guide 9SKY : https://ninthskygames.com/en/poe2/guides/plant-oracle-druid
- Données de l'arbre et icônes : dépôt public Grinding Gear Games `poe2-skilltree-export`.
- Les informations de builds dépendent des patchs : vérifier la version du jeu avant de figer les recommandations.
- Visuel de l'icône PWA généré avec Microsoft Copilot.

## 7. Consignes de transmission à Claude
> Je reprends le projet Exile Atlas 2 de Benoît Gouvart. Lis ce document, puis examine les fichiers actuels de mon dépôt `gouvart1/exile-atlas-2` (je peux te les fournir). **Priorité immédiate : fiabiliser les mises à jour de la PWA Android**, sans casser le guide Plant Oracle, l'arbre officiel, les icônes, le zoom, les descriptions au clic ni l'interface mobile. Procède par modification ciblée, fournis les fichiers exacts à remplacer sur GitHub et une procédure de test simple. N'affirme pas qu'un test Android a réussi tant que je ne l'ai pas confirmé. Mets à jour ce fichier de suivi à chaque étape, en distinguant « fait », « testé », « à faire » et « bloqué ».

## 8. Journal des prochaines modifications (à compléter à chaque session)
| Date | Modification | Fichiers modifiés | Test effectué | Résultat / prochaine action |
|---|---|---|---|---|
| 30/12/2026 | Création de ce document de transmission | Ce fichier `.md` | Relecture de l'historique de conversation | Prochaine tâche : mise à jour fiable de la PWA |

**Règle permanente :** à la fin de chaque session, actualiser les sections 3, 5 et 8, puis transmettre la nouvelle version de ce document avec les fichiers modifiés.

## 9. Protocole GitHub commun Copilot / Claude

**GitHub est la référence commune.** Les deux assistants doivent travailler à partir de la dernière version publiée, et non d'un ancien fichier conservé localement.

1. **Début de session :** lire ce `SUIVI_PROJET.md`, puis examiner les fichiers actuels du dépôt `gouvart1/exile-atlas-2`. Vérifier la version de `index.html` et de `service-worker.js` avant toute modification.
2. **Avant modification :** sauvegarder les fichiers concernés ou créer une branche de test. Décrire le changement ciblé et les fonctions qui doivent rester inchangées.
3. **Développement :** fournir les fichiers réellement modifiés, pas seulement une explication ou un lien vers un prototype.
4. **Validation :** distinguer les contrôles techniques (syntaxe, liens, manifest) des tests réels par Benoît (PC, Android, hors ligne). Ne pas marquer « validé » sans son retour.
5. **Publication :** déposer les fichiers modifiés dans GitHub, vérifier le déploiement GitHub Pages, puis tester l'application installée.
6. **Clôture :** mettre à jour ce fichier dans le même commit, en notant la date, les fichiers, la correction, les résultats, les risques et la prochaine action.
7. **Changement d'assistant :** transmettre l'URL du dépôt et demander explicitement de commencer par ce document. Éviter que Claude et Copilot publient simultanément deux modifications divergentes.

### Statuts à utiliser systématiquement
- **À faire** : pas encore développé.
- **En cours** : modification commencée mais non livrée.
- **À tester** : fichiers publiés, retour utilisateur attendu.
- **Validé** : test utilisateur réussi et version publiée.
- **Bloqué** : obstacle documenté et action nécessaire indiquée.

### Format obligatoire des prochaines entrées de journal
`Date | Objectif | Fichiers modifiés | Version/commit GitHub | Contrôle technique | Test PC | Test Android | Statut | Prochaine action`

**État actuel de ce document :** rédigé et prêt à être ajouté à la racine du dépôt sous le nom exact `SUIVI_PROJET.md`. Son ajout à GitHub n'est pas encore confirmé.

## 10. Livraison de test : mises à jour PWA v1.1.0 (30/12/2026)
- **Statut historique au moment de la préparation : À tester. État actualisé : publié et testé sur Android, voir sections 11 et 12.**
- **Fichiers modifiés :** `index.html` (bannière de mise à jour), `service-worker.js` (cache `exile-atlas-2-v1.1.0`, activation sur demande). `SUIVI_PROJET.md` actualisé.
- **Fichiers conservés :** manifeste, icônes, contenu du guide et arbre. Aucune suppression volontaire des données de progression.
- **Principe :** vérification au démarrage, au retour au premier plan et toutes les heures ; si un nouveau worker est installé, bouton « Mettre à jour » ou « Plus tard ».
- **Test requis :** publier ces trois fichiers ; ouvrir l'application connectée ; contrôler guide/arbre ; lors d'une version suivante, vérifier que la bannière apparaît et que le bouton charge la nouvelle version sans perdre les cases cochées. Tester hors ligne séparément.
- **Limite :** la première transition depuis l'ancien worker qui activait immédiatement les versions peut nécessiter une réouverture de l'application ; la bannière est surtout vérifiable lors de la mise à jour suivante.

## 11. Retour de test Android après publication de la v1.1.0

**Retour de Benoît :** la notification « mise à jour prête » est apparue, le bouton de mise à jour a été utilisé et « tout fonctionne », **sauf le zoom à deux doigts sur téléphone**, qui ne fonctionnait déjà pas avant la v1.1.0.

- **Mise à jour PWA v1.1.0 : VALIDÉE par l'utilisateur** pour la détection et le rechargement, ainsi que le fonctionnement général de l'application.
- **Conservation de la progression :** pas de confirmation spécifique d'un test avec cases cochées ; à vérifier si nécessaire.
- **Nouveau défaut consigné (préexistant) : À CORRIGER.** Le pincement à deux doigts (*pinch-to-zoom*) ne fonctionne pas sur l'arbre de talents Android. Les contrôles de zoom par boutons/molette sont distincts et ne prouvent pas le fonctionnement du geste tactile.
- **Prochaine priorité :** correction ciblée du geste à deux doigts sur le SVG de l'arbre en plein écran et dans la page, sans modifier les données, icônes, connexions, sélection des talents ou mécanisme de mise à jour.
- **Test d'acceptation :** deux doigts écartés = agrandir ; rapprochés = réduire ; déplacement à un doigt = panoramique ; toucher bref sur une icône = description ; aucun défilement parasite pendant le geste ; quitter le plein écran reste possible.
- **Publication GitHub :** cette mise à jour du suivi reste à déposer sur `main` ; aucun correctif du zoom n'est encore publié.

## 12. État consolidé et procédure de sauvegarde (30 décembre 2026)

### Réalisé et confirmé par Benoît
- Dépôt GitHub : `gouvart1/exile-atlas-2`, publication GitHub Pages depuis `main` ; derniers déploiements signalés verts.
- Application Android installée et opérationnelle.
- Mise à jour **v1.1.0** : notification détectée, bouton « Mettre à jour » utilisé, application rechargée et fonctionnelle.
- Fichier `SUIVI_PROJET.md` présent dans GitHub ; doublon de suivi supprimé selon Benoît.
- Branche **`sauvegarde-v1-0`** créée depuis `main` avant la mise à jour 1.1.0, puis retour sur `main`.
- **Release/tag `v1.1.0`** créée et visible dans GitHub, confirmée par Benoît. Elle sert de point de retour stable.

### État des sauvegardes
| Élément | Usage | Décision |
|---|---|---|
| `main` | Version officielle publiée et utilisée par Android | Conserver |
| `sauvegarde-v1-0` | Ancienne branche de sauvegarde, avant v1.1.0 | **Conserver pour le moment**, même si redondante ; suppression éventuelle plus tard seulement |
| Tag/release `v1.1.0` | Photo immuable de la version Android validée | **Conserver impérativement** |
| Futures branches `test-*` | Préparer les modifications sans toucher à `main` | À utiliser pour les changements importants |
| Futures releases `v1.2.0`, etc. | Sauvegarder chaque version validée | À créer **après validation**, pas avant |

### Procédure obligatoire pour Copilot et Claude
1. **Avant de coder :** lire `SUIVI_PROJET.md`, récupérer les fichiers les plus récents du dépôt GitHub et vérifier la dernière release stable. Ne jamais partir d'une ancienne archive sans comparer.
2. **Avant modification :** vérifier qu'un tag de la dernière version validée existe ; créer une branche `test-<fonction>` depuis `main` pour les modifications importantes.
3. **Développer et tester :** changer uniquement les fichiers nécessaires ; conserver les fonctionnalités existantes et la progression utilisateur.
4. **Après test validé par Benoît :** intégrer les fichiers sur `main`, vérifier GitHub Pages et l'application Android ; créer la release/tag de la nouvelle version stable.
5. **À chaque session :** actualiser ce suivi avec la date, la version, les fichiers modifiés, les tests, le statut et la prochaine étape. Publier le suivi sur GitHub **avec les noms de fichiers inchangés**.
6. **Si le test échoue :** ne pas créer de release stable ; corriger sur la branche de test ou revenir au tag validé.

### Prochaine étape technique (non commencée)
**Version envisagée : v1.2.0, correction du zoom tactile à deux doigts sur Android.**
- Reproduire le défaut dans l'arbre SVG, normal et plein écran.
- Gérer deux points de contact tactiles et la variation de distance entre eux ; conserver le centre du pincement.
- Éviter que le geste déclenche un clic involontaire sur un talent ou le défilement de la page.
- Ne pas toucher aux données officielles, aux icônes, au parcours de talents ni au système de mise à jour v1.1.0.
- Tester : pincement pour zoomer/dézoomer, glissement à un doigt, clic sur talent, fermeture du plein écran, fonctionnement PC.
- **Ne marquer v1.2.0 validée et ne créer sa release qu'après retour positif de Benoît.**

### Autres travaux encore ouverts
- Test réel hors ligne sur Android.
- Test explicite de conservation des cases de progression après mise à jour.
- Parcours exact de l'arbre Plant Oracle acte 1, non encore validé contre le planificateur de Raxxanterax.
- Compléter les guides niveau par niveau, autres actes et endgame ; vérifier les données selon le patch.
- Continuer à améliorer les traductions françaises et l'ergonomie si de nouveaux défauts sont signalés.

**Statut de cette édition :** document actualisé localement ; **à remplacer sur GitHub dans `main`**. Aucun fichier applicatif n'a été modifié dans cette étape.

## 13. Correctif préparé : zoom tactile (v1.2.0-test1)
- **Statut : À tester, non validé et non publié sur `main`.**
- **Modification ciblée :** `index.html` remplace la gestion d'un seul pointeur par une gestion de plusieurs pointeurs (pincement, déplacement, sélection). `service-worker.js` reçoit le cache de test `exile-atlas-2-v1.2.0-test1`.
- **Préservé :** arbre, icônes, guide, panneau de description, système de mise à jour v1.1.0 et données de progression.
- **Contrôle réalisé :** syntaxe JavaScript valide ; aucun test tactile Android réel encore effectué.
- **Étape suivante :** déposer les fichiers sur une branche `test-zoom-tactile`, vérifier les différences, puis organiser un test Android sans remplacer la version stable avant validation. GitHub Pages configuré sur `main` ne publie pas automatiquement une branche de test.
- **Critères :** pincement fluide, déplacement à un doigt, clic sur talent, plein écran, aucun clic accidentel après pincement.


## 14. Préparation des guides PDF v5 (1 janvier 2027)
- **À tester / non publié :** ajout d'un module de démarrage Druide Oracle et Sorcière Infernaliste à `index.html` depuis les deux PDF v5 de Benoît.
- Barre par phase, règles de montée des gemmes, tous les groupes de soutiens, priorités de passifs/ascendance, équipement par tranche, quêtes d'Esprit et points permanents.
- Navigation par personnage, niveau et rubrique ; checklist locale des quêtes.
- Fichiers à remplacer sur `main` après contrôle : `index.html`, `service-worker.js`, `SUIVI_PROJET.md`.
- Le zoom tactile Android reste **non validé**. Cette livraison ne prétend pas le corriger.
- Après publication, vérifier : apparition du module, changement de build, progression par niveau, quêtes cochées après réouverture, arbre existant, mise à jour PWA et affichage mobile.
- Les deux guides sont des documents utilisateur v5 PoE2 1.0 ; leurs informations ne constituent pas une vérification indépendante des changements de patch.

### Correction de navigation : arbre officiel préservé (01/01/2027)
- Les deux guides v5 apparaissent dans la fiche de leur build ; la sélection du personnage dans l'accueil reste la porte d'entrée.
- **L'arbre officiel du Druide est conservé tel quel, visible dans le guide existant**, avec icônes, connexions, plein écran, zoom et descriptions ; aucun déplacement dans un panneau caché.
- Bouton « Aller à l'arbre officiel du Druide » ajouté au guide v5.
- Barre adaptée au niveau avec accès aux autres phases.
- Statut : préparé, contrôle de syntaxe seulement ; test PC et Android encore requis. Le pincement tactile demeure non validé.

## 15. Navigation unifiée des guides (01/01/2027)
- **Préparé, non validé sur Android.** La classe/le build sont choisis une seule fois dans le catalogue ; le guide ne propose plus un second sélecteur de personnage.
- Le guide v5 s'ouvre dans la fiche sélectionnée, avec barre adaptée au niveau, gemmes, talents, équipement et quêtes.
- Arbre Druide existant conservé sans remplacement.
- Un arbre officiel général est ajouté à la Sorcière : connexions et positions officielles, clic pour informations, zoom et plein écran. **Le chemin d'attribution propre à l'Infernaliste n'est pas encore vérifié** ; aucun nœud n'est présenté comme attribué.
- Test requis sur PC/Android : navigation depuis le catalogue, absence de mélange entre builds, arbre de chaque classe, retour, sauvegarde des quêtes.

### Parcours de talents Sorcière (v5)
- 9 talents majeurs repérés par leurs identifiants officiels dans `data.json` et affichés sur l'arbre avec mise en évidence selon le niveau.
- Ordre issu du PDF de Benoît, recoupé avec les noms présents dans les données officielles ; paliers d'affichage indicatifs, **pas** un chemin exact point par point.
- Références complémentaires : Maxroll Minion Army Infernalist 1.0 (Helm Breaker, 31/12/2026), ARPGDB 1.0, 9SKY. Ces variantes ne sont pas nécessairement identiques au PDF ; ne pas fusionner silencieusement leurs arbres.
- Test Android et validation utilisateur encore nécessaires.

## 16. Audit croisé des guides v5 (01/01/2027)
- Vérification statique : présence des deux fiches, sélecteur de build unique depuis l'accueil, données de gemmes/équipement/talents/quêtes des PDF, et arbres SVG distincts.
- Sources consultées : Maxroll Minion Army Infernalist 1.0 (Helm Breaker, 31/12/2026), 9SKY Infernalist 1.0, ARPGDB Infernalist 1.0 ; pour le Druide, Mobalytics Raxxanterax Plant Oracle 1.0 et 9SKY.
- **Divergence importante :** le PDF Sorcière v5 choisit Molosse infernal loyal comme première ascendance, tandis que Maxroll 1.0 privilégie une variante Mage démoniaque. Le guide de l'application conserve explicitement le parcours du PDF et avertit de ne pas mélanger les variantes.
- Les paliers de niveaux des PDF ne constituent pas un ordre exact nœud par nœud. Les talents Sorcière identifiés ont des IDs officiels, mais leurs chemins intermédiaires restent non validés.
- Amélioration UX : niveau unique dans la fiche, équipement et passifs filtrés sur la tranche du personnage ; informations des autres étapes conservées dans les données.
- **À tester sur appareil :** rendu et clic des deux arbres, navigation entre builds, sauvegarde des cases, mise à jour PWA, zoom tactile. Aucun test Android réel n'a été effectué ici.

## 17. Correctif gestes tactiles et plein écran (01/01/2027)
- **À tester sur Android, non validé.** Remplacement des anciens écouteurs mono-pointeur par un gestionnaire commun pour les arbres Druide et Sorcière.
- Gestes prévus : pincement à deux doigts, panoramique à un doigt, appui bref sur un talent, molette sur PC.
- Recalcul du `viewBox` au passage plein écran pour conserver les proportions et éviter le zoom déformé.
- Le contenu des deux guides et les nœuds officiels ne sont pas modifiés.
- Contrôle effectué : syntaxe JS. Test tactile réel sur Android et régression du clic encore nécessaires.

## 18. Audit navigation et sources (01/01/2027)
- Un même gestionnaire de gestes `bindTreeGestures` est utilisé sur les deux SVG; les fonctions de rendu et de centrage sont encore distinctes : refonte en moteur unique non terminée.
- Correctif ergonomique ajouté : cibles tactiles >=44 px pour commandes des arbres, blocage du défilement tactile dans les SVG et confinement du défilement.
- Références actuelles : Raxxanterax, Plant Oracle Druid Leveling, Mobalytics, mise à jour 24/12/2026, https://mobalytics.gg/poe-2/builds/plant-oracle-druid-leveling-build-guide ; Helm Breaker, Minion Army Infernalist, Maxroll, mise à jour 31/12/2026, https://maxroll.gg/poe2/build-guides/minion-army-infernalist-build-guide .
- ATTENTION : le guide Infernalist est pour Witch (classe Sorcière dans notre interface), pas la classe Sorceress de PoE2.
- Les deux PDF v5 indiquent des jalons de passifs mais pas tous les IDs de petits noeuds par niveau. Aucun parcours point par point ne peut être certifié à partir de ces seules informations. Ne pas annoncer un chemin calculé comme itinéraire officiel.
- Tests automatisés disponibles : intégrité ZIP et syntaxe JavaScript. Simulation complète des clics et gestes Android NON réalisée; statut À TESTER.
- À faire : obtenir les exports d'allocations de chaque variante, vérifier les identifiants et l'ordre des points intermédiaires; tester physiquement pinch et plein écran.
