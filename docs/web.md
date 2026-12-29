# Le site web

Micabo devient aussi un site. Même Supabase, mêmes cours, même fiche, mêmes cartes — et
délibérément **pas la même app**. Ce document est le plan : ce que le site est, ce qu'il n'est
pas, à quoi il ressemble, comment il se déploie, et comment un abonnement acheté sur l'iPhone
est reconnu dans le navigateur.

Ce document a été écrit avant le code, puis tenu à jour étape par étape. Les cinq étapes sont
faites, et **en octobre 2026 le site a rejoint le parcours de l'app** : Home, Leçons, Examen,
Profil, la leçon en chemin, Mika, les flashcards par leçon. Le plan de cette refonte, ses
décisions et ses dix lots sont dans [`refonte-web.md`](refonte-web.md) ; l'état qui en résulte
est en fin de document, sous [La refonte parcours](#la-refonte-parcours-et-létat-doctobre-2026).

Ce qui suit reste vrai pour tout ce qui n'a pas bougé — le schéma, l'authentification, l'abonnement
et sa mise en commun, le déploiement, le SEO — et vaut comme histoire pour le reste : les sections
qui décrivent *Aujourd'hui*, *Réviser*, *Progrès* ou la fiche à 30 % parlent du site tel qu'il
était, et sont marquées comme telles.

## Ce qui existe déjà, et qui décide de tout le reste

Le schéma a été écrit pour ce jour-là. La migration des comptes le dit dans son premier
commentaire : « pour qu'un étudiant retrouve ses cours sur un autre appareil, **et plus tard sur
le web** ». Trois conséquences, et elles sont acquises :

- **L'identifiant vient du client**, donc le web crée ses cours avec le même genre d'UUID que
  l'iPhone, sans table de correspondance ;
- **`updated_at` est posé par le serveur**, donc deux appareils qui écrivent la même ligne se
  résolvent sans faire confiance à l'horloge d'un navigateur ;
- **le cloisonnement est dans Postgres**, pas dans l'app, donc un client web n'a aucun moyen de
  demander les cours de quelqu'un d'autre, même en trafiquant sa requête.

L'état réel du projet, vérifié :

| Chose | État |
| --- | --- |
| Projet Supabase | `khuzodsrznanzhwlbjbx` (`Feymind_flashcards`), `eu-north-1`, sain |
| Migrations appliquées | les quatre du dépôt |
| Fournisseurs d'authentification | **Apple, Google et courriel sont allumés** (`GET /auth/v1/settings`) |
| CORS des Edge Functions | `Access-Control-Allow-Origin: *`, préflight géré |
| Autorisation des Edge Functions | la **clé anonyme** suffit ; aucune fonction ne lit l'utilisateur |
| Limitation d'usage | **aucune**, nulle part |
| Abonnements | **corrigé** — le gratuit existe depuis la PR #37 : `ProAccess.swift`, `SheetGate`, deux paywalls natifs, et `docs/revenuecat.md`. Il n'y a en revanche **aucune table `entitlements`** : `ProAccess` lit un drapeau local, donc le site n'a rien à lire |
| Ce qui ne monte jamais | images d'occlusion, audio des cartes, couvertures, `Exam.scheduleBackup` |
| Ce que l'iPhone ne redescend jamais | `exams`, `review_logs` (montés seulement) |

Ces deux dernières lignes sont les seules vraies dettes que le site va révéler. On y revient en
[Ce que le site casse côté iOS](#ce-que-le-site-casse-côté-ios).

## Le site n'est pas l'app

C'est la décision qui gouverne tout le reste, et elle se résume en une phrase : **l'iPhone est
la poche, le site est le bureau.**

On sort son téléphone dans une file d'attente, et ce qu'on veut alors est de réviser : d'où les
trois onglets avec Réviser au milieu, le bouton de session ancré sous le pouce, et un appui
entre le lancement et la première carte. On s'assied devant un écran pour **travailler** : on
dépose un polycopié, on lit une fiche en grand, on corrige vingt cartes à la suite, on pose ses
examens sur un vrai calendrier.

Donc :

| | iOS | Web |
| --- | --- | --- |
| Écran d'ouverture | **Réviser** | **Cours** |
| Navigation | trois onglets en pied d'écran | une barre latérale, et le clavier |
| Import | scan, photo, PDF, Word, YouTube | glisser-déposer, coller, YouTube, **et un paquet Anki** |
| Session | le pouce, quatre boutons | **le clavier** : espace pour retourner, 1–4 pour noter |
| Fiche | une colonne, lecture au doigt | une colonne de lecture, **et l'impression** |
| Parcours d'accueil | 22 écrans | court, et pas le même (voir plus bas) |

Ce que le web **n'aura pas**, et il ne s'agit pas de retard :

- **le scanner de documents** — `VNDocumentCameraViewController` n'existe pas dans un
  navigateur, et un `<input capture>` sur un portable ouvre une webcam, ce qui donne une photo
  de polycopié inexploitable. Le glisser-déposer le remplace, et il est meilleur ici ;
- **l'éditeur d'occlusion et l'audio des cartes** — leurs données ne quittent jamais l'appareil
  aujourd'hui. Une carte à occlusion s'affichera donc sur le web **sans son image**, avec une
  ligne qui dit pourquoi, jusqu'à ce qu'un seau de stockage existe ;
- **les vibrations**, évidemment. Et rien ne les remplace : un site qui fait clignoter un
  élément à chaque appui pour « compenser » le retour haptique est un site qui clignote ;
- **les 22 écrans du parcours d'accueil.** Quelqu'un qui a installé une app s'est déjà engagé ;
  quelqu'un qui arrive de Google donne dix secondes.

Ce que le web aura **et que l'iPhone ne peut pas avoir** — c'est ce qui justifie le site
au-delà de la vitrine :

- **le lien vers une fiche.** Un étudiant envoie sa fiche dans le groupe de la classe, celui qui
  la reçoit la lit sans rien installer, et lit en bas « fais la tienne ». C'est la seule boucle
  de croissance que Micabo peut avoir, et elle est impossible dans une app ;
- **l'impression.** Une fiche *est* une page — le README ne dit rien d'autre depuis le début. Une
  feuille de style d'impression coûte presque rien et les fiches se relisent sur papier la veille
  au soir ;
- **le clavier**, pour l'import, l'édition en série et la session.

## La page d'accueil

turbo.ai est la bonne référence de **structure** : il dit ce qui entre, ce qui sort, et pour qui
c'est. C'est aussi la mauvaise référence de **forme** : c'est une liste de fonctionnalités
empilées en sections, et en 2026 le site de chaque outil d'IA scolaire ressemble à ça — ce qui
est précisément la tête d'un site fait à la chaîne.

La règle du parcours d'accueil s'applique mot pour mot ici : **la démonstration est le seul
argument.** Une page qui montre une chose est plus crédible qu'une page qui en promet six.

Les sections, dans l'ordre :

| # | Section | Ce qu'elle fait |
| --- | --- | --- |
| 1 | **Accroche** | Une phrase, aucun paragraphe de sous-titre, et **une zone de dépôt à la place du bouton**. Le visiteur peut poser un PDF avant d'avoir un compte |
| 2 | **La transformation** | Le mur de texte brut à gauche, la fiche à droite, et le passage de l'un à l'autre **piloté par le défilement**. Le vrai composant de fiche, le vrai document de démonstration (`OnboardingDemo`, le cycle de l'eau), pas une capture |
| 3 | **La courbe de l'oubli** | Un graphe, deux lignes de légende. Le port TypeScript de `RetentionCurve`. Seule section de pédagogie |
| 4 | **Les cartes** | Une carte qu'on retourne et qu'on note **au clavier, dans la page**. Pas une capture d'écran d'une session |
| 5 | **Le mode examen** | Le calendrier qui se remplit, cerne le jour J et pose ses six points. C'est la fonctionnalité que personne d'autre n'a, elle mérite sa section |
| 6 | **Sur ton téléphone aussi** | Le badge App Store, un cadre de téléphone, trois lignes. Court |
| 7 | **Le prix** | Deux cartes, l'annuel mis en avant, **le prix écrit**. Une grille de prix qui cache son prix se lit comme un tunnel de vente |
| 8 | **Questions** | Six à huit, et de vraies questions : mes cours sont-ils privés, ça marche en anglais, que se passe-t-il à la fin de l'essai |
| 9 | **Pied de page** | Mentions, contact, confidentialité et conditions — qu'Apple et Google exigent de toute façon |

Ce qu'on **ne met pas**, et chaque ligne est un tell :

- pas de mur de logos « ils nous font confiance » : une app d'étudiants n'a pas de clients
  d'entreprise, et un mur de logos inventés se repère en une seconde ;
- pas de carrousel de témoignages à photos d'avatars ;
- pas de bulle de chat en bas à droite ;
- pas de mur de consentement aux cookies, parce qu'on ne pose pas de cookie de pistage ;
- **aucune étoile scintillante, aucun `✨`, aucun dégradé violet.**

### Et sur iPhone, ce n'est pas cette page

Les neuf sections ci-dessus sont celles du **bureau**. Un visiteur qui ouvre `micabo.app`
depuis un iPhone tient déjà l'appareil sur lequel Micabo est une app native : lui dérouler
neuf sections pour finir par un badge en bas de page revient à lui démontrer une chose qu'il
peut installer tout de suite. Alors `/` rend l'autre page — l'icône, une phrase, le bouton
App Store, l'écran de révision dans un cadre de téléphone, trois raisons, et c'est fini.
C'est `components/landing/IphoneLanding.tsx`, et c'est la section 6 promue en page entière.

Quatre décisions tiennent dedans, et elles se relisent dans `lib/iphone.ts` :

- **on regarde l'agent, pas la largeur.** Une bascule en CSS enverrait les deux pages dans le
  même document, et une bascule en JavaScript ferait clignoter l'une avant l'autre. L'iPad
  reste sur la vitrine : Safari s'y déclare `Macintosh` depuis iPadOS 13, et l'écran est celui
  d'un bureau ;
- **rien n'est redirigé.** L'adresse reste `/`, avec ses canoniques et ses `hreflang` : deux
  pages sous une seule URL, pas une URL de plus à faire indexer ;
- **les robots gardent la vitrine.** Applebot explore avec un agent d'iPhone ; sans cette
  porte, l'adresse qui porte tout le référencement ne serait, pour lui, qu'un bouton de
  téléchargement. Googlebot explore en Android, donc rien de ce qui est indexé ne change ;
- **`?web` rend la page complète.** Un téléphone n'est pas une raison de refuser une page à
  quelqu'un qui la demande, et c'est le lien discret en bas de la page de téléchargement. Une
  session déjà ouverte y lit Ouvrir l'app à la place.

Pas de shader sur cette page-là, contrairement au bandeau du bureau : la lueur est un radial
CSS. Un contexte WebGL coûte de la batterie et un temps d'affichage sur un appareil qu'on
tient à la main, et cette page a exactement un travail — mener au bouton.

## Le design, et comment il n'a pas l'air fait par une IA

Le fond de l'affaire, c'est que Micabo **a déjà une identité visuelle**, et que cette identité est
du papier. Les tells d'une page faite à la chaîne sont connus et tiennent en une liste courte —
tout est centré, trois colonnes de fonctionnalités à tuiles arrondies, un dégradé violet-bleu en
fond de bandeau sombre, des cartes en verre dépoli qui flottent, Inter en quatre graisses, des
sous-titres `gris 400`, un emoji par section. Ne pas les faire ne suffit pas ; en faire autre
chose, si.

**Et il faut corriger une chose que j'avais écrite ici.** J'avais posé que l'ivoire nous sauvait,
au motif que « personne qui génère une page d'accueil ne tombe sur de l'ivoire chaud ». C'est
faux, et la source qui le dit est celle d'Anthropic sur la conception d'interfaces : le premier
des trois clichés qu'elle nomme est **« un fond crème chaud, près de `#F4F1EA`, avec un display
serif très contrasté et un accent terracotta »**. Le crème de Micabo est `#F6F4ED`. C'est le même.

Ça ne change pas la couleur — la même source dit que lorsqu'une direction visuelle est déjà
arrêtée, elle gagne, et l'ivoire de Micabo n'est pas un choix libre que je dépenserais ici : c'est
une identité livrée, documentée et argumentée. Ça change deux choses :

- **le crème cesse d'être l'argument.** Il est neutre, et il devient un passif dès qu'on lui
  ajoute les deux autres marqueurs du cliché. Donc, règle explicite : **aucun display serif sur le
  site**, et aucun accent terracotta ou brique. Le grotesque et le vert de Micabo l'en sortent
  déjà, mais il ne faut pas les lâcher en route ;
- **la distinction doit venir d'un élément signature**, pas de la palette.

### La signature

Une seule chose dont le site doit se souvenir, et elle est déjà dans le produit : **une page, deux
états, la même empreinte.** Le polycopié brut et la fiche occupent le *même rectangle*, au pixel,
et c'est la barre de défilement qui fait passer de l'un à l'autre.

Ce n'est pas une trouvaille de site web, c'est l'observation que l'app a déjà faite pour son écran
de démonstration : « Les deux états occupent la même place, ce qui fait lire une transformation et
non deux illustrations. » Deux images côte à côte donnent une comparaison ; deux états au même
endroit donnent une transformation, et la transformation *est* le produit. C'est la thèse de
l'accroche, et tout le reste de la page doit rester calme autour d'elle.

La seconde signature ne se voit pas à l'écran : **le site s'imprime.** Une fiche sort en page A4
propre, avec ses objets, sans la navigation. Personne ne soigne son `@media print` sur une page
d'accueil générée — et les fiches se relisent sur papier la veille au soir.

`MicaboTheme.swift` se porte donc **tel quel** en variables CSS, valeur par valeur :

- fond ivoire `#F6F4ED` sur **tout le site**, y compris l'accroche. Pas de bandeau sombre ;
- surfaces blanches **sans bordure et sans ombre appuyée** : le contraste des deux fonds suffit,
  c'est déjà la règle de l'app ;
- un seul accent, le vert `#0B8A66`, et le vert vif `#16C08C` réservé aux **grandes** surfaces
  remplies. Rien d'autre n'est coloré, sauf les couleurs de retour d'information et les teintes
  de couverture des cours ;
- encre `#191714`, et `#2B2822` dès qu'un paragraphe dépasse dix lignes ;
- rayons 13 / 16 / 20 / 28 px, exactement ceux de `MicaboRadius` ;
- Hanken Grotesk en `next/font/local`, depuis les fichiers déjà dans `Micabo/Resources/` ;
- largeur de contenu ~1100 px, **et ~680 px pour une colonne de fiche**, parce que c'est le seul
  endroit du produit où l'on lit vraiment.

Reste le cas des **nombres**. SF Rounded n'existe pas sur le web, et « un grand nombre en arrondi
ressemble à un score » est un choix d'intention de l'app, pas un détail : c'est **Nunito** qui le
tient, variable, et uniquement sur les chiffres — jamais un mot. Voir
[Les décisions prises](#les-décisions-prises).

### Le mouvement : la fréquence décide, pas le goût

C'est la correction la plus utile que les ressources apportent, et elle vaut plus que n'importe
quelle courbe : **ce qui décide d'animer ou non, c'est le nombre de fois par jour qu'on le voit.**
Une animation vue une fois est un cadeau ; la même vue trois cents fois est un péage.

| Fréquence | Décision |
| --- | --- |
| **100+ fois par jour** — raccourci clavier, notation d'une carte | **aucune animation. Jamais.** |
| Des dizaines de fois — survol d'une rangée, changement d'onglet | réduire au strict minimum, ou supprimer |
| Occasionnel — feuille, panneau, message | animation standard |
| Rare ou une seule fois — accueil, démonstration, réussite | on a le droit d'enchanter |

Ce qui a une conséquence directe et contre-intuitive sur ce qui était prévu : **la session au
clavier ne s'animera pas.** Espace retourne la carte, 1 à 4 la notent, et ces deux gestes se font
des centaines de fois par soirée de révision — une carte qui pivote joliment à chaque appui
deviendrait, au bout de vingt cartes, la chose qui ralentit le travail. La carte se retourne
**instantanément**.

Et la contrepartie, qui est le même raisonnement dans l'autre sens : **les cartes de l'écran de
démonstration, elles, se retourneront au survol** comme demandé. Cet écran se voit une fois dans
une vie. C'est exactement là que le budget d'enchantement doit être dépensé.

D'où deux régimes, et il faut les tenir séparés dans le code :

| | `/` — la vitrine | `/app` — le produit |
| --- | --- | --- |
| Rôle | expliquer, une seule visite | servir, tous les jours |
| Durées | peuvent dépasser 300 ms | **sous 300 ms**, et le plus souvent sous 160 |
| Survol | une carte peut monter de 2 px, l'ombre s'approfondit | **l'ombre seule change.** Rien ne se déplace |
| Séquences | entrées échelonnées, défilement piloté | aucune |

Le survol, dans le détail, et **une seule chose par élément** :

| Élément | Ce qui change |
| --- | --- |
| Rangée de cours | le fond passe de transparent à blanc. Rien ne bouge, rien ne monte |
| Carte, tuile | **l'ombre** passe de `--shadow-border` à `--shadow-border-hover`. Pas de mise à l'échelle : un texte qui grossit se rend flou pendant sa propre transition |
| Bouton | s'assombrit, et son libellé ne se déplace pas d'un pixel |
| Lien | un filet de 1 px **se trace depuis la gauche**. C'est la seule fioriture du site, et c'est le survol qui a le plus l'air fait à la main |
| Vignette de la démonstration | le balayage de lecture repart, une fois |

Tout survol qui *bouge* est enfermé dans `@media (hover: hover) and (pointer: fine)` : sur un
écran tactile, un appui déclenche un faux survol, et l'élément reste dans son état de survol après
que le doigt est parti.

### Les jetons de mouvement

Ces valeurs se copient, elles ne s'approximent pas. Cinq cubic-bezier qui se ressemblent presque
sont un défaut en soi.

```css
--ease-out:     cubic-bezier(0.23, 1, 0.32, 1);     /* entrée, sortie — le défaut */
--ease-in-out:  cubic-bezier(0.77, 0, 0.175, 1);    /* déplacement à l'écran */
--ease-drawer:  cubic-bezier(0.32, 0.72, 0, 1);     /* panneau qui glisse */
```

- **`ease-in` sur une interface est toujours une faute** : il démarre lentement, donc il retarde
  exactement l'instant que l'utilisateur regarde.
- Budgets : appui 100–160 ms, infobulle 125–200, menu 150–250, feuille 200–500. La vitrine
  s'affranchit de ces bornes, le produit non.
- **Appui** : `transform: scale(0.97)` avec `transform 160ms ease-out`. Les deux références que
  j'ai lues se contredisent d'un centième — l'une dit 0,96, l'autre 0,97 — et les deux tiennent la
  fourchette 0,95–0,98. Je prends **0,97**, le plus retenu des deux, parce que le mouvement de
  Micabo est retenu partout ailleurs.
- **Jamais `scale(0)`** : rien n'apparaît de rien. Une entrée part de `scale(0.9–0.97)` avec
  `opacity: 0`.
- Un menu, une infobulle, un popover **s'ouvrent depuis leur déclencheur**, pas depuis leur
  centre : `transform-origin: var(--transform-origin)`, que Base UI fournit. Une feuille modale est
  l'exception — elle arrive au centre, et c'est juste.
- **Transitions CSS pour tout ce qui est réversible**, images-clés seulement pour une séquence qui
  ne joue qu'une fois : une transition se recible en cours de route, une image-clé repart de zéro.
- On n'anime que `transform` et `opacity`. **Jamais `transition: all`**, et les propriétés sont
  toujours nommées. `filter: blur()` reste sous 20 px, sinon Safari décroche.
- Échelonnement : 30 à 80 ms pour une liste, ~100 ms pour une entrée de héros au premier
  chargement. Jamais sur une interaction fréquente, et jamais bloquant.
- `prefers-reduced-motion` **réduit, il n'annule pas** : on garde ce qui aide à comprendre — les
  opacités, les couleurs — on retire les déplacements.

**Et « rien ne rebondit » reste la règle de la maison.** Les références recommandent un ressort
Apple à `bounce: 0.2` ; l'app a tranché l'inverse, écrit pourquoi, et s'est réservé trois
exceptions nommées. Une décision de conception documentée ne se rejuge pas au motif qu'un guide
générique conseille autre chose : `bounce` reste à **0**.

Le défilement, justement : la section de transformation est **liée à la barre de défilement**
(`animation-timeline: view()`) et non déclenchée une fois au croisement. La différence se sent —
une animation qu'on pilote appartient à la page, une animation qui part toute seule appartient à
un modèle de site. Là où ce n'est pas supporté, l'état final s'affiche, et c'est tout.

### Les composants : on prend le comportement, on jette la peau

Une couche sans style, et une seule : **Base UI**. Les primitives viennent de **coss.com/ui**, qui
en est l'habillage, et les pièces composées — celles qui coûtent des jours à écrire — de **ReUI**,
qui les publie précisément en variante Base UI en plus de la variante Radix. Un seul socle sans
style, donc pas deux jeux de primitives qui se marchent dessus.

Six pièces de ReUI répondent à un besoin déjà écrit dans ce document, et ce sont celles qui font
gagner le plus de temps :

| Pièce | Où elle sert |
| --- | --- |
| **Stepper** | Les neuf écrans du parcours, sa barre de progression, sa validation par étape |
| **Event Calendar** (mois/semaine/jour, glisser-déposer) | Les examens — l'iPhone a déjà le glisser-déposer sur son calendrier |
| **Calendar / Date Picker** | L'écran 5, la date d'examen |
| **Combobox** asynchrone | L'école, sur la RPC `search_institutions` |
| **Dropzone** | La zone de dépôt de l'accroche, et l'import |
| **Data Grid** | La correction de vingt cartes à la suite, ce que le téléphone ne peut pas faire |

Et **`Kbd`**, de coss, pour afficher les touches de la session.

**Le piège est dans le style, et il est sérieux.** ReUI est du shadcn/ui, et le look par défaut de
shadcn — palette zinc, `--radius` par défaut, une bordure sur chaque chose, l'anneau de focus avec
son `ring-offset` — **est lui-même l'un des clichés qu'on cherche à éviter**. Copier un composant
et laisser ses jetons donne un site qui ressemble à tous les sites shadcn. La discipline est donc
littérale : **on copie le comportement, on jette la peau.** Les variables de shadcn
(`--background`, `--foreground`, `--primary`, `--radius`) sont remappées sur les vraies valeurs de
`MicaboTheme`, et tout ce qui se bat avec la direction papier — les bordures partout, l'échelle
d'ombres par défaut — est retiré, pas atténué.

### Trois détails qui font qu'une interface « sonne juste »

**Les rayons doivent être concentriques, et ceux de Micabo ne le sont pas.** La règle est
`rayon extérieur = rayon intérieur + marge intérieure`, et c'est la première cause de cette
sensation qu'« il y a quelque chose qui ne va pas » sans qu'on sache dire quoi. Or les valeurs
d'iOS — tuile 13, bouton 16, bloc 20, feuille 28 — n'ont pas été choisies l'une pour l'autre : une
tuile de 13 dans un bloc de 20 avec 16 de marge voudrait un extérieur à 29. Sur le web, **les
rayons se calculent, ils ne se recopient pas** ; les quatre valeurs restent les repères, et
l'imbriqué se dérive. Au-delà de 24 px de marge, les deux surfaces sont indépendantes et chacune
prend le rayon qu'elle veut.

**Les ombres portent la profondeur, les bordures portent la structure.** Une bordure qui n'est là
que pour décoller une carte devient un `box-shadow` en trois couches — ce qui tombe bien, c'est
déjà la doctrine de l'app (« pas de bordure, et une ombre presque invisible juste pour décoller le
bloc »). Restent des bordures les filets qui séparent : `MicaboHairline` ne devient pas une ombre.
Et le contour d'une image est **du noir pur à 10 %**, jamais une teinte de la palette : un contour
teinté attrape la couleur du fond et se lit comme de la saleté sur le bord de l'image. Sur un fond
ivoire, c'est exactement le piège qu'on tendrait en prenant `stroke`.

**Une seule bibliothèque d'icônes, et son trait suit le poids du texte** — 1,5 px à côté d'un texte
régulier, 2 px à côté d'un demi-gras. iOS utilise SF Symbols, qui n'existe pas sur le web : je
prends **Phosphor**, et pas Lucide, pour une raison précise — Phosphor a une variante pleine, donc
elle sait faire « contour par défaut, plein pour l'état actif », qui est déjà la règle de la barre
d'onglets de l'app (« symbole plein sur l'onglet actif »). Une icône est un seul SVG en
`currentColor` qui prend ses états de la couleur, jamais deux fichiers.

### Ce qui fait qu'un composant est fini

Emprunté à la discipline des systèmes de composants : un composant n'est pas fini quand il
s'affiche, il est fini quand **tous ses états** existent — repos, survol, focus visible, actif,
désactivé, chargement, erreur, et **vide**. L'état vide est celui qu'on oublie et celui qu'un
étudiant voit en premier, le jour où il n'a encore rien importé ; l'app a déjà des écrans d'accueil
vides écrits pour ça, et ils sont le modèle.

Et les fondations passent avant les composants : les jetons — couleur, typographie, espacement,
rayons, ombres, mouvement — sont posés à l'étape 1, une fois, et rien plus tard ne redéfinit une
couleur en local.

### `thinking-orbs`, ce que c'est vraiment

Il faut être clair, parce que la bibliothèque proposée n'est pas ce que son nom laisse croire :
**`thinking-orbs` n'est pas un système de design.** Ce sont neuf indicateurs d'attente animés en
pointillés pour interfaces d'agents, en deux tailles seulement (64 px et 20 px), **strictement
monochromes** — donc incapables de porter le vert de Micabo — et rendus sur un canvas 2D. Elle
ne peut pas porter la forme d'une page d'accueil, et il ne faut pas le lui demander.

Là où elle est **exactement** ce qu'il faut :

- pendant qu'on extrait le texte d'un document déposé : `state="searching"` ;
- pendant que la fiche s'écrit : `state="composing"`. Le découpage des deux états correspond
  aux deux vraies phases du pipeline, ce qui est rare pour un indicateur d'attente ;
- sur l'explication d'un passage sélectionné : `state="solving"` ;
- en 20 px, à même la ligne « Micabo lit ton cours… ».

Elle expose aussi une variante SwiftUI, donc le même indicateur pourrait plus tard remplacer les
attentes courtes de l'app — le genre de détail partagé qui fait que deux produits se ressemblent
pour de bon.

Là où elle **ne va pas** : l'attente longue. `GenerationOverlay` montre la page en train de se
faire, et le README explique pourquoi l'écran d'avant a été retiré : il « faisait patienter
devant un travail qu'on ne voyait pas ». Mettre un orbe abstrait là où l'app montre la page qui
s'écrit contredirait sa propre décision. Donc : **les orbes pour les attentes courtes, la page
qui se construit pour la longue.**

## Ce qui a été retiré, et pourquoi

Deux mécanismes ont disparu de l'app connectée. Ils sont notés ici parce qu'ils reviendront à
l'esprit de quelqu'un qui relit le schéma et y trouve encore leurs colonnes.

### Le plafond quotidien

`profiles.daily_minutes`, `profiles.weekly_minutes` et `availability_exceptions` ne sont plus
lus. Le produit demandait combien de minutes par jour l'étudiant comptait donner, en déduisait
un nombre de cartes neuves autorisées, puis défendait ce chiffre contre lui.

Trois choses n'allaient pas.

- **Le budget est faux le lendemain.** Personne ne révise le même nombre de minutes deux jours
  de suite, et une réponse au jugé donnée une fois pour toutes pilotait ensuite tout le plan.
- **Le plafond retenait du travail au pire moment.** À trois jours d'un partiel, il refusait
  des cartes *de ce partiel* parce que le rythme du jour était atteint.
- **Le déficit poussait à mentir au réglage.** « Il te manque 12 min » se réglait en montant le
  curseur, pas en travaillant.

Ce qui reste est une conséquence et non une contrainte : le plan répartit les passages jusqu'au
jour J, et l'écran annonce le temps que ça prendra, converti au **débit mesuré** de cet étudiant.
Les colonnes restent en base : elles ne coûtent rien, l'iPhone les écrit encore, et les
supprimer casserait la synchronisation d'une version installée.

### L'auto-notation de l'examen blanc

Le blanc tirait N cartes et demandait à l'étudiant de se déclarer juste ou faux, une carte à la
fois, la réponse retournée juste après. Il mesurait la confiance en soi, toujours dans le sens
qui rassure - donc la seule mesure honnête du produit mentait.

C'est devenu **une copie** : le modèle écrit vingt questions sur le programme de l'épreuve (QCM,
vrai ou faux, mot caché), posées d'un coup, sans aucune réponse avant la remise. Les questions
fermées se corrigent à la comparaison, côté serveur : le socle du score est reproductible et ne
dépend d'aucun modèle.

**Le micro décide de la quatrième famille.** Si l'étudiant l'accorde, la copie contient aussi des
questions Feynman - « explique ce mécanisme comme à quelqu'un qui ne l'a jamais vu » - dictées et
corrigées par le modèle, qui dit à quel point la réponse est juste. C'est la seule question qu'on
ne peut pas deviner : un QCM se devine, un texte à trou se retrouve, une explication à voix haute
ne se bluffe pas. Sans micro, la copie garde ses vingt questions fermées, et le score reste
comparable d'une fois sur l'autre.

Deux fonctions Edge : `generate-mock` écrit la copie, `grade-mock` note les explications et rend
le débriefing. La migration `20260909160000_mock_paper.sql` ajoute `questions`, `grades`,
`debrief` et `with_audio` à `mock_sessions`.

## Le site connecté

Un seul domaine, et ce n'est pas un détail de goût : la page d'accueil et l'app doivent partager
le domaine pour que le cookie de session soit simple et que le référencement profite au produit.

Depuis la refonte parcours, l'app connectée a **les quatre onglets de l'iPhone**, dans le même
ordre, et une leçon est un chemin :

```
micabo.app/                         accueil, prix, questions, les articles
micabo.app/app                      Home — Mika, la question, la barre et ses cinq supports, Reprendre
micabo.app/app/lecons               Leçons — la liste, la recherche, les thèmes
micabo.app/app/lecons/<id>          le chemin d'une leçon : Intro · Notes × N · Checkpoints · Quiz final
micabo.app/app/lecons/<id>/etape/<étape>   une étape (notes:3, checkpoint:1, quiz, intro)
micabo.app/app/lecons/<id>/notes    toutes les Notes d'une traite, imprimables
micabo.app/app/lecons/<id>/quiz     le quiz de dix sur toute la leçon
micabo.app/app/lecons/<id>/flashcards      la révision des flashcards de la leçon
micabo.app/app/lecons/<id>/mika     Mika, la leçon jointe
micabo.app/app/examen               Examen — le prochain, J-12, les autres, l'examen blanc
micabo.app/app/profil               Profil — le compte, Pro, le classement, les amis, les réglages
micabo.app/app/profil/amis          les amis
micabo.app/auth/callback            l'échange du code OAuth
```

Les anciennes adresses (`/app/c/<id>`, `/app/reviser`, `/app/cours`, `/app/plan`, `/app/progres`,
`/app/importer`, `/app/paquets`, `/app/amis`, `/app/reglages`, `/app/examens`) **redirigent** :
un lien dans un mail ou un onglet épinglé ne meurt pas.

### Quatre destinations, celles de l'app

La barre latérale sur grand écran et la barre d'onglets sous `lg` disent **Home · Leçons ·
Examen · Profil**, avec les mêmes pictogrammes et les mêmes mots que `LessonI18nCatalogs.swift`.
Chaque page répond à une question, et une seule :

| Page | La question | Ce qui n'y est pas, et où c'est |
| --- | --- | --- |
| Home | qu'est-ce que je veux apprendre, et je le lance | la liste (Leçons), le verdict d'un examen (Examen) |
| Leçons | où j'en suis dans chacune | la création (Home) |
| Examen | lequel vient, dans combien de temps, et je m'entraîne | les leçons qu'il couvre, lisibles depuis leur chemin |
| Profil | qui je suis, ce que j'ai payé, où j'en suis dans la semaine | — |

Sous `lg`, l'en-tête de l'onglet s'efface dès qu'on entre dans une leçon : le chemin et chacune
de ses étapes portent leur propre barre (retour, titre, menu, Mika, ou la croix et la
progression), et deux barres l'une sur l'autre disaient deux fois la même chose.

### Le bureau, ce qui reste du site d'avant

Le clavier, l'impression, et le grand écran. **Espace** ou **Entrée** retourne une flashcard,
**1 · 2 · 3** la notent (Encore · Bien · Facile) ; dans un quiz, **1 à 4** choisissent, Espace
ou Entrée continue ; dans les Notes, **←** et **→** passent d'une page à l'autre ; chaque étape
du chemin est un vrai bouton, qui se prend au Tab et s'ouvre à Entrée. Les Notes d'une leçon
(`/app/lecons/<id>/notes`) s'impriment sans la charpente, le sommaire ni les boutons, les
définitions ouvertes (`beforeprint`), les titres jamais seuls en bas de page (`@media print`,
dans `globals.css`).

### Une seule façon de dessiner — *histoire*

Les six graphes de `components/app/charts/` (`MasteryBar`, `ExamTimeline`, `WeeklyLoad`,
`ActivityChart`, `ReadinessBar`, `MockTrend`) et leur palette `--chart-*` sont sortis avec les
pages Progrès et Examens qu'ils servaient. Ce qui se mesure aujourd'hui tient en trois chiffres
sur Home — minutes de révision, leçons terminées, flashcards apprises — calculés par
`homeStats` dans `@micabo/core`, les mêmes que sur l'iPhone.

### L'échelle typographique

**Nunito partout**, comme sur l'iPhone ; Hanken Grotesk et Inter sont sortis. Les crans vivent
dans `globals.css` et reprennent ceux de `MicaboTheme` : le titre d'un écran en 30 points
extra-gras, le corps des Notes en 17, les libellés en capitales espacées en 12. Un chiffre en
44 points gras n'est pas plus lisible qu'en 26 points extra-gras ; il est seulement plus bruyant.

Le vocabulaire est celui de `LessonI18nCatalogs.swift`, copié sur le site avec un test de parité
et **sans exception** : une *leçon*, ses *étapes*, un *checkpoint*, le *quiz final*, un *thème*,
ses *notes*, ses *flashcards*. Un bouton garde son nom du début à la fin d'un parcours.

## La pile, et où le code vit

```
/Micabo              iOS, inchangé
/supabase            partagé, inchangé
/web
  /app               Next.js 16, App Router, TypeScript, Tailwind 4
  /packages/core     le port TypeScript des règles pures
```

Un seul dépôt, et c'est **`packages/core` qui justifie le monorepo**. Il porte les fonctions
pures, sans entrée-sortie, portées du Swift :

| Module | Source Swift | Pourquoi il doit être partagé |
| --- | --- | --- |
| Schéma de fiche + balisage en ligne | `CourseSheet.swift`, `SheetMarkup.swift`, `_shared/sheet.ts` | Une fiche rendue différemment sur deux clients est une fiche qui a l'air cassée sur l'un des deux |
| SM-2 | `SM2Scheduler.swift` | **Deux copies de la formule vont diverger, et le jour où elles divergent une carte est révisée deux fois.** C'est le module le plus important du lot |
| `DailyLoad` | `DailyLoad.swift` | `max(2, round(minutes / 2))`. Le plafond de cartes neuves doit être le même des deux côtés |
| File d'étude | `StudyQueue.swift` | L'ordre d'une session |
| Planificateur d'examen | `ExamPlanner.swift`, `ExamDeadlines.swift` | Un plan recalculé différemment sur le web déplacerait les cartes de l'iPhone |
| Courbe de rétention | `RetentionCurve` | La page d'accueil s'en sert |

Le port se vérifie : `MicaboTests/SM2SchedulerTests.swift` porte déjà les valeurs attendues
exactes — un intervalle de 10 jours à facilité 2,5 donne 25 j en « Correct », 12 j en
« Difficile » à facilité 2,35, et 34,45 j en « Facile » à facilité 2,65. Les mêmes nombres
deviennent les tests du module TypeScript. **Un port sans ses tests ne vaut rien** : c'est du
code qu'on croit identique.

## L'authentification

Tout est déjà configuré côté fournisseurs. Apple, Google et le courriel répondent `true`
aujourd'hui.

Sur le web, on utilise **`@supabase/ssr`**, et pas la réécriture à la main de GoTrue qu'a faite
l'iPhone. Le choix de l'app était bon là-bas : quatre appels HTTP contre un gestionnaire de
paquets et une surface de mise à jour. Sur le web, ce qu'il faudrait réécrire n'est pas quatre
appels, c'est la mécanique de cookies, de rafraîchissement et de middleware — exactement ce pour
quoi la bibliothèque existe. PKCE, l'échange du code dans `app/auth/callback/route.ts`, et le
cookie posé là.

Trois choses à ajouter dans le tableau de bord, et rien d'autre :

1. **Authentication → URL Configuration → Redirect URLs**
   ```
   http://localhost:3000/auth/callback
   https://micabo.app/auth/callback
   https://*-adriens-projects-145ae26c.vercel.app/auth/callback
   ```
   Le joker ne couvre **qu'un segment**, et il est indispensable : chaque branche poussée reçoit
   son déploiement de prévisualisation, dont l'URL a la forme
   `micabo-<empreinte>-adriens-projects-145ae26c.vercel.app`. Sans cette ligne, se connecter sur
   une prévisualisation est impossible, et l'erreur ne parle pas de configuration.
2. **Site URL** → `https://micabo.app`. Attention à l'effet de bord noté dans
   [`oauth-setup.md`](oauth-setup.md) : c'est la destination par défaut des liens envoyés par
   courriel. Comme l'app ne se connecte que par Apple et Google, il n'y a rien à casser.
3. **Apple** : ajouter le domaine du site dans *Domains and Subdomains* et son URL de retour dans
   *Return URLs* du Service ID `com.micabo.app.service`. Rien à créer — c'est déjà le Service ID
   du web. Côté Google, **rien à changer** : Supabase reste l'intermédiaire, donc l'URI de
   redirection Google ne bouge pas.

Un point de vigilance propre au web : les appels PostgREST doivent porter le **jeton de
l'utilisateur**, jamais la clé anonyme. C'est déjà ce que fait `SupabaseDatabase` côté iOS, et
c'est ce qui fait fonctionner le cloisonnement.

## L'abonnement, et sa mise en commun

C'est la question la plus lourde du plan, et elle se règle en séparant deux choses qu'on
confond : **où passe l'argent**, et **qui détient le droit**.

### La contrainte

Apple exige que l'abonnement vendu **dans** l'app iOS passe par StoreKit, avec sa commission de
30 % la première année puis 15 %. Apple n'exige rien sur ce qui est vendu **sur votre site**. Le
site encaisse donc à 100 % moins ~2,9 % de Stripe. La marge du web est strictement meilleure, et
elle l'est beaucoup.

Mais quel que soit le chemin de l'argent : **un utilisateur, un droit, lisible par les deux
clients.** Sinon l'étudiant qui s'abonne sur le site voit le paywall sur son téléphone, et c'est
la panne la plus coûteuse qu'on puisse livrer.

### Ce qui est retenu

**RevenueCat comme source de vérité unique, avec deux rails d'achat derrière : StoreKit sur iOS,
Stripe sur le web, branchés sur le même projet RevenueCat.**

Pourquoi RevenueCat plutôt que « Stripe + les notifications serveur d'Apple, à la main » :

- à la main, il faut implémenter les *App Store Server Notifications V2* — vérification JWS,
  puis toute la machine à états : renouvellement, changement d'intention de renouvellement,
  période de grâce, relance de facturation, remboursement — **et** les webhooks Stripe, **et** la
  réconciliation des deux. C'est le code le plus propice aux bugs qu'on puisse écrire, ses bugs
  sont invisibles (un étudiant perd son accès en silence), et ce n'est pas le produit ;
- côté iOS, les portes existent maintenant mais **rien ne les commande depuis un serveur** :
  `ProAccess` lit un drapeau dans les réglages de l'appareil, et `PaywallPurchases` répond
  `unavailable`. Il reste donc tout l'encaissement à écrire, et **[`docs/revenuecat.md`](revenuecat.md)
  décrit déjà la procédure** — jusqu'au remplacement de `refresh()` par la lecture de
  l'entitlement `pro`. Cette note-là confirme la recommandation au lieu de la contredire : il n'y
  a rien à défaire, il y a le rail web à ajouter à côté du rail App Store ;
- le prix : gratuit sous 2 500 $ de revenu suivi par mois, puis ~1 %. Ce 1 % achète le fait de ne
  pas écrire la machine à états.

### Le mécanisme, concrètement

Ce qui fait qu'un droit multiplateforme marche ou ne marche pas, c'est **l'identité de
l'utilisateur au moment de l'achat**. Une seule règle, et elle ne souffre pas d'exception :

> `app_user_id` **est** l'`auth.users.id` de Supabase, sur les deux plateformes, toujours.

Jamais d'identifiant anonyme généré par le SDK qu'on aliaserait plus tard : l'aliasing d'achats
anonymes est l'endroit où vivent tous les bugs de droits multiplateformes.

Corollaire immédiat, et il faut le décider maintenant : **on ne peut pas vendre avant la
connexion.** L'ordre du parcours iOS est déjà bon — `signIn` puis `trialOffer` puis
`trialReminder` puis `paywall`. Cet ordre devient une contrainte, et il vaut aussi pour le web.

Ensuite :

1. Les deux clients s'identifient auprès de RevenueCat avec l'identifiant Supabase.
2. RevenueCat pointe un webhook sur une Edge Function `revenuecat-webhook`.
3. Cette fonction vérifie le secret partagé et écrit **une** ligne :

   ```sql
   create table if not exists public.entitlements (
     user_id     uuid primary key references auth.users on delete cascade,
     is_pro      boolean     not null default false,
     product_id  text,
     store       text,        -- 'app_store' | 'stripe' | 'promotional'
     period_type text,        -- 'trial' | 'intro' | 'normal'
     expires_at  timestamptz,
     will_renew  boolean     not null default false,
     updated_at  timestamptz not null default now()
   );
   ```

   Cloisonnement : l'utilisateur **lit** sa ligne, **personne** ne l'écrit — la fonction passe
   par la clé de service. C'est exactement la façon dont `directory` est déjà traitée dans ce
   schéma : écriture par le serveur, politique de lecture pour l'intéressé. Le style de la maison,
   donc ça se relira sans effort.
4. Les deux clients lisent le droit à **deux** endroits : le SDK RevenueCat (instantané, tient
   hors ligne, fait foi au moment de l'achat) et `entitlements` par PostgREST (marche sans SDK, et
   c'est ce que le serveur web rend). En cas de désaccord, **le plus généreux des deux gagne** le
   temps d'une session : enfermer dehors un étudiant qui paye est pire qu'une minute offerte.

### Les pièges, écrits d'avance

- **Le piège principal, et il est classique** : quelqu'un qui a acheté sur le web ouvre l'app, et
  StoreKit ne sait rien de son achat. Si le paywall iOS interroge `Product.currentEntitlement`, la
  réponse est « non » et on présente un paywall à quelqu'un qui a déjà payé. **Le paywall iOS doit
  être piloté par le droit, jamais par StoreKit.**
- **Le bouton « Gérer mon abonnement » doit lire `store`** : `app_store` ouvre la feuille de
  gestion d'Apple, `stripe` ouvre le portail de facturation. Un bouton qui ouvre le mauvais
  magasin donne un écran vide et un message au support.
- **L'app ne doit pas orienter vers le site pour payer** — les règles d'Apple sur le sujet
  dépendent de la région et l'autorisation de lien externe est une démarche à part. En pratique :
  aucune phrase du genre « moins cher sur notre site » dans l'app. Le site, lui, vend librement.
- **L'essai de 3 jours se prend deux fois.** Apple accorde son offre d'introduction une fois par
  identifiant Apple, Stripe une fois par client : quelqu'un de déterminé obtient deux essais. C'est
  acceptable, et ça ne vaut pas la peine d'être combattu.
- **Ne jamais faire confiance au client sur le droit.** Le plafond d'usage de l'IA
  (ci-dessous) se vérifie côté serveur, sur la table, pas sur ce que le navigateur affirme.

## Ce qu'il faut réparer avant d'ouvrir le site

Ce point n'est pas négociable et il est indépendant du design.

Aujourd'hui, les quatre Edge Functions répondent à `Access-Control-Allow-Origin: *`, acceptent la
**clé anonyme** comme autorisation, n'ont **aucun** plafond ni comptage, et dépensent de l'argent
fal.ai à chaque appel. La clé anonyme est dans le dépôt, et elle sera dans le paquet JavaScript
du site.

Sur iPhone c'est à peu près tenable : il faut extraire la clé d'un IPA, et il n'y a pas de chemin
navigateur. **Sur le web, une clé dans le paquet plus `*` en CORS plus aucun plafond, c'est une
facture que n'importe qui fait monter depuis une console de navigateur**, et le premier à s'en
apercevoir sera celui qui paye fal.

Donc, avant l'ouverture :

1. **Exiger le jeton de l'utilisateur** — pas la clé anonyme — sur `generate-course`,
   `generate-flashcards` et `explain-selection`. Lire `sub` dans le jeton, et compter.
2. **Compter**, dans une table `ai_usage (user_id, day, function, count)`, avec un plafond par
   jour. C'est **là** que vit la distinction gratuit / Pro : « cours et cartes illimités » est
   déjà la première promesse du paywall, et elle n'est tenue nulle part.
3. **Resserrer le CORS** sur les origines connues plutôt que `*`.
4. `youtube-transcript` reste bon marché mais passe aussi derrière un jeton : en l'état c'est un
   proxy ouvert qui va chercher n'importe quelle URL.
5. **Côté iOS**, `SupabaseFunctions` envoie la clé anonyme et doit envoyer
   `AuthController.validAccessToken()`. Petit changement, mais il veut dire que **l'ouverture du
   site touche l'app** — et donc une soumission App Store. Les fonctions accepteront les deux
   pendant une version, sinon les app déjà installées cassent.

L'autre voie serait de relayer les appels IA par des routes Next.js, en gardant la clé fal côté
Vercel. Ça règle le web et **pas** l'iPhone, et ça coupe le chemin de l'IA en deux. Mieux vaut le
réparer une fois, dans l'Edge Function.

## La première fiche sans compte

C'est la plus grosse question de produit du site, et elle se décide avant le code.

turbo.ai laisse essayer avant de se connecter. Le parcours iOS demande au contraire le compte
après dix-sept écrans de démonstration, et c'est juste **là-bas** : quelqu'un qui a installé une
app s'est engagé. Un visiteur qui arrive d'une recherche ne s'est engagé à rien.

Proposition : **une fiche gratuite sans compte.** On dépose un PDF dans l'accroche, on regarde
la fiche s'écrire — la vraie, par la vraie Edge Function — on la lit. Ensuite, la garder, ou en
tirer des cartes, demande de se connecter, et la fiche est rattachée au compte à ce moment-là.
Supabase sait ouvrir une session anonyme (`anonymous_users` est à `false` aujourd'hui, il faudrait
l'allumer) : ça donne une vraie ligne dans `auth.users`, donc un vrai UUID, donc **le
cloisonnement continue de marcher sans une ligne de SQL en plus**, et le rattachement n'est qu'une
liaison d'identité.

Ça coûte un appel fal par visiteur, et c'est exactement pourquoi la section précédente doit être
faite d'abord : un appel par visiteur et par jour, plafond dur, et une limite de taille sur le
dépôt.

## Déployer sur Vercel

Le projet existe déjà (`adriens-projects-145ae26c/micabo`). Les étapes, dans l'ordre :

1. **Settings → Build & Development**
   - Framework Preset : **Next.js**
   - **Root Directory : `web`** ← sans ça, la compilation part de la racine du dépôt et échoue sur
     le projet Xcode. C'est le seul réglage qui casse tout si on l'oublie.
   - Laisser Vercel déduire le gestionnaire de paquets en déclarant `"packageManager": "pnpm@10"`
     dans le `package.json`, plutôt que de figer une commande d'installation.
2. **Settings → Git** : le dépôt GitHub, branche de production `main`. Toute autre branche reçoit
   son URL de prévisualisation — d'où le joker dans les Redirect URLs de Supabase.
3. **Settings → Environment Variables**, pour les trois environnements (Production, Preview,
   Development) :

   ```
   NEXT_PUBLIC_SUPABASE_URL       = https://khuzodsrznanzhwlbjbx.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY  = (celle de AppConfig.swift)
   NEXT_PUBLIC_SITE_URL           = https://micabo.app
   SUPABASE_SERVICE_ROLE_KEY      = (serveur uniquement)
   STRIPE_SECRET_KEY              = (serveur uniquement)
   STRIPE_WEBHOOK_SECRET          = (serveur uniquement)
   REVENUECAT_WEBHOOK_SECRET      = (serveur uniquement)
   REVENUECAT_SECRET_KEY          = (serveur uniquement, facultatif : clé secrète v1 sk_…)
   APP_STORE_REVIEW_PASSWORD      = (serveur uniquement : le mot de passe du compte review@apple.com)
   ```

   `APP_STORE_REVIEW_PASSWORD` sert à `lib/actions/app-store-review.ts` : le relecteur d'Apple
   tape `review@apple.com` dans « Recevoir un lien », et une action serveur ouvre la session avec
   ce mot de passe - il ne part jamais dans le navigateur. **Absente, le chemin de relecture est
   fermé** (le relecteur lit « compte de démonstration indisponible ») : c'est voulu, un compte
   partagé ne s'ouvre pas par défaut. Seule l'adresse exacte des notes ouvre la session ; une autre
   adresse en `@apple.com` ne reçoit pas de lien (il rebondirait) et n'ouvre rien. Le mot de passe
   a été dans le paquet JavaScript du site jusqu'en octobre 2026 : **il faut le changer** dans
   Supabase (Authentication → Users) avant de poser la variable. Attention, l'app iPhone le porte
   encore en dur (`Micabo/Services/Auth/AppStoreReview.swift`) : le changer sans la mettre à jour
   ferme la relecture côté iOS. Les deux doivent bouger ensemble.

   `REVENUECAT_SECRET_KEY` sert à `lib/data/revenuecat.ts` : quand `entitlements` ne dit pas Pro
   (webhook perdu), le site relit l'abonné chez RevenueCat, une fois par requête, 1,5 s au plus,
   avec un cache de cinq minutes par compte. Sans elle, la relecture utilise la clé publique iOS
   (`REVENUECAT_PUBLIC_KEY`, sinon celle de l'app), comme les fonctions Edge ;
   `REVENUECAT_WEB_FALLBACK=off` la coupe.

   **La clé de service ne porte jamais le préfixe `NEXT_PUBLIC_`** et ne se lit que dans une route
   serveur. Un préfixe `NEXT_PUBLIC_` sur cette clé publie un accès total à la base dans le
   paquet JavaScript.
4. **Settings → Domains** : `micabo.app` et `www.micabo.app` (redirection de `www` vers l'apex). Si
   le domaine est acheté ailleurs, soit on déplace les serveurs de noms chez Vercel, soit on pose
   les enregistrements A/CNAME qu'il affiche. Ensuite **et seulement ensuite**, mettre à jour la
   Site URL et les Redirect URLs de Supabase, puis les domaines du Service ID Apple.
5. **`web/vercel.json`** : uniquement pour les redirections et les en-têtes de sécurité
   (`Strict-Transport-Security`, `X-Content-Type-Options`, et une `Content-Security-Policy` une
   fois la liste des tiers arrêtée).
6. **Ne pas indexer les prévisualisations** : un `robots.ts` qui renvoie `noindex` dès que
   `process.env.VERCEL_ENV !== 'production'`. Sinon Google indexe une prévisualisation et la
   présente à la place du site.

### Ce que l'accès Vercel permet, et ce qu'il ne permet pas

Le MCP Vercel est branché, et il vaut la peine d'écrire précisément ses limites, parce que deux
d'entre elles décident de la façon dont le projet est câblé.

| Je peux | Je ne peux pas |
| --- | --- |
| Lire les projets, les déploiements, **les journaux de compilation et d'exécution** | Poser une **variable d'environnement** |
| **Créer** un projet lié au dépôt **avec son `rootDirectory`** | Changer le `rootDirectory`, le framework ou les commandes d'un projet **déjà créé** |
| Déployer, mettre en pause, régler la protection de déploiement | **Rattacher un domaine** à un projet, ou toucher au DNS |
| Vérifier la disponibilité d'un domaine, son prix, et **l'acheter** | |

Deux conséquences, et la première est heureuse :

**Le site n'aura besoin d'aucune variable d'environnement avant l'étape 5.** L'URL Supabase et la
clé publiable sont publiques par nature et sont **déjà écrites en clair dans le dépôt**
(`AppConfig.swift`) : le web fait pareil, une valeur par défaut dans `web/lib/config.ts`, que
`process.env.NEXT_PUBLIC_*` remplace si elle existe. C'est exactement le motif de l'app, et ça
veut dire qu'un déploiement compile et tourne sans que personne n'ait rien collé dans un tableau
de bord. Seuls les secrets **serveur** — clé de service, Stripe, webhook RevenueCat — sont de
vraies variables, et ils n'arrivent qu'à l'étape 5.

**Le `rootDirectory` d'un projet déjà créé ne se pose pas par l'API.** Un déploiement fichier
peut compiler Next.js depuis `web/` pour *ce* déploiement-là ; le git qui suit ignore le
réglage et republie l'arbre iOS en ~180 ms — vert, et ce n'est pas le site. D'où les
liens symboliques à la racine (`app`, `package.json`, `next.config.ts`, …) : ils pointent
vers `web/`, Vercel détecte Next.js sans second projet et sans clic dans le tableau de
bord. Le travail local reste `cd web`. Si vous posez un jour Root Directory = `web` à la
main, les liens ne gênent pas.

Le domaine, enfin : `micabo.app` est **libre, à 9,99 $ pour un an** ; `micabo.com` est pris ;
`micabo.io` et `micabo.co` sont à ~30 $. Je peux l'acheter depuis ici, sur devis puis
confirmation explicite — mais **je ne peux pas le rattacher au projet**, donc l'achat ne sert à
rien avant que vous fassiez ce clic-là. Autant l'acheter vous-même dans le même passage.

## Ce que le site casse côté iOS

Trois dettes que le site va révéler, et qu'il vaut mieux traiter dans **la même version** que le
passage des Edge Functions au jeton utilisateur :

| Dette | Effet sur le web | Ce qu'il faut |
| --- | --- | --- |
| `exams` et `review_logs` sont montés mais **jamais redescendus** | Un examen créé sur le site n'apparaît jamais sur l'iPhone | Ajouter les deux descentes dans `CloudSync`, avec leur filtre `user_id` |
| `Exam.scheduleBackup` est local | Le web ne peut pas **dé-planifier** un examen planifié sur l'iPhone : la sauvegarde des dates d'avant n'existe que là-bas | Une colonne `schedule_backup jsonb` sur `exams` |
| Images d'occlusion, audio, couvertures ne montent pas | Ces cartes s'affichent sans leur image | Un seau de stockage, plus tard. En attendant, une ligne honnête dans l'interface |

Et la leçon déjà écrite dans le README s'applique mot pour mot au client web : **une requête qui
compte sur le cloisonnement pour ne pas ramasser les lignes des autres est une requête qu'une
politique ajoutée un jour recasse.** Chaque descente du web porte son filtre `user_id`, y compris
celles dont la table n'a qu'une seule politique.

## Le parcours d'accueil du web

**Ce n'est pas la page d'accueil, et ce n'est pas celui de l'iPhone.** La landing (`/`) est la
vitrine : elle montre, elle ne pose aucune question. « Commencer » ouvre le parcours, **un écran à
la fois**. Huit écrans contre vingt-deux, et le compte est le premier : sur le web on n'a pas
dix-sept écrans pour donner une raison d'en créer un, et on ne vend jamais avant la connexion.

| # | Écran | Contenu |
| --- | --- | --- |
| 1 | **Le compte** | « Crée ton compte. » Apple, Google, courriel. Mention des CGU et de la politique de confidentialité. `/commencer` redirige ici. |
| 2 | **Le pays** | « Tu étudies dans quel pays ? » / « Pour te proposer le bon système scolaire. » Le pays détecté **en premier et déjà en évidence**, drapeau compris, puis les plus fréquents |
| 3 | **Le niveau** | « Qu'est-ce qui te décrit le mieux ? » Les réponses sont **celles du pays choisi** (`EducationStage`) |
| 4 | **Les matières** | L'écran du mobile, adapté au web : les sept familles de `SubjectCatalog`, un emoji par matière, sans tuile |
| 5 | **La date d'examen** | « C'est quand, ton prochain examen ? » / « Micabo te créera un parcours adapté à ton examen, pour que tu arrives plus prêt que jamais. » Un calendrier posé directement, les mois défilent, **il est toujours calé sur aujourd'hui**. Au-dessus, le raccourci « Je sais pas encore ». Dès qu'une date est prise, le bouton **« Réussir cet examen »** apparaît et brille ; au clic, « Il te reste X jours. On va bien s'organiser. » s'écrit **mot par mot**, puis « Voir comment ça marche » |
| 6 | **La démonstration** | Les trois étapes du mobile, mêmes animations, adaptées au web. Et une chose que le mobile ne peut pas faire : sur la troisième, **les cartes se retournent au survol de la souris** |
| 7 | **L'école** | « Tu étudies dans quelle école ? », le même autocomplete hybride qu'iOS — catalogue embarqué puis la RPC `search_institutions` — et le même « Passer » |
| 8 | **Le paywall** | « Ne rate pas l'occasion de devenir le meilleur de ta classe » / « Débloque tout Micabo et arrive préparé. » Les avantages en tableau, une ligne par point. Deux formules, l'annuelle en avant avec son économie et son prix ramené au mois. **Une croix pour fermer, visible tout de suite.** En bas, les liens légaux. **Vide pour l'instant** — il se remplit à l'étape 5 |

L'habillage, dès le premier écran : une barre de progression, un bouton retour (vers la landing
depuis le compte), et le bouton principal en bas **gris tant qu'on n'a pas répondu**.

Le bouton retour est une **divergence assumée** avec l'iPhone, où le parcours est « strictement
linéaire, ni retour arrière ni balayage ». Un navigateur a une flèche retour de toute façon : ne
pas la servir ne rend pas le parcours linéaire, ça le rend cassé.

### Ce que le parcours écrit

Les écrans 2, 3, 4 et 7 remplissent `profiles` — `country_code`, `study_level`, `subjects`,
`institution_id`, `institution_name`, `onboarding_completed_at` — dans les mêmes colonnes que
l'iPhone. Un étudiant qui commence sur le web arrive donc **déjà configuré** sur son téléphone, et
l'app doit sauter son propre parcours : `onboarding_completed_at` non nul, redescendu par
`CloudSync`, en est le signal.

L'écran 5 est le seul qui écrit ailleurs : il **crée une ligne dans `exams`**. C'est une bonne
nouvelle pour le produit et une contrainte technique immédiate — `CloudSync` monte `exams` mais ne
les redescend **jamais**. En l'état, un étudiant qui donne sa date d'examen sur le web ouvre son
téléphone et n'y trouve aucun examen. **La descente d'`exams` passe donc de dette à chemin
critique.**

### Cinq trous dans la spec, et ce que je propose

1. **`dailyMinutes` n'est demandé nulle part**, et c'est lui qui commande le plafond de cartes
   neuves (`max(2, round(minutes / 2))`). Je **n'ajoute pas d'écran** : la date d'examen est une
   bien meilleure question que « combien de minutes par jour », et l'ajouter casserait le rythme du
   tunnel. On garde le défaut de 15 minutes, soit 8 cartes neuves par jour, corrigeable dans les
   réglages — c'est déjà le défaut de l'app.
2. **« Économise 60 % » ne se calcule pas, et l'app a déjà réglé ça.** Le nombre était faux, et
   il l'est resté après le changement de prix — c'est 86 % aux prix du catalogue. Mais la bonne
   correction n'est pas d'écrire le bon nombre : `PaywallCatalog.savingsPercent` le **calcule**
   depuis les deux prix, pour la raison que son commentaire donne — « une remise annoncée à côté
   de deux prix qui la contredisent est le genre de détail qu'on ne remarque qu'une fois en
   production ». Le site fait pareil, et l'écran 8 n'écrira aucun pourcentage à la main. Voir
   [Les offres](#les-offres-et-léconomie-annoncée).
3. **La connexion par courriel ne marchera pas en production**, et pas à cause du site : le projet
   répond `mailer_autoconfirm: false`, donc l'adresse doit être confirmée avant la première
   connexion — ce qui contredit « crée ton compte en 10 secondes » — et l'envoyeur de démonstration
   de Supabase est plafonné à quelques courriels par heure. Il faut brancher un vrai envoyeur
   (Resend, Postmark, SES) dans *Project Settings → Authentication → SMTP*. En attendant, Apple et
   Google sont en premier et le courriel est en troisième position, où son échec ne bloque personne.
   Ce point n'est plus seulement une limite de débit : les rebonds de septembre ont failli fermer
   l'envoi, et [Le courriel](courriel.md) raconte ce qui s'est passé et ce qui reste à brancher.
4. **« Restaurer mes achats » est une notion iOS.** Sur le web, avec Stripe, il n'y a rien à
   restaurer : ce qu'il faut à cette place, c'est « J'ai déjà un abonnement », qui mène à la
   connexion. Le libellé iOS reste sur iOS.
5. Les objectifs et le rapport à l'oubli du tunnel iOS **ne sont pas repris**, et c'est sans
   conséquence : `learning_goals` ne sert à rien dans la rédaction d'une fiche aujourd'hui. La
   colonne reste vide pour un compte né sur le web.

## Le verrou du gratuit

C'est l'app qui fait foi, et le site s'y aligne au chiffre près — un gratuit plus large sur le
web et plus étroit sur le téléphone serait le même produit qui dit deux choses. Depuis la
refonte parcours, le gratuit n'est plus une fiche floutée aux sept dixièmes ni quatre cartes
par session : c'est **une leçon**.

| | Gratuit | Pro |
| --- | --- | --- |
| **Leçons** | **une**, à vie, depuis un sujet tapé ou un texte collé | sans limite |
| **PDF, Word, photo, audio, YouTube** | Pro, dès la première | ouverts |
| **Mika** | **une** question, dans une leçon | sans limite |
| **Questions d'entraînement** | **un** lot | sans limite |
| **Examen blanc** | **un** | sans limite |

Les nombres vivent dans `FREE_LESSON_TIER` (`packages/core/src/entitlement.ts`) et dans
`lesson/allowance.ts`, et `freemium-parity.test.ts` les compare au Swift. **La porte est tenue
par le serveur** — `begin_lesson`, `begin_extra`, `mika-chat` refusent de leur côté — et
seulement *annoncée* par le site : le refus tombe sur l'envoi d'une leçon, sur la question à
Mika ou sur la demande d'un supplément, **jamais au milieu d'un chemin**. Une leçon commencée se
finit.

Le paywall s'ouvre avec la raison du refus (`requestPaywall("send" | "mika" | "extra" |
"upgrade")`, `app.paywall.reason.*`), et il garde sa croix : un mur sans sortie fait fermer
l'onglet, et on perd alors la session *et* la vente. L'offre cadeau reste.

### Ce que le site en fait

`lib/paywall.ts` lève l'événement, `PaywallHost` l'affiche, et `isPro` vient d'`entitlements`,
écrite par le webhook RevenueCat ou par Stripe — le mécanisme de la section précédente n'a pas
bougé. Les anciens `FREE_TIER` et `WEB_FREE_TIER` restent dans `entitlement.ts`, marqués
dépréciés, parce que `freemium-parity.test.ts` les compare encore au Swift de l'ancien
`ProAccess` ; ils ne gardent plus aucune porte.

## Les offres, et l'économie annoncée

Les prix ont bougé avec la PR #37, et la forme de l'offre aussi : ce n'est plus un mensuel mais
un **hebdomadaire**.

| Offre | Prix | Sur douze mois | Essai |
| --- | --- | --- | --- |
| Annuel — recommandé | **69,99 €** | 69,99 € | 3 jours |
| Hebdomadaire | **7,99 €** | 415,48 € | aucun |
| Annuel discount — hors paywall | **39,99 €** | 39,99 € | aucun |

Ce qui règle le trou n° 2 de la spec, mais pas dans le sens prévu : **l'app calcule son
pourcentage d'économie au lieu de l'écrire**, et aux prix du catalogue l'annuel économise
**83 %**, pas 60. Le commentaire de `PaywallCatalog.savingsPercent` dit exactement pourquoi :
« une remise annoncée à côté de deux prix qui la contredisent est le genre de détail qu'on ne
remarque qu'une fois en production ».

Le site fait donc pareil : `packages/core/src/pricing.ts` porte les deux offres et calcule. **Le
paywall du parcours d'accueil n'écrira aucun pourcentage à la main**, et « Économise 60 % » de la
spec devient « Économise {calcul} % ».

Deux conséquences de forme sur l'écran 8 : le « prix ramené au mois » ne vaut que pour l'annuel
— 5,83 € / mois — et l'hebdomadaire porte « facturé chaque semaine », parce qu'il n'y a pas de
mois à ramener. L'essai de **trois jours** ne porte que sur l'annuel.

## Le plan, en cinq étapes

*Les cinq étapes sont faites. Ce qu'elles ont livré a ensuite été refondu en dix lots
(octobre 2026, [`refonte-web.md`](refonte-web.md)) ; les comptes rendus ci-dessous décrivent le
site entre les deux.*

| Étape | Contenu | Ce qui est vrai à la fin |
| --- | --- | --- |
| **1. Les fondations** | Monorepo `web/`, projet Vercel avec `rootDirectory`, port de `MicaboTheme` en CSS, client Supabase avec ses valeurs par défaut committées, Redirect URLs. Et **`packages/core` avec ses tests** : schéma de fiche, balisage en ligne, SM-2, `DailyLoad`, file d'étude, `ExamPlanner`, `RetentionCurve` | Un déploiement vert, et les nombres de `SM2SchedulerTests` vérifiés en TypeScript |
| **2. La page d'accueil** | Les neuf sections, les vrais composants, le vrai document de démonstration, les règles de survol, la feuille d'impression, `thinking-orbs` là où elle sert | Le site public existe et se lit |
| **3. Le parcours d'accueil** | Les neuf écrans ci-dessus, la barre de progression, le retour, le bouton gris. Écriture dans `profiles`, création de la ligne `exams`, paywall vide | On crée un compte sur le web et on en sort configuré |
| **4. L'app web** | Cours, fiche, cartes, **session au clavier**, examens, import (dépôt, collage, YouTube). Et d'abord la réparation : jeton utilisateur sur les Edge Functions, `ai_usage`, CORS resserré | Le web est un produit qu'on utilise |
| **5. L'argent, et l'accord des deux clients** | `entitlements`, webhook RevenueCat, Stripe Checkout, **le verrou armé**. Côté iOS : RevenueCat, le jeton sur les Edge Functions, et les descentes d'`exams` et de `review_logs` | Le web encaisse, et l'iPhone est d'accord avec lui |

**La réparation de l'étape 4 bloque l'import**, et pas l'inverse : on ne livre pas un point
d'entrée d'IA appelable depuis un navigateur, sans jeton et sans plafond. Et l'étape 5 est la seule
qui **touche l'app iOS**, donc la seule qui demande une soumission App Store.

### Où en est l'étape 1

Faite, à un clic près. Le monorepo est dans [`web/`](../web/README.md), les jetons sont dans
`app/globals.css`, et `packages/core` porte **104 tests** — dont ceux de `SM2SchedulerTests`,
`FreemiumTests` et `PaywallTests` repris nombre pour nombre.

Le port sur le code plutôt que sur un résumé a rattrapé trois choses, et c'est sa justification :

- **l'arrondi de `DailyLoad` va au plus loin de zéro**, donc 25 minutes donnent 13 cartes neuves
  et non 12. Sur un an, c'est une carte par jour de moins ;
- **un `**` non fermé n'est pas laissé littéral** par `SheetMarkup` : la première astérisque
  ouvre une italique que la seconde ferme, et les deux marques disparaissent. Le port reproduit
  le comportement plutôt que de le corriger — une fiche rendue autrement sur le web serait une
  fiche différente. Le jour où ça se corrige, ça se corrige des deux côtés ;
- **le gratuit et les prix avaient changé** sous mes pieds, ce qui est le sujet des deux sections
  plus haut.

Ce qui reste ouvert à la fin de l'étape : la page à la racine est **la référence des fondations,
pas la page d'accueil** — elle affiche les jetons et calcule tous ses nombres avec
`packages/core`, ce qui en fait aussi une vérification de bout en bout. Et le site n'est pas
indexable, parce qu'il n'y a rien à trouver encore.

### Où en est l'étape 2

Faite. La page d'accueil existe, sous `/` ; la référence des fondations est passée sous
`/fondations`.

**La signature fonctionne, et c'est ce qui a demandé le plus de reprises.** Le polycopié brut et
la fiche occupent le même rectangle, qui reste immobile pendant qu'on défile : le balayage de
lecture descend sur la page brute, puis la fiche s'écrit par-dessus, bloc après bloc. Deux
défauts ont dû être corrigés avant que ça tienne, et le premier était une erreur de conception de
ma part :

- **c'est la fiche qui doit dimensionner le rectangle, pas la page brute.** La première version
  faisait l'inverse — page brute en flux, fiche en `absolute inset-0` — et la fiche, bien plus
  haute que les cinq lignes qui la portaient, se faisait rogner aux deux tiers. Le rectangle était
  bien unique, et c'était le mauvais ;
- **le balayage se déplace en pixels, pas en pourcentage.** Un pourcentage de `translateY` se
  compte sur la hauteur de *l'élément déplacé* — la bande — et non sur celle de la page : le
  balayage ne parcourait qu'un quart du chemin.

Trois décisions d'honnêteté, parce qu'une page d'accueil qui promet ce qui n'existe pas coûte plus
cher que celle qui l'admet :

| Ce qui manque | Pourquoi, et ce qui est à la place |
| --- | --- |
| **La zone de dépôt de l'accroche** | Elle ne peut pas encore mener quelque part : la génération demande le jeton utilisateur et le plafond d'usage, qui sont à l'étape 4. Une zone qui accepte un document et ne le lit pas est exactement le faux appel à l'action que ce site s'interdit. Elle arrivera avec le parcours d'accueil, qui est ce qu'il y a derrière |
| **Le badge App Store** | L'app n'est pas publiée. Un badge qui ne mène nulle part est un mensonge ; le pied de page dit « l'app iOS arrive » |
| **Le bouton d'abonnement** | Il n'y a pas d'encaissement avant l'étape 5. Les prix sont écrits — une grille qui cache son prix se lit comme un tunnel de vente — et il n'y a pas de bouton |

À la place, **l'appel à l'action est une liste d'attente, et elle écrit vraiment en base.** Une
table `waitlist`, insertion anonyme et **aucune politique de lecture** : une politique de lecture
même restreinte exposerait la liste des adresses de tous les inscrits à n'importe quel visiteur.
La forme de l'adresse est vérifiée dans la politique et pas seulement dans le formulaire, parce
qu'une validation côté client se contourne avec une console. Les quatre comportements ont été
vérifiés contre le vrai projet : insertion acceptée, doublon refusé sur la casse, adresse malformée
refusée par la politique, et lecture anonyme qui ne rend rien.

Au passage, le conseiller de sécurité de Supabase signalait une erreur qui n'a rien à voir avec le
site : **`_seed_buf`**, le brouillon laissé par l'import de l'annuaire des établissements, était
exposé sans cloisonnement — un point d'écriture ouvert à tout le monde, sur la facture du projet.
Le cloisonnement y est activé sans aucune politique, ce qui la rend inerte depuis l'API tout en la
laissant utilisable par la clé de service.

Et `thinking-orbs` sert enfin là où elle doit : en 20 px, à même la ligne du bouton, pendant qu'on
parle au serveur. Monochrome, donc elle ne se bat pas avec le vert.

**Ce qui a été vérifié à l'écran**, plutôt que déduit du code : le rectangle reste immobile et la
fiche n'est plus rognée, les cartes se retournent au survol, à l'appui **et au clavier** — le
survol seul ne pouvait pas suffire, une réponse qu'on n'atteint qu'à la souris est une réponse
inaccessible — et la page tient à 400 px de large sans débordement horizontal.

### Où en est l'étape 3

Faite. Les écrans existent sous `/commencer/…`, chacun à sa propre URL — donc le retour du
navigateur marche sans qu'on ait rien à écrire. « Commencer » depuis la landing ouvre le compte,
puis les questions s'enchaînent un écran à la fois.

**Les données du parcours sont dans le noyau**, pas dans les écrans : les treize pays, leurs
paliers, les sept familles de matières et la table d'emojis, avec leurs invariants portés depuis
`OnboardingFlowTests`. Le noyau passe de 104 à **126 tests**.

Deux choses valent d'être signalées.

**Le port a trouvé un bug dans l'app.** La table d'emojis contient le mot-clé `grammaire`, et le
test iOS `testEachLivingLanguageCarriesItsFlag` attend que « Thème grammatical » soit reconnu comme
une matière de langue. Or « grammatical » ne contient pas « grammaire » : **ce test échoue sur
`main`**, et l'exemple que le commentaire de la table donne depuis le début retombait sur le livre
générique. Le radical est passé à `grammat` des deux côtés — c'est la seule fois où ce chantier
touche l'app hors de l'étape 5, et c'est une correction d'un mot.

**Les réponses s'accumulent sur l'appareil et se déversent à la fin.** C'est le motif de
`OnboardingPreferences`, et il vaut ici pour une raison de plus : écrire dans `profiles` à chaque
réponse voudrait dire une session à chaque écran, et un jeton qui expire au cinquième perdrait les
quatre premiers. Le parcours reste donc traversable **sans compte** — ce qui est aussi la seule
raison pour laquelle il a pu être vérifié, la connexion par fournisseur ne pouvant pas aboutir ici.

Ce qui est écrit en base, quand il y a une session : `country_code`, `study_level`, `subjects`,
`institution_id`, `institution_name`, `onboarding_completed_at` — **les mêmes colonnes que
l'iPhone** — et une ligne dans `exams`. Cette ligne part avec `is_planned` à faux, et c'est
délibéré : planifier veut dire déplacer les échéances de tout un jeu de cartes, et il n'y a pas
encore une seule carte. Un plan posé sur rien n'est pas un plan.

Deux défauts trouvés en regardant l'écran, et le second est le plus instructif :

- **« Je sais pas encore » était introuvable.** Il était là où l'iPhone le met — en gris de treize
  points dans le coin du sur-titre — et une relecture attentive de l'écran ne l'a pas trouvé. Sur
  un téléphone ce coin est près du contenu ; sur une colonne de 560 px au milieu d'un grand écran,
  il est loin du calendrier. Et ce n'est pas une échappatoire de confort : pour tous ceux qui n'ont
  pas encore de date, c'est **la** réponse, et une réponse qu'on ne trouve pas se paye en dates
  choisies au hasard. Elle est maintenant posée juste au-dessus du calendrier.
- **L'animation mot à mot ne tournait pas**, et la cause était dans mon code : la branche
  `prefers-reduced-motion` **sautait** le dévoilement au lieu de l'accélérer. C'était mal raisonné —
  ce réglage protège du mouvement, et un mot qui change de couleur et de graisse ne se déplace pas
  d'un pixel. La règle est de réduire, pas d'annuler.

  Ce qui a coûté le plus n'est pas le défaut, c'est qu'il était **invisible depuis l'extérieur** :
  trois lectures vidéo image par image ont dit « aucun état intermédiaire » sans pouvoir dire
  pourquoi. Le composant écrit désormais son avancement sur son nœud (`data-words-shown`), et la
  vérification tient en une ligne dans une console. **Une animation qu'on ne peut pas mesurer est
  une animation qu'on ne peut pas réparer** — et c'est la leçon à garder pour l'étape 4, où la
  session au clavier aura des états qu'aucune capture d'écran ne montrera.

Et deux liens morts, attrapés par la vérification de types des routes : les pages **conditions
d'utilisation** et **confidentialité** n'existent pas. Elles ne sont pas décoratives — Apple et
Google les exigent toutes les deux pour un écran de connexion — donc les liens ont été retirés
plutôt que de pointer dans le vide, et **elles restent à écrire avant l'ouverture**. C'est un texte
juridique, pas du code.

### Où en est l'étape 4

L'app web existe et **tourne de bout en bout** : on importe un cours, la fiche s'écrit, on en tire
des cartes, on les révise au clavier, et tout se retrouve en base. Vérifié sur le vrai projet, avec
de vrais appels au modèle — un cours de photosynthèse, une fiche de neuf blocs, quatorze cartes,
huit révisions écrites.

**La réparation d'abord, comme annoncé.** `_shared/caller.ts` dit qui appelle et décompte. La
signature du jeton n'est pas revérifiée — la passerelle l'a déjà fait — ce qu'on lit est ce qu'elle
ne regarde pas : le **rôle**. Un jeton d'utilisateur porte `authenticated` et un `sub`, la clé
publiable porte `anon` et aucun `sub`, et c'est cette différence seule qui distingue quelqu'un de
n'importe qui. `ANON_GRACE` laisse passer les versions déjà installées, sans quota, le temps d'une
version ; la transition tient sur une ligne nommée, et c'est tout ce qu'il y aura à supprimer.

Le décompte est **en base et atomique** : deux appels lancés en même temps liraient sinon le même
compteur et passeraient tous les deux. Et un refus n'incrémente pas, sinon un client qui insiste
repousse indéfiniment sa propre remise à zéro. Le CORS est resserré par une **enveloppe** plutôt
que par les en-têtes de chaque réponse — il y en a une dizaine par fonction, et une seule oubliée
suffit à laisser la porte ouverte.

**Ce qui a été vérifié, et comment.** Douze tests Deno sur les rôles et les origines, dont deux
cas qui n'auraient pas été trouvés autrement : un sous-domaine `vercel.app` à deux segments n'est
pas une prévisualisation du projet, et l'étoile que `jsonResponse` pose encore doit être écrasée en
sortie. Le décompte a été exercé en base — deux appels passent avec un plafond de deux, le
troisième est refusé sans incrémenter — et la fonction n'est appelable **ni par un utilisateur ni
par un anonyme**.

**Ce qui n'est pas fait, et il faut le dire.** Les fonctions ne sont **pas déployées** : le
déploiement par MCP exige d'inliner toutes les dépendances relatives, environ soixante-cinq
kilo-octets par fonction, et le budget valait mieux ailleurs. Le test de bout en bout l'a confirmé
sans ambiguïté — `ai_usage` est resté à **zéro ligne** après deux appels réussis, parce que ce sont
les anciennes fonctions qui ont répondu. Quatre commandes restent à passer :

```bash
supabase functions deploy generate-course
supabase functions deploy generate-flashcards
supabase functions deploy explain-selection
supabase functions deploy youtube-transcript
```

#### Ce que le web fait autrement

| | iOS | Web |
| --- | --- | --- |
| Navigation | trois onglets en pied d'écran | **barre latérale** toujours visible, et Cours en écran d'ouverture |
| Import | scan, photo, PDF, Word, YouTube | **glisser-déposer, collage, YouTube** — pas de scanner, un `input capture` sur un portable ouvrant une webcam |
| Paquet Anki | — | **`.apkg` lu dans l'onglet**, le seul import du produit qui ne dépense rien |
| Extraction | PDFKit et reconnaissance de texte, sur l'appareil | **`pdfjs` dans l'onglet** : seul le texte extrait part au modèle |
| Cartes | une par une, sous le pouce | **en table**, pour en corriger vingt à la suite |
| Session | quatre boutons, le pouce | **le clavier** : espace retourne, 1 à 4 notent |

**La session ne s'anime pas, et c'est la décision la mieux fondée du chantier.** Espace et 1 à 4 se
font des centaines de fois par soirée : au-delà de cent fois par jour, la règle n'est pas
« animer discrètement », c'est ne pas animer. Les mêmes cartes se retournent au survol sur la page
d'accueil et dans la démonstration, où elles se voient une fois. C'est la même animation, juste à
un endroit et fausse à l'autre.

#### Safari de l'iPhone ne lisait aucun document

L'import marchait sur un ordinateur et dans l'app, et échouait sur **le site ouvert au
téléphone**, sur chaque fichier. L'écran accusait le document — « ce fichier ne contient pas
de texte lisible » — alors que la panne était dans la lecture.

`page.getTextContent()` de pdf.js parcourt son flux de texte avec `for await`, et WebKit
n'expose pas `Symbol.asyncIterator` sur un `ReadableStream` : **aucun Safari livré ne sait
faire cette boucle.** Chaque page levait « iterable should have an iterator symbol », donc
chaque page était perdue, et il ne restait qu'un document sans texte à annoncer. Le même
flux, lu par son `reader`, marche partout : c'est ce que fait `readDocument`, et un test le
vérifie sur une page dont le flux est privé de sa méthode manquante — sans navigateur, et
`getTextContent` y lève, pour qu'un retour en arrière se voie tout de suite.

Trois voisins du même coin ont été fermés en passant :

- **Les octets ont le dernier mot sur le nom.** Un document qui sort du sélecteur de
  l'iPhone n'arrive pas toujours avec son extension : un PDF tombait dans la branche
  « lis-le comme du texte », en ressortait en mojibake, et se faisait refuser comme un
  format inconnu. `%PDF`, l'entrée `word/document.xml` d'un ZIP, la signature OLE d'un
  `.doc` et les en-têtes d'image, HEIC compris, décident avant l'extension.
- **Zéro octet lu n'est pas un fichier vide.** Un fichier resté dans iCloud se lit vide,
  parfois sans même lever : il est relu par `FileReader`, l'autre chemin du navigateur, et
  s'il reste vide on renvoie vers le nuage — ce qui se répare.
- **« Pas de texte » est une conclusion sur le document**, et elle ne vaut que si la lecture
  a réussi. Aucune page lue et une panne en réserve : c'est la panne qu'on nomme.

**La leçon tient au message.** Un import qui échoue en accusant le fichier ferme l'enquête :
tant que l'écran disait « ce document n'a pas de texte », la panne a paru venir des PDF de
l'étudiant. Un message ne doit désigner le document que quand la lecture, elle, a abouti.

#### Un défaut que seul le test de bout en bout pouvait trouver

Le bilan annonçait **six cartes apprises pour deux**. Je comptais « apprise » depuis le bouton
pressé : « Correct » sur une carte neuve comptait pour une carte acquise. C'est faux — une carte
neuve notée « Correct » avance d'un palier d'apprentissage et revient dans dix minutes ; seule la
sortie du dernier palier, ou un « Facile », la fait passer en révision. Le compte vient maintenant
de **ce que le serveur a écrit**, pas de ce que le doigt a fait.

Ce n'est pas un détail d'affichage : annoncer six cartes acquises pour deux, c'est promettre un
progrès qui n'a pas eu lieu, et c'est exactement le genre de chiffre qu'on ne vérifie jamais.

#### Ce qui reste, et pourquoi c'est délibéré

**L'écran des examens n'est pas fait**, et c'est un choix plutôt qu'un oubli. Le planificateur
**écrit dans les échéances de tout un jeu de cartes** : c'est le code du produit qui peut faire le
plus de dégâts en silence, et un plan à moitié essayé déplace des révisions que personne ne
remarquera avant l'examen. Le port est fait et testé dans le noyau, l'écran attend l'étape 5.

Manque aussi **l'explication d'un passage** (`explain-selection`), qui demande la sélection de
texte dans la fiche, et le `.docx`, dont la lecture demande un décompresseur — l'app le fait à la
main sur un ZIP, ce qui se refera ici mais pas à moitié.

Enfin, une entrée par mot de passe réservée au développement (`/auth/dev`) a été ajoutée, sans
quoi rien de ce qui vit derrière la porte n'aurait pu être essayé ni montré. **Ce n'est pas un
contournement** : elle appelle `signInWithPassword`, donc elle exige le mot de passe, elle est
inerte en production et n'accepte que les adresses en `@micabo.test`. Elle disparaît le jour où
l'aller-retour OAuth aura été essayé une fois.

### Où en est l'étape 5

**Le droit existe, il est écrit par un webhook déployé, et le verrou le lit.** C'est la partie qui
compte, et elle est vérifiée de bout en bout.

#### Ce qui est en place et vérifié

`entitlements` porte une ligne par personne : `is_pro`, le produit, **le magasin**, le type de
période, l'échéance, et l'événement qui l'a écrite. L'utilisateur la lit, **personne ne l'écrit** —
c'est la façon dont `directory` est déjà traitée dans ce schéma. Une politique d'écriture, même
restreinte au propriétaire, laisserait n'importe qui se déclarer abonné depuis une console.

`apply_entitlement` est la seule plume, et elle **refuse un événement plus ancien que celui déjà
appliqué**. Ce n'est pas une précaution théorique : les webhooks n'arrivent pas dans l'ordre, et
une « annulation » de mardi appliquée après le « renouvellement » de mercredi ferme la porte à
quelqu'un qui paye. Vérifié — quatre événements joués dans le désordre, et le retardataire est
refusé sans toucher au droit.

La fonction `revenuecat-webhook` est **déployée**, sans `verify_jwt` puisqu'elle s'authentifie
elle-même par secret partagé, comparé en temps constant. Elle **échoue fermée** : sans secret
configuré elle refuse en 503 plutôt que d'accepter des abonnements offerts par n'importe qui.
Vérifié sur le vrai projet.

Deux décisions d'état qui méritent d'être écrites, parce qu'elles se trompent facilement :

- **une résiliation n'est pas une perte d'accès.** `CANCELLATION` veut dire « ne se renouvellera
  pas » ; l'étudiant a payé jusqu'à son échéance. Fermer à l'annonce serait lui retirer ce qu'il a
  acheté. C'est `EXPIRATION` qui ferme ;
- **un incident de paiement ne ferme pas non plus.** RevenueCat gère une période de grâce, et
  couper l'accès pendant qu'une banque réessaie punit quelqu'un qui n'a rien fait.

Et un `app_user_id` qui n'est pas un UUID est **refusé bruyamment**, en 422. C'est le symptôme d'un
SDK configuré sans `appUserID`, c'est-à-dire du bug qui ne se voit pas — tout marche pour celui qui
vient d'acheter, et rien pour lui le lendemain sur l'autre appareil.

#### Le verrou, vérifié dans les deux sens

Il ne se devine plus, il se lit. Sur la même fiche de neuf blocs, avec le même compte :

| Ligne dans `entitlements` | Blocs lisibles | Cadenas |
| --- | --- | --- |
| `is_pro = false` | **6 sur 9** — les sept dixièmes | oui |
| `is_pro = true` | **9 sur 9** | non |

Un achat fait sur l'iPhone referme donc le gratuit sur le web dans la seconde, et réciproquement.
C'était toute la promesse de l'étape.

Reste **le cas de l'absence de ligne**. `ASSUME_PRO_WITHOUT_ROW` est à `false` : pas de ligne,
pas d'abonnement, le gratuit s'applique — un cours, sept dixièmes de sa fiche, cinq cartes par
session. C'est le même verrou que l'iPhone.

#### Ce qui n'est pas branché, et pourquoi je ne l'ai pas fait semblant

**Stripe n'a pas de clés.** `lib/actions/checkout.ts` porte le point de raccordement : il crée une
session d'abonnement, pose l'`auth.users.id` en `client_reference_id` — c'est **la** ligne qui fait
tenir le droit multiplateforme — et il **échoue proprement** tant que `STRIPE_SECRET_KEY` et les
deux identifiants de prix manquent. Écrire du code de paiement que je ne peux pas essayer, c'est
exactement ce que ce document déconseille depuis le début : son mode de panne est « l'argent
n'arrive pas », et il ne se voit pas.

Le principe est en revanche tranché et ne bougera pas : **Stripe encaisse, RevenueCat détient le
droit.** Le paiement ne met jamais `entitlements` à jour lui-même — il crée un abonnement, RevenueCat
le voit, et c'est son webhook qui écrit. Une seule plume sur cette table.

**« Gérer mon abonnement » lit le magasin**, et c'est le piège classique du multiplateforme : un
abonnement pris sur l'iPhone se gère chez Apple, un abonnement pris sur le web chez Stripe. Un
bouton qui ouvre le mauvais donne un écran vide et un message au support.

#### Ce qui reste, et à qui

Rien de ce qui suit n'est du code que je pouvais écrire et vérifier.

| Quoi | Où | Pourquoi pas moi |
| --- | --- | --- |
| `REVENUECAT_WEBHOOK_SECRET` | Supabase → Edge Functions → Secrets | Aucun MCP n'expose les secrets de fonction. La fonction refuse en 503 tant qu'il manque |
| Le webhook côté RevenueCat | Tableau de bord RevenueCat | Il pointe sur `…/functions/v1/revenuecat-webhook`, avec le même secret en en-tête `Authorization` |
| `STRIPE_SECRET_KEY`, `STRIPE_PRICE_YEARLY`, `STRIPE_PRICE_WEEKLY` (`STRIPE_PRICE_YEARLY_DISCOUNT` plus tard) | Vercel → Environment Variables | Pas de compte Stripe, et pas de variables d'environnement par MCP |
| Le SDK RevenueCat dans Xcode | `docs/revenuecat.md`, déjà écrit | Je ne peux pas compiler du Swift : ajouter une dépendance de paquet sans pouvoir bâtir, sur le chemin du paiement, serait irresponsable |
| Le jeton utilisateur dans `SupabaseFunctions` | iOS | Même raison. `ANON_GRACE` couvre l'app en attendant, sans quota |
| Les descentes d'`exams` et de `review_logs` | `CloudSync` | Même raison. La colonne `schedule_backup` qu'elles demandent, elle, est posée |

**`exams.schedule_backup` est ajoutée**, et ce n'était pas optionnel : la sauvegarde des échéances
d'avant vivait dans SwiftData et nulle part ailleurs, donc le web ne pouvait pas dé-planifier un
examen planifié sur l'iPhone. « Réversible, toujours » est une promesse de l'app, et une promesse
qui ne vaut que sur un appareil n'est pas une promesse.

L'**écran des examens** reste non fait, pour la raison déjà donnée : le planificateur écrit dans
les échéances de tout un jeu de cartes, c'est le code qui peut faire le plus de dégâts en silence,
et un plan à moitié essayé déplace des révisions que personne ne remarquera avant le jour J. Le
port est fait et testé ; l'écran attend d'avoir le temps d'être essayé pour de bon.

## Les décisions prises

| # | Question | Réponse |
| --- | --- | --- |
| 1 | Le domaine | **`micabo.app`**, acheté par Adrien. Libre, 9,99 $/an. `micabo.com` est pris. Un seul domaine, l'app sous `/app` |
| 2 | Le nom public | **Micabo**, définitif |
| 3 | Le parcours d'accueil du web | Fourni, transcrit ci-dessus. **Le compte est au deuxième écran**, avant les questions |
| 4 | La police des nombres | **Nunito**, variable, et **uniquement pour les nombres** |
| 5 | L'encaissement | **Stripe Checkout derrière RevenueCat** |
| 6 | Le gratuit | Aligné au chiffre près sur `ProAccess.swift` : un cours, sept dixièmes de la fiche, cinq cartes par session |
| 7 | La couche de composants | **Base UI**, habillée par coss.com/ui, complétée par les variantes Base UI de ReUI |
| 8 | Les icônes | **Phosphor**, pour sa variante pleine — contour par défaut, plein pour l'actif |
| 9 | Le mouvement | La fréquence décide. **La session ne s'animera pas**, la démonstration si |

**Sur le choix 4**, puisqu'il m'était laissé : Nunito est la plus proche des arrondies libres de
l'intention de SF Rounded — de vraies terminaisons arrondies, et une graisse variable de 200 à
1000, donc un seul fichier. Le reproche qu'on peut lui faire est d'être partout ; il ne porte pas
ici, parce qu'elle ne compose **jamais un mot**. Elle ne sert qu'aux nombres qui se lisent comme un
résultat — le compte de cartes du jour, la série, les statistiques d'une session, les jours qui
restent avant l'examen — exactement le domaine de `MicaboFont.number`.

Et ce n'est pas une nouvelle décision de typographie, c'est le report d'une décision existante :
l'app fait déjà tourner ce couple exact, un grotesque pour les mots et une arrondie pour les
nombres. La règle « on n'introduit pas une police pour cocher une case » est donc respectée — deux
familles, chacune avec un domaine net, et un contraste réel entre elles plutôt que deux sans-serif
presque identiques, ce qui se lirait comme une erreur.

## Où vivent les standards

Les ressources d'interface sont **installées dans le dépôt**, sous `.agents/skills/`, plutôt que
lues une fois et oubliées. Elles portent des valeurs exactes — des cubic-bezier, des opacités, des
durées — et une valeur exacte lue de mémoire devient une valeur approximative.

| Skill | Ce qu'elle tranche |
| --- | --- |
| `better-ui` | Rayons concentriques, ombres contre bordures, contours d'images, appui à `0.97`, transitions interruptibles |
| `better-typography` | Choix et appairage des familles, échelle, chiffres tabulaires, césure et ponctuation |
| `better-layout` | Groupement, alignement, ordre de lecture, espacement, adaptativité |
| `better-accessibility` | Focus, clavier, ARIA, zones de touche, mouvement réduit |
| `better-writing` | Libellés, erreurs, états vides — à lire **avec** `MicaboCopy.swift`, qui garde le dernier mot sur le vocabulaire |
| `improve-animations` | Le catalogue de mouvement d'Emil Kowalski, dont la table des fréquences |
| `frontend-design` | La direction visuelle, et la liste des clichés à ne pas produire |

Deux précautions valent d'être écrites, parce qu'elles vont se poser en pratique :

**Ces guides ne rejugent pas les décisions de Micabo.** Leur propre règle le dit — une décision de
conception documentée se respecte. Quand `improve-animations` recommande un ressort à `bounce: 0.2`
et que le README explique sur dix lignes pourquoi rien ne rebondit, c'est le README qui gagne. Idem
pour le crème, pour le lexique, pour les trois onglets.

**Et là où ils se contredisent entre eux, on tranche et on l'écrit.** Ils divergent déjà sur
l'échelle d'appui (0,96 contre 0,97) et sur l'échelonnement (100 ms contre 30–80 ms). Un projet qui
suit deux guides sans arbitrer finit avec les deux valeurs dans son code.

Une dernière chose que je n'ai pas pu faire : **`designsystemchecklist.com` n'a jamais répondu**,
sur trois essais. J'en connais la structure — langage de conception, fondations, composants,
maintenance — mais pas ses items un par un, et je ne vais pas prétendre le contraire. Ce que j'en
retiens est l'ordre de travail, qui est de toute façon le bon : **les fondations avant les
composants**, et un composant fini est un composant qui a tous ses états. Si vous y tenez, un
export JSON de leur site suffirait à le brancher pour de vrai.

## Ce qui reste ouvert, et ce que j'en fais en attendant

Rien là-dedans ne bloque les étapes 1 à 4. Chaque ligne dit ce que je fais par défaut, pour qu'un
silence ne coûte rien.

| Point | Par défaut, je fais | Pourquoi |
| --- | --- | --- |
| Les **« 500 000 étudiants »** de l'écran de preuve sociale | **rien** : le chiffre n'apparaît pas sur le site | Sur un site indexé c'est une allégation commerciale. Mieux vaut pas de chiffre qu'un chiffre indéfendable. La section se remplit en une constante le jour où il y a un vrai nombre |
| La **langue** du site | **français seul**, mais toute la copie dans un seul module, à la manière de `MicaboCopy.swift` | Ajouter `/en` devient alors un dictionnaire de plus, pas une refonte du routage |
| Le **partage de fiche** | rien avant l'étape 5 | `courses.visibility` a déjà trois valeurs ; un lien web public est un quatrième état et je préfère le modéliser franchement plus tard que surcharger `public` maintenant |
| Le **prix du web** | identique à iOS : 69,99 €/an (essai 3 jours), 7,99 €/semaine, discount 39,99 € hors paywall | Simple et honnête ; les deux offres visibles vivent déjà dans une seule constante partagée |
| L'**économie annoncée** sur l'annuel | **calculée**, donc 83 % aujourd'hui | Elle sort des deux prix et les suivra. Rien à décider |

### Une idée qui règle une tension

La page d'accueil veut une zone de dépôt à la place du bouton, et le parcours veut un compte au
deuxième écran. Les deux se contredisent en apparence, et ils se complètent en fait : **on dépose
son polycopié sur la page d'accueil, et la fiche s'écrit pendant qu'on crée son compte.**

La génération prend une trentaine de secondes, et c'est du temps mort qu'on passe aujourd'hui à
regarder une animation. Le parcours d'accueil dure, lui, une ou deux minutes. Les faire tourner
**en parallèle** ne coûte rien, et ça change deux choses : le paywall du dernier écran tombe au
moment exact où une fiche finie attend derrière lui, et le premier écran de l'app n'est pas une
liste vide mais **son cours à soi, déjà fiché**.

Ça demande la session anonyme de Supabase (`anonymous_users` est à `false` aujourd'hui) pour que
la fiche ait un propriétaire avant que le compte existe, puis une liaison d'identité à l'écran 1.
Le cloisonnement continue de marcher sans une ligne de SQL en plus. Et ça demande le fusible
d'`ai_usage`, parce qu'une génération offerte par visiteur est une génération offerte à tout le
monde.

## Les quatre clics que je ne peux pas faire

Ni le MCP Supabase ni le MCP Vercel n'exposent la configuration d'un projet — l'un fait du SQL, des
Edge Functions et des branches, l'autre lit des déploiements et crée des projets. Ce qui suit est
donc à faire à la main, et c'est tout ce qui manque.

| # | Où | Quoi | Ce que ça débloque |
| --- | --- | --- | --- |
| 1 | Supabase → Authentication → **URL Configuration** | Les trois **Redirect URLs** (dont le joker de prévisualisation), et la **Site URL** | **La connexion sur le web.** Je peux écrire tout l'écran, je ne peux pas vérifier l'aller-retour OAuth |
| 2 | Vercel → Settings → Build & Development | **Inutile maintenant** : les liens à la racine font détecter Next.js. Vous pouvez quand même poser Root Directory = `web` | **Tout le site.** Sans ça, un build git « vert » en 180 ms n'était que l'arbre iOS |
| 3 | Vercel → Domains, puis Supabase et Apple | Acheter `micabo.app`, le rattacher, puis reporter le domaine dans la Site URL, les Redirect URLs et le Service ID Apple | Le vrai domaine. Peut attendre : les URL `*.vercel.app` suffisent pour tout construire |
| 4 | Supabase → Authentication → **SMTP Settings** | Un vrai envoyeur (Resend, Postmark, SES) | La connexion par **courriel** de l'écran 1. Apple et Google marchent sans. **Devenu urgent** : Supabase a averti le 7 septembre que les rebonds pouvaient fermer l'envoi — voir [Le courriel](courriel.md) |

Ce que je peux faire moi-même, en revanche, et qui couvre le reste : appliquer des migrations,
déployer des Edge Functions, lire les avis de sécurité, déployer, et **lire les journaux de
compilation** — donc corriger un build cassé sans attendre, ce qui est la capacité qui compte le
plus dans la liste.

## Un seul projet Vercel : `micabo`

Il n'y en a **qu'un**, celui que vous aviez déjà créé :

[https://vercel.com/adriens-projects-145ae26c/micabo](https://vercel.com/adriens-projects-145ae26c/micabo)

`micabo-web` et `micabo-site` **n'existent pas**. La liste de l'équipe `adriens-projects-145ae26c`
ne contient que `micabo` ; un `get_project` sur les deux autres rend `404`. D'où venaient les
noms :

| Nom | Ce que c'est |
| --- | --- |
| **micabo** | Le projet Vercel, et le nom du paquet dans `web/package.json`. Un seul. |
| **micabo-web** | Un ancien nom npm, retiré. Ce n'était pas un projet Vercel. |
| **micabo-site** | Un nom essayé par une session précédente. La création a échoué. Rien n'a été laissé. |

Ne créez pas de second projet. Les déploiements git compilent Next.js parce que la racine
du dépôt pointe vers `web/` (liens symboliques), pas parce qu'il y a trois projets.

## L'état du déploiement

Vérifié le 26 août 2026, après le déploiement des Edge Functions et le réglage Vercel.

| Chose | État | Reste à faire |
| --- | --- | --- |
| Le code | **fusionné sur `main`** | rien |
| Migrations Supabase | **appliquées** — `waitlist`, `ai_usage`, `entitlements`, `exams.schedule_backup`, et `_seed_buf` refermée | rien |
| `revenuecat-webhook` | **déployée**, `verify_jwt` désactivé, elle échoue fermée sans son secret | poser `REVENUECAT_WEBHOOK_SECRET`, puis pointer le webhook depuis RevenueCat |
| `youtube-transcript` | **déployée** en version 2, CORS resserré vérifié en direct | rien |
| `explain-selection` | **déployée** en version 3 : JWT, quota, CORS resserré. Vérifié : `localhost` passe, `evil.test` n'a pas d'`Allow-Origin` | rien |
| `generate-flashcards` | **déployée** en version 7, même contrôle, bundle complet. Vérifié : un cours trop court rend 400 | rien |
| `generate-course` | **déployée** en version 59, épinglée sur le commit du dépôt (`pin.sh`), donc avec le prompt **entier** : le raccourci de la version 24 tenait à l'API de déploiement, qui ne passait pas les 23 Ko du fichier d'un coup | rien |
| Le site sur Vercel | **un seul projet, `micabo`**. Les poussées git compilent Next.js (20 routes, ~24 s) — plus l'arbre iOS en 180 ms | fusionner pour que `micabo.vercel.app` reçoive le site (la production est encore l'ancien déploiement, 404) ; puis les Redirect URLs Supabase |
| Stripe | rien | les trois variables |

Le CORS des quatre fonctions web a le même verdict, vérifié en direct : `http://localhost:3000` et
`https://micabo.vercel.app` reçoivent `Access-Control-Allow-Origin`, `https://evil.test` non, et
un client sans `Origin` (l'app) n'est pas touché.

Le prompt entier est servi depuis que les six fonctions sont **épinglées sur un commit** : le
point d'entrée déployé est un import de six lignes vers le dépôt, la construction inline le
graphe, et le code qui tourne est exactement celui qu'on relit avec `git show`. Voir
« Déployer sans terminal, depuis le web » dans le README. Le réépinglage après une fusion :

```bash
cd supabase/functions && ./pin.sh && ./smoke.sh
```

## La refonte parcours, et l'état d'octobre 2026

Le site est resté un an l'app d'avant — Aujourd'hui, Réviser, la fiche à 30 %, le planificateur,
les paquets — pendant que l'iPhone devenait une leçon en chemin. [`refonte-web.md`](refonte-web.md)
dit comment il l'a rejoint, en dix lots livrés l'un après l'autre, chacun avec `pnpm verify` au
vert et les cinq langues. Ce qu'il en reste à savoir tient ici.

### Ce qui est vrai maintenant

- **Un deuxième client de la même leçon.** Le site lit et écrit les colonnes de l'iPhone
  (`courses.path`, `progress`, `tone`, `icon`, `last_opened_at` ; `chapters.notes`, `quiz`,
  `icon`, `status`), appelle `generate-lesson` avec les mêmes champs — `kinds` déclare les cinq
  formes de question — et passe par les mêmes portes serveur (`begin_lesson`, `begin_extra`,
  `mika-chat`). Une étape cochée ici est cochée là-bas à la synchro suivante.
- **Le navigateur conduit la génération** comme `LessonBuilder` : `/api/lesson/plan`, puis
  `/api/lesson/theme` quatre à la fois, chaque appel écrit en base avant de répondre ; une page
  rechargée retrouve les thèmes prêts et relance ceux en préparation. Un ancien cours est converti
  à sa première ouverture, sur le site comme sur le téléphone, avec « Ouvrir sans attendre ».
- **Les quatre onglets, la police, la palette, les icônes 3D et Mika** sont ceux de l'app, portés
  valeur par valeur (`globals.css`, `public/icons3d/`, `design/mika/`). Les textes de la leçon
  viennent de `LessonI18nCatalogs.swift` par copie stricte (`scripts/sync-lesson-catalogs.mjs`),
  avec un test de parité ; les clés communes repartent vers `SharedI18nCatalogs.swift`.
- **Le gratuit est une leçon** (voir [Le verrou du gratuit](#le-verrou-du-gratuit)) ; le refus
  tombe sur l'envoi, jamais au milieu d'un chemin.
- **La vitrine et le parcours d'accueil** montrent les vrais composants — Home, le chemin, une
  question du quiz à laquelle on répond — et le parcours finit en installant une leçon de
  démonstration (`lib/onboarding/demo-lesson.ts`), prête, dans la langue de l'étudiant.
- **Le bureau reste** : le clavier, l'impression des Notes, le grand écran, le sombre.

### Les finitions, vérifiées

| Quoi | Comment c'est tenu |
| --- | --- |
| Les cinq langues | les tests de parité (`i18n.test.ts`, `lesson-catalogs.test.ts`) et une relecture des clés nouvelles ; les seules valeurs identiques au français sont des noms propres, « Quiz », « Sections » |
| Le sombre | `data-appearance="night"` sur chaque écran neuf, capturé (`docs/captures/web/*-sombre.png`) ; les jetons de ton (`--color-tone-*`), de mot-clé et de réponse ont leur valeur de nuit |
| Le clavier | Espace / Entrée et 1 · 2 · 3 sur les flashcards, 1 à 4 dans le quiz, ← → dans les Notes, les étapes du chemin au focus (`focus-visible:ring-4`) |
| L'impression | `/app/lecons/[id]/notes` : la charpente, le sommaire et les boutons cachés (`data-print="hide"`), les définitions ouvertes par `beforeprint`, les titres jamais seuls en bas de page |
| Sous `lg`, dans une leçon | l'en-tête de l'onglet s'efface (`insideLesson`) : le chemin et chaque étape portent leur propre barre |
| Les captures | `docs/captures/web/`, refaites en une commande par `scripts/demo/captures.mjs` sur le faux Supabase |

### Avant la production

Rien de nouveau n'est à créer ; tout est à vérifier.

1. **`generate-lesson` déployée** sur le projet de production, et **les trois migrations
   `lesson_*`** passées (`lesson_paths`, `lesson_generations`, `lesson_onboarding`) :
   `supabase/prod-check.sh`, lancé par `prod.yml`, le vérifie de l'extérieur avec la seule clé
   `anon`. Sans elles, un ancien cours s'ouvre « sans attendre » et la barre dit que la création
   est indisponible.
2. **Les quatre fonctions que le site appelle** — `generate-lesson`, `mika-chat`,
   `transcribe-audio`, `youtube-transcript` — doivent être déployées et épinglées
   (`pin.sh`, `smoke.sh`). `explain-selection`, `generate-flashcards` et `generate-course` ne sont
   plus appelées par le site.
3. **Les origines CORS** de `_shared/caller.ts` acceptent déjà `localhost`, `micabo.app` et les
   prévisualisations `micabo*.vercel.app` : rien à ajouter.
4. **Aucune migration nouvelle** : `git diff main -- supabase` est vide sur la branche de la
   refonte. Aucune variable d'environnement nouvelle non plus.
5. **`/api/lesson/*` porte `maxDuration = 120`** — un thème prend dix à vingt secondes, un plan
   cinq à dix — le même réglage que la génération d'avant, déjà accepté par le projet Vercel.
6. **Les anciennes adresses redirigent** ; les Redirect URLs Supabase et le `noindex` de `/app` ne
   bougent pas.
7. **`web.yml`** fait tourner `pnpm verify`, à la main (Actions → « Web ») ; un lot ne se fusionne pas rouge.
