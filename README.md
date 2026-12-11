# enquetesnaturistes.fr

Site vitrine de la série *Enquêtes naturistes* (Éditions Naturistes). HTML et CSS purs, sans framework ni étape de construction : chaque page est un fichier `.html` qu'on peut ouvrir et corriger directement.

## Organisation

```
index.html                     accueil (une : tome 1.5)
mystere-au-levant.html         tome 1
premier-noel-au-levant.html    tome 1.5
ete-explosif-au-levant.html    tome 2 (avril 2027)
auteur.html, librairies.html, evenements.html, presse.html
mentions-legales.html, merci.html, 404.html
css/style.css                  la seule feuille de style (couleurs de la charte en tête de fichier)
fonts/                         polices hébergées sur le site (aucun appel à Google)
img/                           images du site
presse/                        visuels haute définition à télécharger
vercel.json                    adresses sans « .html » (/auteur au lieu de /auteur.html)
sitemap.xml, robots.txt        référencement
```

L'en-tête, la newsletter et le pied de page sont recopiés dans chaque page : pour changer un lien du menu, il faut le changer partout.

## Mise en ligne (Vercel)

1. Sur vercel.com : **Add New → Project**, importer ce dépôt GitHub. Framework : *Other*. Aucun réglage de build.
2. **Settings → Domains** : ajouter `enquetesnaturistes.fr` et `www.enquetesnaturistes.fr` (puis `enquetes-naturistes.fr` en redirection). Vercel indique les enregistrements DNS à créer chez le registrar.
3. **Analytics** : activer *Web Analytics* (sans cookie, pas de bandeau à prévoir), puis ajouter avant `</body>` de chaque page :
   `<script defer src="/_vercel/insights/script.js"></script>`

Chaque modification envoyée sur la branche `main` est mise en ligne automatiquement.

## Newsletter (Brevo)

Le formulaire est branché sur Brevo (liste « Lecteurs », double opt-in). Après inscription : `/merci` ; après confirmation : `/bienvenue`.

Dans chaque page, le formulaire envoie vers l'adresse `sibforms.com` du formulaire Brevo. Garder le champ `name="EMAIL"` et le champ caché anti-robots `email_address_check`.

## Vente des ePub (Payhip)

Les pages des tomes 1 et 1.5 ont une ligne « ePub » qui renvoie vers la fiche produit Payhip (`https://payhip.com/b/CODE`).
Le prix de l'ePub doit être identique au prix Kindle (prix unique du livre numérique).
Dans Payhip : cocher « Product is an ebook » (taux de TVA réduit) et régler la TVA « incluse dans le prix ».

## Reste à compléter

- [x] Mentions légales : adresse et SIRET.
- [x] Adresse de contact : `contact@enquetesnaturistes.fr`, redirection OVH vers la boîte habituelle (MX chez OVH : ne pas les modifier en branchant Vercel).
- [x] Lien Amazon direct du tome 1.5.
- [ ] Logo des Éditions Naturistes (pas encore sur le site).
- [ ] Images en haute définition : scène de terrasse du tome 1 sans texte, couvertures définitives.
- [ ] Page Facebook, si elle doit apparaître.
- [ ] Événements : dupliquer le bloc modèle en commentaire dans `evenements.html`.
- [ ] Couverture définitive du tome 2.
- [ ] Remplacer `PAYHIP_T1` et `PAYHIP_T15` par les vrais codes produits Payhip (après sortie de KDP Select si les ebooks y sont inscrits).
