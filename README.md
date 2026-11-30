# Page de commande Add-on 8x8 – Paulo (AIS-28)

Page web dédiée qui héberge le chat **Paulo** (agent AI Studio AIS-28, widget `wgt_sand_2c93f7f3`).
Elle est réservée aux clients en contrat direct avec 8x8 : le lien n'est partagé qu'avec eux et la page n'est pas indexée par les moteurs de recherche.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | La page complète : texte FR / EN, aide pour trouver le code de licence, widget Paulo. |
| `robots.txt` | Interdit l'indexation par les moteurs de recherche. |
| `assets/8x8-logo.svg` | À ajouter : logo officiel 8x8 (version dark grey), récupéré sur brand.8x8.com. Sans ce fichier, la page s'affiche sans logo. |

## Code du widget (déjà inclus dans index.html)

À coller juste avant `</body>` si tu reprends le widget sur une autre page :

```html
<ai-studio-widget widget-id="wgt_sand_2c93f7f3"></ai-studio-widget>
<script src="https://widget.8x8.studio/v1/ai-studio-widget.js" async></script>
```

Le `widget-id` ne change jamais. Message d'accueil, boutons de démarrage, couleur et agent se modifient dans AI Studio (Deploy > Web Widgets), sans toucher à la page.

## Mise en ligne avec GitHub Pages

1. **Créer le dépôt.** Sur GitHub : *New repository*, par exemple `8x8-addon-order`.
   - Dépôt **public** : GitHub Pages fonctionne avec un compte gratuit. Le code de la page est alors visible, ce qui ne pose pas de problème : il ne contient ni secret ni donnée client.
   - Dépôt **privé** : GitHub Pages demande un plan payant (Pro, Team ou Enterprise). La page publiée reste accessible à toute personne qui a le lien.
2. **Déposer les fichiers.** *Add file > Upload files*, glisser `index.html`, `robots.txt` et le dossier `assets/`, puis *Commit changes*.
3. **Activer Pages.** *Settings > Pages* > *Build and deployment* > Source : *Deploy from a branch* > Branch : `main`, dossier `/ (root)` > *Save*.
4. **Récupérer l'adresse.** Après une à deux minutes, GitHub affiche l'URL, du type `https://<ton-compte>.github.io/8x8-addon-order/`.
5. **Tester.** Ouvrir l'URL, accepter les conditions du chat, cliquer sur un bouton de démarrage et suivre un parcours complet (voir « Jeu de test » plus bas).
6. **Option : domaine personnalisé.** *Settings > Pages > Custom domain* (par exemple `commande.8x8-france.fr`), puis créer chez le gestionnaire DNS un enregistrement CNAME vers `<ton-compte>.github.io`. Cocher *Enforce HTTPS*.

Pour mettre à jour la page : modifier `index.html` sur GitHub (icône crayon) puis *Commit* ; la nouvelle version est en ligne en une minute environ.

## Diffuser le lien

- Uniquement aux clients en direct : email de Paul, signature, emails d'onboarding ou de renouvellement.
- Un QR code peut être généré à partir de l'URL pour les supports imprimés.
- Ne pas mettre le lien sur 8x8.com ni sur un réseau social.

## Réglages côté AI Studio (déjà faits)

| Élément | Valeur |
|---|---|
| Agent | AIS-28 (Paul Add-Ons - Paulo), ID 13602 |
| Widget | AIS-28 Paulo - Commande Add-on, ID 1196, mode chat, modèle gpt-5.4 |
| Session | Conservée entre onglets, fin après 45 minutes sans message (le client va copier le SKU dans la console) |
| Démarrage | Boutons A / B / C (nouvelles licences, upgrade, besoin temporaire) |
| Conditions | Texte RGPD FR / EN à accepter avant le chat |
| Projet AI Studio | AIS-28 Paulo - Add-ons Paul (ID 594) |
| Variables | `PAULO_ALERT_TO` (destinataire de l'alerte, actuellement amine.ketata@8x8.com pour la phase de test), `PAULO_ACK_ENABLED` (accusé de réception au client, actuellement `non`) |

## Passage en production

1. Paul complète `paulo_sku_catalog` (codes réels, numéros inclus par licence) et valide `paulo_country_rules` et `paulo_partner_domains`.
2. Passer `PAULO_ALERT_TO` à `paul.petras@8x8.com`.
3. Passer `PAULO_ACK_ENABLED` à `oui` si Paul veut l'accusé de réception automatique au demandeur.
4. Prévenir le UK Deal Desk que les demandes arrivent désormais sans opportunité et qu'il la crée.

## Jeu de test

| Étape | Réponse |
|---|---|
| Type | A · Nouvelles licences |
| Sites | 1 |
| Adresse | 12 rue de la République, 69002 Lyon, France |
| SIRET | 552 081 317 66522 (SIRET public d'EDF, uniquement pour tester la recherche) |
| Licence | XF Pro-VOSVC0232-01ROW-FR, 5 licences |
| Numéros | 7 en 04 → l'agent doit répondre « 5 inclus, 2 de plus » |
| Partenaire | Écrire « je suis chez Ozitem » → l'agent doit arrêter et renvoyer vers PartnerXchange |

Chaque demande est enregistrée dans la table `paulo_requests` (statut `submitted` ou `handover`). Pense à passer tes essais au statut `test`.
