# Lynket — consignes pour Codex

Ces règles couvrent tout le dépôt `Jack80AppTest/lynket-browser2027`. Répondre en français.
Les faire évoluer sur décision explicite du propriétaire, dans une modification révisable.
Ne pas déduire une nouvelle règle permanente d’un essai ponctuel.

## Reprendre une tâche

1. Vérifier le dépôt, la branche, le SHA, les modifications locales et les références distantes. Préserver le travail existant. Comparer la base locale à la branche demandée avant de travailler.
2. Lire les fichiers concernés et les décisions récentes. Pour le rapport de transfert 3.2 du 15 novembre 2026, lire la section 0 puis les sections 1 à 16. Les annexes documentent l’historique. Confronter les informations datées au dépôt et aux décisions ultérieures. Ne pas redemander ce qui est déjà documenté.
3. Avant toute modification, reformuler le besoin, préciser les fichiers ou écrans touchés, les comportements préservés et les tests prévus. Pour l’interface, attendre les captures annoncées et valider les libellés et l’emplacement des commandes. Intégrer les corrections au plan.
4. Attendre un GO explicite couvrant le travail avant de modifier un fichier ou une branche, compiler ou créer un commit. Une question, une idée future, une capture ou un rapport ne vaut pas GO. Respecter le périmètre déjà autorisé. Si celui-ci change, faire valider l’extension.
5. Le rapport est une référence documentaire passive. Ne jamais le faire exécuter par la compilation ou la publication. Ne pas raccourcir la procédure de livraison sans accord.

## Branches et autorisations

- Après accord, partir de la dernière base pertinente vérifiée, normalement `main`, sur une branche isolée `dev/<sujet>`. Pour reproduire une ancienne version, identifier son SHA exact. Éviter les refontes et mises à niveau sans rapport avec la demande.
- Avant un envoi autorisé, relire le diff, vérifier les fichiers indexés, la destination et les déclencheurs Actions. Ne jamais pousser directement dans `main`, contourner une protection ou activer la fusion automatique.
- Obtenir une autorisation spécifique pour ouvrir une pull request et un GO distinct pour fusionner dans `main`. Vérifier la cible, le SHA approuvé et les contrôles GitHub avant fusion. Une validation sur appareil ou la création d’une stable ne vaut pas accord de fusion.
- Préserver les branches historiques, dont `stable/v3.0.1` et `stable/v3.2`, et le tag `3.2`. Ne supprimer, écraser ou forcer aucune branche, ni créer ou déplacer un tag sans accord spécifique.
- Toute publication ou modification de GitHub Release, publication Google Play ou contribution au projet amont `arunkumar9t2/lynket-browser` requiert son propre GO.

## Identité et signature

Repères vérifiés sur `main` au commit `4b9fc3ad`. Relire `android-app/app/build.gradle` et les workflows avant chaque livraison.

- Lynket 3.2, code 65. Namespace historique `arun.com.chromer`, applicationId Release `com.jk8026.lynket2027`, suffixe Debug `.debug`. Préserver la GPL, le README historique, les crédits d’Arunkumar et la mention du travail de modernisation de John Krauza.
- Le nom futur, un éventuel qualificatif, l’icône et la refonte de l’interface restent ouverts. Pendant les essais, limiter les changements aux améliorations approuvées. Un changement graphique ou de nom ne commande aucun changement d’applicationId, de namespace ou de clé.
- Avant tout changement d’identité Android ou de signature, expliquer les effets sur les mises à jour, la coexistence des installations et les données. Prévoir la migration et obtenir un accord spécifique. Avant désinstallation, faire exporter les liens hors du stockage privé et confirmer l’accès à la copie.
- La Release GitHub historique du tag `3.2` contient un APK Debug. Le workflow de signature Release permanente a été intégré ensuite dans `main`. Contrôler chaque binaire indépendamment. Ne pas déduire sa signature du nom, de la branche ou du numéro de version.
- Utiliser le mécanisme de signature approuvé sur du code de confiance. Ne jamais publier, journaliser, joindre ou versionner le keystore, les mots de passe ou les valeurs des secrets. Ne pas modifier les secrets ou la procédure de signature sans mandat explicite.

## Comportements à préserver et à tester

Ces critères décrivent la référence actuelle. Lorsqu’une évolution est approuvée, mettre à jour les critères concernés et leurs tests. Conserver les autres comportements.

### WebHeads et persistance

- SQLite fait foi pour le compteur et l’ordre d’insertion. Enregistrer avant affichage. Exclure les liens privés de la persistance et des sauvegardes.
- Masquer retire la superposition et conserve les liens. Fermer une bulle retire uniquement son URL. Réserver la suppression de toute la session à une action explicite.
- Restaurer manuellement et automatiquement au lancement ou au nouveau partage, sans doublon après relances successives. Préserver les données après arrêt du processus ou redémarrage. Respecter les autorisations de superposition et les restrictions des services au premier plan.
- Appui court pour le site actif, appui long pour WEBSITES. Dans `HomeFeedController.kt`, garder la carte Bulles sauvegardées sous les éléments récents avec le compteur et seulement Masquer et Restaurer.
- Dans WEBSITES, faire défiler la liste seule. Garder accessibles COPY ALL, SHARE ALL et MASQUER LA SUPERPOSITION. Préserver le calcul de hauteur de `CappedWebsitesRecyclerView` et le plafond d’environ sept lignes. Une troisième ligne partielle en paysage 720p est acceptée.
- Conserver le partage par virgules, par lignes et par liste d’URI via `ACTION_SEND_MULTIPLE`. Vérifier séparément le comportement de l’application destinataire.

### Sauvegarde et importation

- Dans Settings, garder Browsing mode, Look & feel, Browsing options puis WebHeads. Placer Exporter et Importer dans `WebHeadsBackupSettingsActivity`, hors de la carte d’accueil.
- Exporter `lynket-webheads-backup.json` au format `lynket-webheads` version 1. Inclure uniquement les URL persistantes et indicateurs AMP. Exclure cookies, identifiants, mots de passe, historique, préférences et navigation privée.
- Accepter le JSON reconnu ou du texte séparé par lignes ou virgules. Rejeter les formats JSON inconnus. Respecter les limites du codec de 1 048 576 caractères, 500 URL et 8 192 caractères par URL. Accepter HTTP(S) avec hôte non vide.
- Ajouter dans l’ordre, ignorer les doublons internes et les liens déjà présents, sans remplacer ni supprimer les anciennes entrées. Réconcilier les bulles si permis. Vérifier séparément l’écriture en base et l’affichage.
- API 19 et plus, utiliser `ACTION_CREATE_DOCUMENT`, `ACTION_OPEN_DOCUMENT` et `ContentResolver` sans autorisation générale de stockage. API 16 à 18, conserver le partage JSON et `ACTION_GET_CONTENT`.

### Navigation, thèmes et compatibilité

- Préserver les fournisseurs Chrome Custom Tabs et le retour à l’URL originale si Minimize ne renvoie aucune URL. En Slide Over, préparer puis lancer l’URL avant de fermer l’activité de partage.
- Garder le thème clair et l’AMOLED facultatif dans Look & feel > Personalization avec application ou annulation. Vérifier rafraîchissement et contraste sur l’accueil, Settings et Lynket Options.
- Garder le changelog lisible dans À propos avec la version courante en tête et l’historique intact. Vérifier les traductions des libellés modifiés.
- Référence Android 3.2, minSdk 16, compileSdk et targetSdk 36. Conserver les gardes par API. Vérifier la visibilité des paquets sous Android 11, les PendingIntent et composants exportés sous 12, les notifications sous 13, les services specialUse sous 14 et les marges système et la navigation bord à bord sous 15 et 16.

## Compilation et validation

- Utiliser le wrapper dans `android-app/`. Référence CI 3.2, Java 17 pour Gradle/AGP et Java 11 pour les anciens tests Robolectric. Vérifier les versions dans le workflow sélectionné.
- Pour une livraison Android, utiliser GitHub Actions. Dans `.github/workflows/`, distinguer `lynket-v3-3.2.yml` pour Debug et `lynket-v3-3.2-release-signing.yml` pour Release. Leurs déclencheurs push ciblent des branches précises. Vérifier la référence de tout lancement manuel. Pour une modification documentaire seule, contrôler le diff sans lancer de build Android inutile.
- Vérifier les tests concernés, notamment BubbleSessionStoreTest, SavedBubblesCardModelTest, SettingsGroupAdapterTest, CappedWebsitesRecyclerViewTest, BubbleBackupCodecTest et WebHeadsBackupSettingsEntryTest. Signaler tout contrôle ignoré, échoué ou indisponible.
- Proposer au propriétaire les essais physiques pertinents. Couvrir 3, 8 et environ 12 bulles, portrait et paysage, téléphone 720p et tablette, clair et AMOLED. Tester masquage, restauration, fermeture individuelle, relance, redémarrage, notification, partage, Minimize et Slide Over.
- Pour une migration, vérifier ordre, réimport sans doublons, texte et JSON, refus des permissions, confidentialité et transfert entre appareils. Le transfert historique de neuf liens a réussi. Ne pas l’attribuer à une nouvelle compilation. Seul le retour utilisateur confirme les essais physiques.

## Livraison d’un APK et rapport

Suivre `APK_DELIVERY_WORKFLOW.md` v1.1 reproduit dans le rapport de transfert.

1. Attendre le run du SHA exact, état `completed` et conclusion `success`. Examiner les étapes. Relever branche, commit, lien du run, ID, nom, taille et empreinte de l’artefact. Ne jamais substituer un ancien build.
2. Télécharger via le connecteur GitHub. Distinguer APK brut et ZIP englobant, même si l’extension est trompeuse. Vérifier AndroidManifest.xml et classes*.dex à la racine de l’APK, puis `zipfile.ZipFile.testzip()`.
3. Vérifier avec les résultats de la CI ou les outils Android le package, la variante, la version, le code, les SDK et la signature via `apksigner verify --verbose --print-certs`. Pour Release, comparer le certificat à l’empreinte permanente attendue. Comparer les SHA-256 à données identiques, archive et APK séparément.
4. Avec `python_user_visible.exec`, créer une copie neuve sous un nom unique dans `/mnt/data`. Contrôler existence, taille et SHA-256 de la copie. Joindre le rapport Markdown, le lien du run et uniquement le lien `sandbox:/mnt/data/<nom-exact>.apk` correspondant au fichier créé. Si l’outil manque, signaler le blocage sans inventer de lien.
5. Attendre la confirmation du téléchargement avant de déclarer le lien fonctionnel. En cas de « Library file not found », refaire la copie visible avec un nouveau nom et revérifier ses octets.
6. Après validation, actualiser les sections courantes du rapport de transfert. Consigner décisions, références Git, versions, preuves de compilation, essais confirmés et points ouverts. Conserver les annexes historiques intactes et distinguer les pistes futures des travaux autorisés.
