# Fonctionnalités

Liste des fonctionnalités courantes ou souhaitées

  * [x] page d'accueil (avec derniers billets) => **on devrait pouvoir choisir QUOI afficher sur la page d'accueil** parmi la liste des billets du blog, un fichier statique défini ou encore le début de la documentation/wiki
  * [x] Tri ascendant/descendant des billets de la page d'accueil avec une limite personnalisable. On peut ainsi afficher : 
    * la liste des derniers billets
    * la liste des premiers billets
    * limiter le nombre afficher parmi ces deux dernières
    * réordonner le résultat suivant un tri ascendant/descendant
  * [ ] menu principal personnalisable : permettre d'ajouter automatiquement tous les billets statiques ? (exemple du site vitrine) ou bien lister les billets à afficher en menu principal ? Ou encore un menu secondaire pour afficher la liste des fichiers statiques ?
  * [x] liste des billets avec pagination
  * [x] page d'à propos non obligatoire (menu s'adapte pour la proposer si elle existe, choix du nom de la page d'à propos, etc.) **Idée** : faire de la page d'à propos un plugin pour voir à quel point il est possible d'utiliser les plugins pour afficher cette simple page comme d'une fonctionnalité ?
  * [ ] Nuage de balises/tags, de manière optionnelle (soit on liste les balises par ordre alphabétique, soit un nuage de tags)
  * [ ] Gestion des billets (ajout, suppression, modification des méta-données, y compris la date de publication). **Idée** : faire un autre outil de gestion des billets ? bm = blog manage ?
  * [x] Flux RSS
  * [x] Mots-clés par page (keywords) pour un meilleur référencement de chaque page
  * [ ] Personnalisation de l'URL (une sorte d'expression régulière (comme les fichiers MP3) pour définir comment les billets de blogs ou les pages wiki, doc, etc. doivent être affichées). Example : "%postdir%/%year%/%month%/%post_title%". Pareil pour le format de date !!
  * [x] Format de date personnalisable
  * [ ] Format de date personnalisable via expression régulière, comme pour la personnalisation de l'URL. Example : "%year%/%month%/%day%"
  * [x] Liens permanent pour chaque billets => comme le site généré est statique, ça semble assez logique…
  * [x] Billets persistants (pages statiques). Dossier **pages** actuellement.
  * [x] Choix de la date de publication d'un billet : 
    * Permet de publier dans le passé ou le futur
    * Permet indirectement de *prévoir des billets à l'avance*
  * [ ] État d'un billet : 
    * brouillon : ne sera pas publié, même si la date est dans le passé. Si on regénère le blog, ça ne génèrera pas le billet
    * prêt-pour-publication : billet publié dans le résultat
    * abandonné : billet qui ne sera pas pris en compte pour le résultat. Sorte de billet archive en local.
  * [x] Traduction du blog résultant : 
    * Anglais
    * Français
  * [x] Traduction du logiciel en ligne de commande : 
    * Anglais
    * Français
  * [x] Fichiers statiques : il est possible de définir un ensemble de fichiers que nous voudrions voir apparaître dans le blog résultant
  * [ ] Système de template simple (l'actuel est *bien trop compliqué*). À adopter : lua-resty-template
  * [x] Système de commentaire (Isso me semble très bien comme outil Libre, installable soi-même, etc.)
  * [x] Badge StatusNet (Cf. [Badge ELI](http://eli.depotoi.re/)
  * [x] Sauvegarde de son blog : sauve l'ensemble des dossiers et fichiers nécessaires pour refaire fonctionner son blog avec une autre version de Makefly
  * [ ] Sauvegarde contenant des informations sur la version du Makefly que nous avons => permettrait de pouvoir faire des migrations entre plusieurs versions de Makefly !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

----


backup command
publish command
theme creation command
You can so:

create posts
add tags to them
add specific keywords to them
add image
generate an RSS feed
give some static files (for an example to share PDF)
have your own template
create some static pages
translate Makefly in your language
prepare some post and publish them in the future
add comments on each post
add an about page, an introduction on main page and/or a specific footer content
display your identica statuses in sidebar
backup your configuration file, theme, static files and some important files for your Makefile blog
publish your blog on the web
create your own theme