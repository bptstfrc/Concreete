# Concreete, mise en ligne sur Vercel

Contenu du dossier
- index.html : la démo complète (V54)
- og.png : l'aperçu affiché quand tu partages le lien par message
- apple-touch-icon.png : l'icône si on ajoute le site à l'écran d'accueil d'un iPhone
- vercel.json : réglages Vercel (pas de cache sur la page, pour voir tout de suite tes mises à jour)

Étapes
1. Sur github.com, crée un dépôt nommé concreete-demo (privé ou public).
2. Add file > Upload files : glisse les 4 fichiers, puis Commit changes.
3. Sur vercel.com, connecte-toi avec GitHub > Add New > Project > choisis concreete-demo.
4. Framework Preset : Other. Ne touche à rien d'autre. Deploy.
5. Le site est en ligne sur https://concreete-demo.vercel.app

Si l'adresse finale est différente
Dans index.html, remplace les 3 occurrences de https://concreete-demo.vercel.app par ta vraie adresse,
sinon l'aperçu du lien (og.png) ne s'affichera pas dans les messages.

Mettre à jour la démo
Remplace index.html dans GitHub (Add file > Upload files). Vercel republie tout seul en moins d'une minute.

Nom de domaine
Vercel > ton projet > Settings > Domains > ajoute concreete.fr (ou autre), puis suis les indications DNS.
Pense ensuite à changer l'adresse dans index.html comme expliqué plus haut.
