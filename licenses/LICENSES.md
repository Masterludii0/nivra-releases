# Licences et obligations de redistribution

> Ce document est une analyse technique, **pas un avis juridique**. Avant toute distribution
> publique, une revue par un juriste spécialisé en logiciel libre est requise.

## 1. Résumé : le GPL n'est pas « incompatible avec l'open source »

Un composant GPL-3.0 peut parfaitement être intégré à un projet open source. La vraie question est
la **licence du travail combiné distribué** :

- si le projet reste sous MPL-2.0/BSD-3 et distribue un binaire contenant du code GPL-3.0, le
  travail combiné doit être distribué sous GPL-3.0 (ou une licence compatible), avec toutes les
  obligations du GPL ;
- si le projet est relicencié GPL-3.0, l'intégration est possible, mais les obligations GPL
  s'appliquent à l'ensemble : source complète, notices, installation information, etc. ;
- si le code GPL reste séparé (processus distinct, outil externe, données non liées), il peut ne
  pas contaminer le binaire. Cette séparation doit être réelle et documentée.

Le choix actuel de Nivra est **MPL-2.0 pour le code original, BSD-3 pour les patches Chromium, et
pas de code GPL dans le binaire**. C'est une décision de produit et de gouvernance, pas une
affirmation que le GPL serait « interdit ».

## 2. Matrice de compatibilité

| Composant entrant | Licence du projet | Compatible ? | Condition |
|---|---|---|---|
| Chromium (BSD-3) | MPL-2.0 | oui | conserver la notice BSD |
| Brave adblock (MPL-2.0) | MPL-2.0 | oui | fichiers modifiés sous MPL |
| Chromium (BSD-3) | GPL-3.0 | oui | BSD-3 est compatible GPL |
| Brave adblock (MPL-2.0) | GPL-3.0 | oui | MPL-2.0 §3.3 permet la licence secondaire GPL-3.0 |
| uBlock Origin (GPL-3.0) | MPL-2.0 | **non pour un binaire combiné** | il faudrait passer le combiné sous GPL-3.0 |
| uBlock Origin (GPL-3.0) | GPL-3.0 | oui | obligations GPL complètes |
| Helium (GPL-3.0) | GPL-3.0 | oui | obligations GPL complètes |
| EasyList (GPL-3.0+ / CC BY-SA 3.0+) | MPL-2.0 (binaire) | oui si téléchargée à l'exécution | pas de redistribution de la liste |
| EasyList modifiée et redistribuée | MPL-2.0 | à éviter | partage à l'identique de la liste requis |
| Widevine (propriétaire) | GPL-3.0 | problématique | composant propriétaire dans un combiné GPL ; décision séparée |

## 3. BSD-3-Clause (Chromium, patches Nivra)

Obligations lors d'une redistribution source ou binaire :

1. conserver l'avis de copyright, la liste des conditions et la clause de non-responsabilité ;
2. ne pas utiliser le nom des titulaires ni celui des contributeurs pour promouvoir le produit
   sans autorisation écrite ;
3. fournir la licence avec le binaire (fichier `LICENSES/` ou écran « À propos »).

Aucune obligation de publier les modifications. Les patches Nivra appliqués à Chromium restent
sous BSD-3-Clause, comme Chromium.

## 4. MPL-2.0 (composants Brave, code Nivra)

La MPL est un copyleft **au niveau du fichier**, pas du travail complet.

Obligations :

1. les fichiers MPL sources et **toutes leurs modifications** doivent être disponibles sous
   MPL-2.0 lorsque le binaire est distribué ;
2. conserver les avis de copyright et de licence ;
3. ne pas imposer de restriction supplémentaire sur les fichiers MPL (pas de clause
   anti-modification, pas de limitation à l'usage interne) ;
4. accorder la licence de brevet implicite prévue par la MPL ;
5. indiquer où récupérer le code source des fichiers MPL (dépôt public, archive, ou offre écrite) ;
6. le travail plus large (UI, intégration) peut rester sous une autre licence, y compris
   propriétaire, tant que les fichiers MPL restent MPL.

Conséquence pratique : si Nivra modifie `ad_block_engine.cc`, ce fichier modifié doit être publié
sous MPL-2.0. Le reste du navigateur peut rester MPL-2.0 ou une autre licence compatible.

## 5. GPL-3.0 (uBlock Origin, Helium, certaines listes)

Si du code GPL-3.0 est intégré au binaire Nivra, le travail combiné distribué doit être sous
GPL-3.0. Obligations principales :

1. **Source correspondante** : fournir le code source complet du travail couvert, y compris les
   scripts de build et les bibliothèques nécessaires, ou une offre écrite valable ;
2. **Licence et notices** : inclure le texte GPL-3.0, les avis de copyright et les modifications ;
3. **Copyleft** : les œuvres dérivées distribuées restent GPL-3.0 ; les droits du destinataire ne
   peuvent pas être restreints ;
4. **Installation information** (GPL-3.0 §6) pour les « User Products » : permettre à
   l'utilisateur d'installer une version modifiée signée par lui, sans verrouillage matériel ;
   ce point est important pour un navigateur distribué avec un updater signé ;
5. **Anti-contournement** : ne pas imposer de mesure technique empêchant l'exercice des droits ;
6. **Brevets** : concession de brevet et interdiction de poursuites contre les utilisateurs pour
   l'utilisation du logiciel ;
7. **Pas de restrictions supplémentaires** : une EULA ne peut pas interdire la modification ou la
   redistribution ;
8. **Marques** : la GPL ne concède pas les marques ; le nom/logo Nivra doit rester protégé
   séparément, sans empêcher la redistribution du code.

Si Nivra veut réutiliser les scriptlets uBO ou du code Helium, il faut donc :

- relicencier l'ensemble du code Nivra en GPL-3.0 ;
- vérifier la compatibilité de chaque dépendance (MPL et BSD sont compatibles) ;
- fournir l'archive source complète et les scripts de build ;
- revoir la distribution des composants propriétaires (Widevine, codecs) ;
- accepter que des tiers puissent redistribuer une version modifiée sous GPL ;
- mettre à jour les en-têtes, le README, l'écran « À propos » et la politique de contribution.

Ce n'est pas fait à ce stade. C'est une option documentée, pas une impossibilité.

## 6. Listes de filtres (données)

Les listes sont des **données**, mais leur licence s'applique à leur redistribution :

| Liste | Licence | Redistribution dans le binaire | Notre choix |
|---|---|---|---|
| EasyList / EasyPrivacy / Liste FR | GPL-3.0+ **ou** CC BY-SA 3.0+ (au choix) | possible avec attribution et partage à l'identique des listes modifiées | téléchargement à l'exécution, pas d'embarquement |
| AdGuard Tracking / French / Annoyances | GPL-3.0 | possible sous GPL-3.0, avec source de la liste | téléchargement à l'exécution |
| uBlock filters / uAssets | GPL-3.0 | possible sous GPL-3.0 | téléchargement à l'exécution, optionnel |
| Peter Lowe's List | non explicite | risque juridique | désactivée par défaut |

Même en téléchargement à l'exécution, l'interface doit afficher :

- le nom de la liste ;
- l'auteur/éditeur ;
- la licence et un lien vers le texte ;
- la date de dernière mise à jour ;
- un moyen de la désactiver.

Une liste modifiée localement (ajout de règles) peut être considérée comme une œuvre dérivée :
ne pas la redistribuer sans respecter la licence.

## 7. Codecs et DRM

- Le build par défaut n'inclut ni H.264/AAC (`proprietary_codecs=false`,
  `ffmpeg_branding="Chromium"`) ni Widevine (`enable_widevine=false`).
- Activer ces composants nécessite des licences séparées (MPEG LA / Via LA, Google Widevine).
- Widevine est propriétaire : son inclusion dans un combiné GPL-3.0 est juridiquement délicate.
  C'est une raison supplémentaire de garder la séparation et de ne pas activer le DRM par défaut.

## 8. Notre politique actuelle

1. Code original Nivra : **MPL-2.0**.
2. Patches Chromium : **BSD-3-Clause**.
3. Composants Brave : **MPL-2.0**, notices conservées.
4. Aucun code GPL dans le binaire à ce stade.
5. Listes : téléchargement à l'exécution, attribution dans l'UI, pas d'embarquement.
6. SBOM et inventaire des licences à chaque release.
7. Toute introduction de code GPL déclenche une revue de licence et, si acceptée, un
   relicenciement complet du projet.

## 9. Ce qu'il faudra produire pour une release

- fichier `LICENSE` (MPL-2.0) ;
- `LICENSE-BSD-3-Clause` pour les patches ;
- `third_party/licenses/` avec une notice par composant ;
- archive du code source correspondant à la version distribuée ;
- écran « À propos » avec les licences et les sources ;
- SBOM (CycloneDX ou SPDX) ;
- politique de confidentialité et de sécurité ;
- si GPL : texte GPL-3.0, offre de source, informations d'installation, liste des modifications.

## 10. Points à faire valider par un juriste

1. La qualification exacte du travail combiné Chromium + composants MPL + UI Nivra.
2. La redistribution des listes EasyList si un mode hors-ligne est ajouté.
3. L'utilisation des marques « Chromium », « Brave », « uBlock » dans la documentation.
4. La compatibilité Widevine/codecs avec la licence choisie.
5. Les obligations d'« installation information » pour les mises à jour signées.

## 11. État réel de la beta 1.0.0-beta.2

- Le binaire contient Chromium (BSD-3-Clause), adblock-rust 0.13.6 (MPL-2.0)
  et les composants adblock dérivés de Brave Core (MPL-2.0). Les notices sont
  dans `THIRD_PARTY_NOTICES.md` et `third_party/licenses/`.
- Les listes EasyList/EasyPrivacy, Liste FR, AdGuard et uBlock ne sont **pas**
  embarquées : elles sont téléchargées à l'exécution depuis leurs éditeurs et
  mises en cache localement. Une petite liste de secours maintenue par Nivra
  est incluse pour le mode hors ligne.
- Aucun code GPL (uBlock Origin, Helium) n'est inclus dans le binaire.
- Le code Nivra original est MPL-2.0 ; les patches Chromium sont BSD-3-Clause.
- L'archive source de chaque release doit contenir le dépôt au tag publié, le
  pin Chromium, les patches et les fichiers de licence. L'écran
  `chrome://credits` fournit les crédits Chromium complets.
- Les obligations MPL (source des fichiers MPL, notices, absence de
  restrictions supplémentaires) s'appliquent aux fichiers adblock vendorisés.
- Cette synthèse n'est pas un avis juridique ; la revue par un juriste reste
  recommandée avant une distribution commerciale.
