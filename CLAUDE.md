# Amicale Albaraka — guide pour Claude

Application de gestion interne du bureau de l'Amicale Albaraka (Président, Secrétaire général, Trésorier) : projets immobiliers, adhérents et paiements, chèques, factures, travaux, documents, export/import Excel, assistant IA, connecteur MCP pour Claude.

## Avec l'utilisateur

- Il écrit en **darija** (lettres latines) ou en français. Réponds dans la même langue, simplement, avec des étapes numérotées et des noms de boutons exacts. Il travaille surtout **sur téléphone**.
- Chaque nouvelle version : il doit **désinstaller l'ancienne app** avant d'installer le nouvel APK (GitHub > Actions > « Construire l'APK » > artefact `amicale-albaraka-apk`).
- Le dépôt est **public** : ne jamais committer de secret, ni ses vrais fichiers Excel (noms, téléphones, montants des adhérents).

## Où est le code

| Chemin | Rôle |
|---|---|
| `dev/src.html` | **Source principale** : une seule page (HTML + CSS + JS dans une IIFE). C'est ici qu'on modifie l'app. |
| `dev/build.py` | Transforme `src.html` en version Android (`app/src/main/assets/index.html`, Firebase, connexion) et en version web (`dev/out/web.html`). Les remplacements sont stricts (`rep` échoue si le texte cherché change) : si tu modifies un passage que `build.py` remplace, adapte `build.py`. |
| `dev/tests/smoke.js` | Test de bout en bout (jsdom, Firebase et Gemini simulés, import d'un Excel d'exemple inventé). |
| `dev/fb-entry.js` | Entrée du bundle Firebase. Après ajout d'un export : `npm run firebase-bundle`. |
| `app/` | Coquille Android (WebView, `MainActivity.kt`, `app/build.gradle.kts` pour la version). Ne pas modifier `app/src/main/assets/index.html` à la main : il est régénéré. |
| `.github/workflows/deploy-web.yml` | Version web sur GitHub Pages (même Firebase, mêmes comptes) : https://othmaneelharrar7-star.github.io/amicale-albaraka/ — publiée à chaque push sur `main`. |
| `mcp/worker.js` | Connecteur MCP sur Cloudflare Workers : lecture + écriture (modifier_adherent — avec `deplacer_vers` pour changer un adhérent de lot avec ses paiements —, ajouter_adherent, ajouter_paiement, ajouter_cheque, joindre_fichier ; jamais de suppression). Écritures en PATCH avec `updateMask` (les autres champs, dont `src`, sont gardés). Déployé par `.github/workflows/deploy-mcp.yml` à chaque push dans `mcp/`. |
| `.github/workflows/sauvegarde.yml` + `.github/scripts/sauvegarde.mjs` | Sauvegarde automatique chaque nuit : toute la base (photos comprises), gzip + AES-256-GCM, artefact GitHub gardé 90 jours. Clé dérivée du secret `CLOUDFLARE_API_TOKEN` (ou secret `BACKUP_KEY`), enregistrée dans `am_meta/backup` et affichée dans le Tableau de bord. |
| `firestore.rules` | Règles Firestore (accès aux comptes connectés). L'inscription publique est désactivée dans Firebase : les comptes sont créés à la main. |

## Faire une modification

1. Modifier `dev/src.html` (et `dev/build.py` si besoin).
2. `python3 dev/build.py`
3. `cd dev && npm ci && npm test` → doit finir par `OK : test réussi`. Ajoute des vérifications dans `smoke.js` pour les nouvelles fonctions.
4. Augmenter la version : `versionCode` / `versionName` dans `app/build.gradle.kts` et `APP_VERSION` dans `dev/src.html`.
5. Commit + push sur `main` : GitHub Actions reconstruit, teste et produit l'APK. Vérifier avec `gh run list`.
6. Expliquer à l'utilisateur ce qui a changé, en darija, et comment installer.

## Modèle de données (Firestore, collections préfixées `am_`)

- `projets` : `nom`, `sections` (« Appartements, Résidence 1, … »), `ordre`, `modele` (fichier Excel d'origine importé).
- `adherents` : `projet`, `section`, `lot`, `etage`, `immeuble`, `nom` (vide = lot DISPONIBLE), `tel`, `surface`, `prixM2`, `prix`, `avance`, `dejaPaye`, `tranches`, `refCheque`, `banque`, `note`, `src` (lien vers la ligne du fichier Excel d'origine : ne jamais le perdre).
- `paiements` : `adherentId`, `projet`, `date`, `montant`, `tranche`, `mode`, `reference`, `banque`, `note`.
- `paiements.chequeId` : chèque lié dans `cheques` (case « l'ajouter aussi dans la page Chèques » ; montant du chèque = somme des paiements liés, utile quand un chèque est réparti sur plusieurs lots). `adherents.montantT60` : montant de la tranche 60 % fixé à la main.
- `historique` : journal des modifications (`at`, `by`, `action`, `col`, `label`, `details`, `proj` — pas `projet`). Écrit par le wrapper de `save`/`remove` (dev/src.html, coupé pendant un import : une seule ligne « Import Excel ») et par le connecteur MCP (`by: "Claude (connecteur)"`).
- `cheques`, `factures` (`valP`/`valT` = validations), `phases`, `journal`, `documents`, `fichiers` (pièces jointes en Bytes ≤ 950 Ko), `meta` (`config` : jeton App Check ; `mcp` : adresse du connecteur).
- Montant payé = `dejaPaye` + somme des paiements. `dejaPayeParts` = détail des versements lu dans le fichier Excel (case « Montant payé » écrite comme `=900000+400000`), valable seulement si la somme = `dejaPaye` (`partsValid`). Les données déjà importées sont complétées automatiquement depuis le fichier d'origine gardé (`excelPartsFromModels`). « Ajouter le chèque » transforme tous ces versements en vrais paiements (tranche 1…n), `dejaPaye` passe à 0. Projets « Casino » = bungalows (pas d'étage ni d'immeuble) ; étage/immeuble seulement pour Sid El Abed et la partie Appartements de Val d'Or (`showEtage`).

## Sauvegarde et restauration

Tableau de bord > Sauvegarde : « Télécharger une sauvegarde » (JSON complet, photos en base64, sans `am_meta`) et « Restaurer depuis un fichier » (JSON ou `.json.enc` de la sauvegarde automatique). La restauration **ne recrée que les éléments absents** (supprimés depuis) et ne modifie jamais ceux qui existent. Format : `{app:"amicale-albaraka", type:"sauvegarde", collections:{<col>:[{__id, ...champs}]}}`, octets en `{__bytes:base64}`.

## Fonctions ajoutées en v5.0

Reçu PDF de chaque paiement (canvas → JPEG → PDF écrit à la main, `pdfFromJpegs`) avec envoi (`AndroidBridge.shareFile`) et message WhatsApp ; rapport du mois PDF (Dépenses > Caisse) ; caisse et banque par mois ; filtre « Avance incomplète » avec relance WhatsApp ; pastille des chèques à traiter ; lecture de la photo d'un chèque par Gemini (`chqOcr`, `generateContent` avec image) ; déplacer / répartir un paiement ; alertes à l'import (`xlFormulaWarns` : formule qui lit une autre ligne, `SUM` qui oublie des lignes) ; bouton retour Android (`window.appBack`).

## Points sensibles

- **Excel** : export avec ExcelJS (tableaux `TableStyleMedium2`, look « Liste par étage »). Le bouton Excel des adhérents réécrit **le fichier d'origine** de l'utilisateur (`buildFromModel`) : on ne change que les cellules modifiées, on insère les nouveaux adhérents à leur place en gardant formules, tableaux et fusions. Toute modification ici doit être testée sur un vrai fichier (demander à l'utilisateur de l'envoyer, ne pas le committer).
- **Assistant IA** : Gemini via Firebase AI Logic, App Check par jeton de débogage stocké dans `am_meta/config`. Liste de modèles avec repli (`AI_MODELS`).
- **Design** (v5.2, choisi par le bureau d'après une maquette) : fond crème `#F3EEE6`, cartes crème claires arrondies, **vert forêt** `#17392D` (boutons principaux, onglet de projet, barre d'onglets, bandeau des totaux), **corail** `#E4673E` pour les actions d'ajout (+ Paiement, + Adhérent…), l'onglet actif et les alertes, titres et noms en serif (Georgia), chiffres en sans-serif, bouton Excel vert clair. Deux couches CSS à la fin du `<style>` : « Design moderne et simple » (v5.1, structure) puis « Style crème, vert forêt et corail » (v5.2, couleurs) ; elles priment sur l'ancien thème verre. En-tête : un seul bouton « Menu » (`#btn-dash`) ; `#btn-xl-all` et `#btn-proj` restent dans le DOM mais cachés (`.keep-hidden`), leurs actions sont dans les raccourcis du Menu. Actions secondaires (Importer Excel, Sélectionner) regroupées dans « ⋯ » par `moreMenus()`. Fil d'Ariane `#crumb` (projet › partie). Page Adhérents : bandeau photo du projet (`coverOpen`, photo du formulaire projet, sinon image par défaut `dev/cover.b64` injectée par `build.py` à la place de `__COVER__`) avec panneau « verre » (`.glass-panel`) ; écran de connexion sur la même image (`.login-cover`). Ne pas modifier le logo (`dev/logo.b64`).
- **Style « Riad »** (v5.5, choisi par le bureau ; remplace « Pulse » v5.4) : dernière couche CSS du `<style>` (« Style « Riad » »), elle prime sur les couches précédentes. Fond sable clair, **bleu nuit** `#1F2A44` (texte, boutons, onglet actif, barre d'onglets), **terracotta** `#E0592A` (actions d'ajout, alertes), police Inter Tight, cartes blanches **opaques** (les données ne sont jamais sur un motif). Motif de lettres arabes (image fournie par le bureau, `dev/harf.b64` injectée par `build.py` à la place de `__HARF__`, variable CSS `--harf`) seulement dans les zones vides : fin de page (`main.wrap::after`, `.sheet>:last-child::after`, foncé en bas puis 60 % vers le haut) et fond de l'écran de connexion (`#login`), plus (v5.8) à droite de l'en-tête (`header::before`) et à côté des boutons d'action (`#view .head::before`). Remplace le zellige (v5.6). En-tête opaque et onglets de projet sans fond ni flou (évite des rectangles blancs dans la WebView). En-tête « A » : grand titre, projets en onglets soulignés d'orange (`.pcard` : la carte contient aussi `.pc-s`/`.pc-b`/`.pc-c`, cachés ; les tests cherchent le nom dans `.pc-n`). Pas de calligraphie arabe (refusée par le bureau).
- **Accueil « مرحبا »** (v5.7, `welcome()` dans `dev/build.py`) : après chaque connexion, écran sur l'image des lettres avec « مرحبا أيها الرئيس / الكاتب العام / يا أمين المال ». Le rôle de chaque compte est choisi une fois par la personne et gardé dans `am_meta/roles` (`{email: president|sg|tresorier}`) : aucune adresse dans le code (dépôt public).
- Accessibilité : vrais `<button>`, labels, `aria-*`, zones tactiles ≥ 44 px.
