# Outil « Portraits des anciens » — mode d'emploi

L'outil tient en un seul fichier, `portraits.html`. Il ne dépend pas de l'application du comité et n'utilise **aucune base de données**. Les fiches circulent sous forme de **documents Word (.docx)**, envoyés par WhatsApp ou par e-mail : le comité peut les ouvrir directement dans Word, et l'espace comité sait les importer.

```
Honoré (téléphone)                         Comité (ordinateur)
remplit la fiche en ligne   ── .docx ───▶  importe la fiche
« Envoyer ma fiche »          WhatsApp      rédige le portrait
                                            imprime l'affiche (A3/A4, PDF)
```

## 1. Configurer (2 min)

Ouvrez `portraits.html` avec un éditeur de texte (Bloc-notes, VS Code…) et remplissez le bloc `CONFIG` en haut du script :

| Clé | Valeur |
| --- | --- |
| `ECOLE` | Nom de l'école, tel qu'il doit apparaître sur les fiches et les affiches |
| `EVENEMENT` | Par exemple « Cinquantenaire 1976 – 2026 » |
| `DATE_LIMITE` | Date limite d'envoi des fiches |
| `LIEN_PUBLIC` | L'adresse de la page une fois en ligne (étape 2) |

**Le contact du comité (nom, numéro WhatsApp, e-mail) ne s'écrit pas dans ce fichier**, qui est public sur GitHub. Il se saisit dans l'espace comité avec le bouton **Contact du comité** : il est gardé dans votre navigateur et ajouté automatiquement aux liens d'invitation envoyés aux honorés. Saisissez-le avant d'envoyer les premières invitations. Le numéro format international, sans `+` ni espaces, par exemple `221770000000`.

## 2. Mettre la page en ligne (gratuit, sans compte développeur)

Les honorés ont besoin d'un lien à ouvrir sur leur téléphone. Il suffit d'héberger la page comme un simple fichier :

1. Allez sur **app.netlify.com/drop**. La création d'un compte gratuit est demandée.
2. Créez un dossier contenant uniquement `portraits.html`, renommé `index.html`, et glissez ce dossier sur la page.
3. Netlify vous donne une adresse du type `https://nom-au-choix.netlify.app`. Vous pouvez la renommer dans les réglages du site.
4. Copiez cette adresse dans `LIEN_PUBLIC`, puis glissez de nouveau le dossier pour mettre la page à jour.

GitHub Pages fonctionne aussi. La page ne contient aucune donnée : héberger le fichier ne publie rien de personnel.

## 3. Côté honorés

- Ils ouvrent le lien reçu par WhatsApp et remplissent la fiche en 8 étapes. Leurs réponses restent sur leur téléphone, même s'ils ferment la page.
- À la fin, **« Envoyer ma fiche »** crée un document Word, `fiche-portrait-Prenom-Nom.docx`, qui contient leurs réponses et leurs photos (réduites pour rester légères). Une connexion internet est nécessaire à ce moment-là.
- Sur iPhone, le partage s'ouvre directement : ils choisissent WhatsApp, puis le contact du comité.
- Sur Android et sur ordinateur, le document est enregistré dans les téléchargements, puis la page explique comment l'envoyer. Un bouton ouvre la discussion WhatsApp du comité ; il reste à joindre le fichier (trombone → Document). Android ne permet pas aux pages web de partager directement un fichier Word.

## 4. Côté comité — l'espace comité

Ouvrez `portraits.html` directement sur votre ordinateur, ou l'adresse en ligne suivie de `#comite` (lien « Espace comité » en bas de l'accueil). Utilisez Chrome, Edge ou Firefox, hors navigation privée.

1. **Ajouter des honorés** : une personne par ligne, au format `Nom ; téléphone ; catégorie`. Vous pouvez coller la liste depuis un tableur. Pour ajouter beaucoup de monde d'un coup, utilisez **Importer une liste (CSV)** : fichier `.csv` aux colonnes `Nom`, `Prénom`, `Téléphone`, `Catégorie` (un modèle est téléchargeable dans la fenêtre). Un téléphone ou une catégorie vide est remplacé par `NEANT`. Un aperçu s'affiche avant l'ajout, et les personnes déjà présentes dans la liste sont ignorées.
2. **WhatsApp** ouvre un message d'invitation pré-rédigé qui contient un lien personnel, avec le nom pré-rempli. Le statut passe à « Lien envoyé ».
3. **Importer des fiches reçues** : enregistrez les documents Word reçus sur WhatsApp, puis importez-les ou glissez-les sur la page. Importez bien le fichier d'origine : un document ouvert puis réenregistré dans Word perd les données nécessaires à l'import, même s'il reste lisible. Chaque fiche est rattachée automatiquement à la bonne personne. Si quelqu'un renvoie une fiche corrigée, la nouvelle version remplace l'ancienne et un avertissement s'affiche.
4. **Portrait** : « Générer un brouillon » rédige une biographie à partir des réponses ; corrigez-la, puis choisissez les photos et le format. L'aperçu se met à jour en direct, et le texte s'adapte à la page, puis continue automatiquement sur des pages supplémentaires s'il est long (« Imprimer / PDF » produit alors plusieurs pages pour ce portrait).
5. **Fiche Word** retélécharge à tout moment la fiche d'un honoré au format .docx.
6. **Imprimer / PDF** produit une affiche par page. Dans la fenêtre d'impression, choisissez « Enregistrer en PDF » et activez « Graphiques d'arrière-plan ». « Imprimer les portraits » produit d'un coup tous les portraits rédigés ou validés.
7. **Relecture** : si l'honoré l'a demandée, envoyez-lui le PDF de son affiche par WhatsApp, puis changez le statut à la main (« En relecture », puis « Validé »).

Avant d'imprimer, vérifiez les avertissements en haut de l'éditeur : informations à ne pas publier, autorisation d'exposition non cochée, demande de relecture.

## 5. Sauvegarder et travailler à plusieurs

L'espace comité est enregistré **dans le navigateur de l'ordinateur**. Vider les données du navigateur l'efface.

- Cliquez régulièrement sur **« Sauvegarder l'espace »**. Vous obtenez un fichier `portraits-sauvegarde-AAAA-MM-JJ.json` qui contient toutes les fiches et tous les portraits rédigés.
- Pour qu'un autre membre du comité reprenne le travail, envoyez-lui ce fichier. Il l'importe avec « Restaurer une sauvegarde » ; pour chaque fiche, c'est la version la plus récente qui est gardée.
- Ces fichiers contiennent des données personnelles (téléphones, photos) : partagez-les uniquement au sein du comité.


## Télécharger un portrait

Dans l'onglet « Rédaction » d'un honoré : **Portrait Word (.docx)** télécharge un document Word entièrement modifiable (texte, photos, bandeaux) qui reprend la mise en page de l'affiche. Word reflue le texte : la coupure des pages peut différer légèrement du PDF ; **PDF / Imprimer** ouvre l'impression, où il faut choisir « Enregistrer au format PDF ». Dans les deux cas le fichier se nomme `portrait-Nom-prenom` (ex. `portrait-Ndiaye-Aminata.docx`).

## Mettre des passages en gras

Dans la biographie, un passage entouré de deux astérisques, par exemple `**Prix national de l'enseignement 2015**`, est imprimé en gras (affiche, PDF et Word). Sélectionnez le texte puis cliquez sur « G Mettre en gras la sélection ». Le brouillon automatique met déjà en gras le nom, les distinctions et le maître marquant ; la consigne « Copier pour une IA » demande aussi à l'assistant de marquer les passages importants.

## Taille des photos

Dans l'onglet « Rédaction », un curseur « Taille » (de 40 % à 180 %) règle la photo principale et chacune des photos du bas. L'aperçu, le PDF et le Word suivent. La légende s'affiche toujours sous sa photo, centrée.

## Envoyer le portrait pour validation

Quand le portrait est fini, cliquez sur « Envoyer pour validation » (onglet « Rédaction »). Le message est préparé : modifiez-le si besoin, téléchargez le Word ou le PDF, puis envoyez-le par WhatsApp (le numéro de l'honoré est déjà renseigné) ou par e-mail s'il en a donné un. Sur iPhone, « Partager le fichier » joint directement le Word. Le statut passe à « En relecture » : quand l'honoré répond, passez-le à « Validé » dans la liste déroulante du statut.

## Modifier la fiche reçue

Dans l'onglet « Fiche remplie », le bouton « ✎ Modifier la fiche » ouvre les mêmes champs que le formulaire de l'honoré : corrigez les réponses, ajoutez, remplacez ou retirez des photos (et leurs titres). Tout est enregistré automatiquement. Cliquez sur « Terminer les modifications » pour revenir à la rédaction : le brouillon du portrait suit les nouvelles réponses, sauf les textes que vous avez déjà rédigés à la main. Attention : réimporter une nouvelle fiche de la même personne remplace les réponses modifiées.

## Modifier la photo principale

Dans l'onglet « Rédaction », sous « Photo principale (en haut) » : choisissez une autre photo de la fiche dans la liste, ou cliquez sur « Remplacer par une autre photo… » pour en importer une nouvelle (l'ancienne reste dans la fiche, sans apparaître en bas du portrait). « ↻ Pivoter » tourne la photo d'un quart de tour si elle est couchée. Le curseur « Taille » règle son agrandissement.

## Rappel WhatsApp à plusieurs personnes

Dans la liste, cochez les personnes à relancer (la case de l'en-tête coche toute la liste affichée ; « Sélectionner : fiches en attente » coche celles dont la fiche n'est pas reçue), puis cliquez sur « 🔔 Rappel WhatsApp ». Modifiez le message si besoin : `{nom}` et `{lien}` sont remplacés pour chaque personne. WhatsApp n'autorise pas l'envoi à plusieurs personnes en une fois : cliquez sur « Envoyer à… », envoyez le message dans WhatsApp, revenez à l'outil et passez à la suivante. La date du dernier rappel est conservée.
