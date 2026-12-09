# Notice du Métronome

Dec 8, 2026 · @Thierry

## Prise en main

Touche START pour lancer le métronome, STOP pour l'arrêter ; tout le reste se règle pendant qu'il joue. Le métronome existe en page en ligne et en fichier autonome `Metronome.html`, identiques : le fichier s'ouvre dans n'importe quel navigateur, même hors ligne.

L'écran principal regroupe tout ce dont on a besoin en jouant. Le panneau Réglages, sous l'écran sur téléphone et à droite sur ordinateur, contient le détail.

Les boutons d'option suivent tous la même règle : **tap = activer, puis option suivante · double tap = arrêter · appui long = réglages de l'option**.

| Bouton | Tap | Double tap | Appui long |
| --- | --- | --- | --- |
| Subdivision (petites notes) | Subdivision suivante (ET, triolets… sextolets) | Coupe la subdivision | Subdivision et sons du clic |
| Clave (baguettes croisées) | Allume, puis rythme suivant | Coupe la clave | Réglages Clave & rythmes |
| Congas (tambour) | Allume, puis motif suivant (Tumbao, Ouvert, Marcha, Bolero) | Coupe les congas | Réglages Congas |
| Basse (clé de fa) | Ajoute la basse, puis style suivant | Coupe la basse | Réglages Backing & basse |
| Backing (note) | Allume, puis style suivant | Coupe le backing | Réglages Backing & basse |
| 808 | Allume la boîte à rythmes | La coupe | Éditeur de rythme |
| Mixage (trois curseurs) | Ouvre la table de mixage | — | Ouvre la table de mixage |
| Mini / Full | Bascule l'interface | — | — |

Le chiffre du tempo et la signature s'ouvrent d'un simple tap. Les LED changent le niveau du temps, et le curseur, −/+, la saisie, TAP et START gardent leur rôle.

Le bouton **Mini**, en haut, passe en interface minimaliste : il ne reste que le tempo, la signature, les LED, la subdivision, le backing et START. Le bouton devient alors **Full** pour tout réafficher. En mode Mini, la clave, les congas, la 808, la basse seule, l'accélération et les mesures fantômes sont mis en pause, et le clic joue toujours ; leurs réglages sont gardés et reviennent en mode Full. Par défaut l'appli s'ouvre en mode Mini ; l'option À l'ouverture de la section Sauvegarde permet de changer ce comportement.

Un tap s'applique avec environ 0,25 s de retard, le temps de vérifier qu'aucun second tap ne suit ; l'appui long se déclenche au bout d'une demi-seconde. Sur téléphone, l'écran remplit toute la hauteur ; à l'horizontale, l'afficheur passe à gauche et les commandes à droite.

Tous les réglages sont mémorisés dans le navigateur et retrouvés à la prochaine ouverture. La page en ligne et le fichier gardent chacun leurs propres réglages.

## Tempo

Le tempo va de 20 à 300 BPM et se règle de six façons, toutes synchronisées entre elles. Le BPM compte toujours l'unité du dénominateur : la noire en x/4, la croche en x/8, la noire pointée en x/4. (voir Signature).

- **Curseur** : le grand curseur de l'écran principal, pour les grands écarts.
- **Saisie** : touche le chiffre dans la case du milieu et tape la valeur.
- **− et +** : un appui = 1 BPM ; maintenu, le tempo défile.
- **TAP** : tape au moins deux fois au tempo voulu. L'appli fait la moyenne des 8 dernières frappes et repart de zéro après 2 s de pause.
- **Fenêtre Tempo** (toucher le gros chiffre) : chiffre géant avec −/+, boutons −10, −5, +5, +10, ×½ et ×2, un curseur, des raccourcis Largo 50 à Presto 184 et un grand TAP.
- **Clavier** (ordinateur) : Espace = start/stop, T = tap, ←/→ = ±1, ↑/↓ = ±5.

Le nom italien sous la signature (Andante, Allegro…) suit le tempo. Un changement de tempo s'entend en un quart de seconde au plus, le temps que le son déjà préparé soit joué.

## Signature et clic

La signature fixe la longueur de la mesure ; une deuxième rangée de notes choisit où tombe le clic, indépendamment du tempo. On y accède en touchant la signature sur l'écran principal, ou dans la section Mesure des réglages.

### Régler la signature

- **Numérateur** : de 1 à 32 temps, avec − et + ou en tapant la valeur.
- **Dénominateur** : 13 boutons à symboles, de la ronde pointée (1.) à la quadruple croche (64), avec toutes les versions pointées jusqu'à la triple croche. Un dénominateur pointé s'affiche avec le symbole de la note sur l'écran (ex. 2/♩.).
- **Préréglages** : 4/4, 3/4, 2/4, 5/4, 6/8, 7/8 (2+2+3), 9/8, 12/8, 5/8 (3+2), avec leurs accents.

Changer le dénominateur remet le clic sur le dénominateur.

### Choisir où tombe le clic

La rangée « Le clic tombe sur » va de la ronde pointée à la quadruple croche ; le premier bouton (« = /4 ») garde le clic sur le dénominateur. Le BPM ne change pas de sens : seul l'espacement des clics change.

| Mesure | Clic sur | Résultat |
| --- | --- | --- |
| 4/4 à 120 | Noire | 4 clics, 120 par minute |
| 4/4 à 120 | Croche | 8 clics, deux fois plus serrés |
| 4/4 à 120 | Noire pointée | 3+3+2 croches : le tresillo |
| 7/8 | Noire | 2+2+2+1 croches |
| 6/8 à 180 | Noire pointée | 2 clics, 60 par minute |

Quand la note choisie ne tombe pas pile dans la mesure, le dernier temps est raccourci au lieu de déborder. La ligne d'explication sous les boutons résume le réglage, par exemple « 120 BPM à la noire · clic à la noire pointée toutes les 750 ms · 3 clics par mesure, le dernier raccourci ».

### Accents temps par temps

Il y a une LED par clic. Touche une LED pour faire tourner son niveau : accent → normal → faible → muet. L'accent joue le son « Premier temps », normal et faible jouent le son « Temps » (faible à 40 %), muet ne joue rien mais la LED s'allume quand même. C'est ainsi qu'on fabrique un 7/8 en 2+2+3 ou un 12/8 accentué sur les noires pointées.

## Subdivisions et sons

Les subdivisions ajoutent des clics entre les temps : aucune, croches (« ET »), triolets, doubles, quintolets ou sextolets. Sur l'écran principal, le petit bouton à notes les fait défiler d'un tap et les coupe d'un double tap ; un appui long ouvre leurs réglages et ceux des sons ; il passe en ambré quand une subdivision est active. La section Subdivision des réglages propose les mêmes choix.

Chaque LED affiche un point par subdivision en plus du temps : 1 point pour le « ET », 2 pour un triolet, 3 pour des doubles. Le point s'allume quand sa subdivision sonne.

L'écart entre subdivisions reste le même dans toute la mesure. Sur un temps raccourci, seules celles qui tiennent sont jouées : en 4/4 avec le clic à la noire pointée et des triolets, on entend des croches parfaitement régulières qui retombent sur le 1.

### Sons

La section Sons règle trois voix, chacune avec son volume et un bouton ▶ pour l'écouter, plus un volume général.

| Voix | Joue sur | Par défaut |
| --- | --- | --- |
| Premier temps | Les LED en accent | Woodblock |
| Temps | Les LED normales et faibles | Click |
| Le « et » | Les subdivisions | Charley fermé |

Dix sons au choix pour chaque voix : Click, Woodblock, Clave, Cowbell, Rimshot, Charley fermé, Cross-stick, Bip, Clochette, Grosse caisse.

## Clave & rythmes

La clave joue un motif rythmique de référence par-dessus le clic, calé sur le tempo. On la choisit avec le bouton aux baguettes croisées de l'écran principal (tap = allumer puis rythme suivant, double tap = couper, appui long = réglages) ou dans la section Clave & rythmes ; le bouton affiche alors son nom court (3-2, Tres, Bossa…).

| Motif | Mesure | Durée du cycle |
| --- | --- | --- |
| Son 3-2, Son 2-3 | 4/4 | 2 mesures |
| Rumba 3-2, Rumba 2-3 | 4/4 | 2 mesures |
| Bossa nova | 4/4 | 2 mesures |
| Tresillo, Cinquillo | 4/4 | 1 mesure |
| Habanera | 4/4 (en doubles) | 1 mesure |
| 6/8 rumba, 6/8 son, Bembé 6/8 | 4 noires pointées | 1 mesure |

Si la signature ne colle pas au motif, elle est ajustée automatiquement et un message le signale. Pour les claves 6/8 et le bembé, la mesure passe en 4/♩. : le BPM compte alors la noire pointée.

Une rangée de cases apparaît sous les LED : les coups de clave sont plus clairs et s'allument en bleu quand ils sonnent. Sur les claves 3-2 et 2-3, on voit tout de suite de quel côté du cycle on est.

- **Son** : dix choix (Clave par défaut) et un volume séparé.
- **▶** : joue le motif une fois au tempo actuel.
- **Clave seule** : coupe le clic, ne garde que le motif.

## Backing track

Le backing joue une grille en boucle avec basse et claviers ou guitare, sans batterie, puisque c'est toi qui joues. Il suit le tempo, l'accélération et la mesure ; l'accord en cours s'affiche sous la signature (« Mesure 5 · D7 »).

Sur l'écran principal, un tap sur le bouton Backing l'allume puis passe au style suivant, un double tap le coupe et un appui long ouvre ses réglages. Allumé, il passe en bleu et affiche le nom du style.

| Style | Instruments | Grille | Suggéré en |
| --- | --- | --- | --- |
| Rock | Basse, guitare en croches étouffées, nappe | I–V–vi–IV | 4/4, impaires |
| Funk | Basse slap, guitare « chank », Rhodes | i7 / IV7 | 4/4 |
| Blues shuffle | Basse boogie, piano | 12 mesures | 4/4, 6/8, 12/8 |
| Ballade pop | Piano arpégé, nappe, basse | I–vi–IV–V | Partout |
| Reggae one drop | Basse sub, skank guitare et orgue, bubble | i–iv–v | 4/4 |
| Jazz walk | Contrebasse walking, piano | ii–V–I | 4/4, 3/4 |
| Salsa | Tumbao anticipé, montuno de piano | i–iv–V7–i | 4/4 |
| Samba | Basse façon surdo, guitare syncopée | I–V7 | 4/4 |
| Bossa nova | Contrebasse, guitare nylon | Imaj7–VI7–ii7–V7 | 4/4 |
| Bembé 6/8 | Basse, guitare sur la cloche, nappe | i7–bVII | 6/8, 12/8, 4/♩. |
| Afrobeat | Basse syncopée, guitare en doubles, orgue | i7 / IV7 | 4/4 |

Quand tu changes de signature et que le style ne colle plus, l'appli passe au plus adapté et l'annonce. Dans les réglages, les styles adaptés à la signature en cours portent une ★.

- **Tonalité** : de C (Do) à B (Si).
- **Volume** : séparé du clic.
- **Décompte d'une mesure** : une mesure de clic avant que le backing démarre.
- **Couper le clic** : seul le backing joue, les LED continuent.

Le backing se joue aussi par parties. Le bouton Basse de l'écran ajoute la basse puis passe au style suivant, et la retire d'un double tap ; backing coupé, il donne une basse seule sur le style choisi, pour jouer en duo basse-batterie. Le bouton Backing allume ou coupe l'ensemble.

Le bouton Congas allume les congas puis passe au motif suivant (Tumbao, Tumbao ouvert, Marcha simple, Bolero), chacun avec sa version 6/8 en mesure ternaire ; un appui long ouvre leurs réglages. Les congas jouent même sans backing, et leur volume se règle dans la section Backing track.

Les instruments sont synthétisés : chaque note est calculée une fois, en tâche de fond, puis rejouée comme un échantillon. C'est plus vivant qu'un simple bip, mais ça ne remplace pas un vrai groupe.

## Boîte à rythmes 808

La 808 est un séquenceur pas à pas dont la grille suit ta signature. Le bouton 808 en haut de l'écran l'allume d'un tap, la coupe d'un double tap et ouvre l'éditeur d'un appui long ; il passe en bleu quand elle joue.

### La grille

Une ligne par instrument, une colonne par pas. Le nombre de pas vaut mesures × temps × pas par temps : 7/8 sur 2 mesures avec 2 pas par croche donne 28 pas. Le début de chaque temps est marqué d'une case plus foncée, et un espace sépare les mesures. La grille défile de côté quand elle dépasse l'écran.

- **Case** : un tap = coup, deux taps = accent, trois = vide. Chaque coup ajouté se fait entendre.
- **Nom de l'instrument** : le fait entendre.
- **Mesures** : de 1 à 8. En allongeant, le motif existant est recopié dans les nouvelles mesures.
- **Pas par temps** : 1, 2, 3, 4, 6 ou 8. Il se règle tout seul quand le dénominateur change (4 en x/4, 2 en x/8, 3 en noire pointée), et les coups déjà posés sont replacés au bon endroit dans le temps.

Pendant la lecture, une colonne encadrée suit le pas en cours. Les modifications s'entendent dès la mesure suivante.

### Sons et réglages

Onze sons synthétisés à la manière de la 808 : Kick, Snare, Clap, Charley, Charley ouvert, Tom bas, Tom médium, Tom aigu, Rim, Cowbell, Cymbale. Comme sur la vraie machine, le charley fermé coupe le charley ouvert.

- **Volume** de la 808.
- **Swing** : retarde un pas sur deux ; vers 33 %, on obtient un shuffle ternaire. Il n'agit que si le nombre de pas par temps est pair.
- **Couper le clic** : la même option que dans Backing track.
- **Tout effacer**.
- **Préréglages** : Rock, Disco, Funk, Hip-hop, Bossa, One drop. Pensés pour le 4/4, ils s'adaptent aux autres mesures ; en choisir un allume la 808.

### Mes rythmes

Les rythmes composés se gardent dans une liste déroulante de l'éditeur 808.

- **Enregistrer** : donne un nom (ex. « Songo 7/8 ») et touche Enregistrer le rythme. Sans nom, il s'appelle Rythme 1, Rythme 2… Un nom déjà pris remplace l'ancien rythme.
- **Recharger** : choisis-le dans la liste. Le rythme revient avec sa mesure, son nombre de mesures, ses pas par temps, ses accents et son swing ; si la signature en cours est différente, elle passe à celle du rythme. La 808 s'allume.
- **Supprimer** : choisis le rythme dans la liste, puis Supprimer.

La liste est gardée dans le navigateur et incluse dans le fichier de réglages et dans Copier les réglages ; un import ajoute ses rythmes à ceux déjà présents.

## Table de mixage

La table de mixage règle le volume de chaque piste séparément, pendant que tout joue. On l'ouvre avec le bouton à trois curseurs en haut de l'écran.

| Piste | Ce qu'elle contient | Plage |
| --- | --- | --- |
| Clic | Tous les sons du métronome (temps, accents, subdivisions) | 0 à 150 % |
| Clave | Le motif de clave | 0 à 100 % |
| Basse | La basse du backing, ou la basse seule | 0 à 150 % |
| Claviers | Piano, Rhodes, orgue, guitare et nappes du backing | 0 à 150 % |
| Congas | Le tumbao ou le motif 6/8 | 0 à 100 % |
| 808 | La boîte à rythmes | 0 à 100 % |
| Réverb | La quantité de salle sur le backing et les congas | 0 à 200 % |
| Général | Toute la sortie | 0 à 100 % |

- **Vu-mètre** à gauche de chaque curseur : vert, puis jaune et rouge près du maximum. Il bouge pendant la lecture.
- **M** coupe la piste.
- **S** (solo) ne garde que les pistes en solo ; plusieurs solos peuvent être actifs en même temps.
- **Réinitialiser** remet les nouvelles pistes à 100 % et enlève tous les M et S.

Les curseurs Clave, Congas, 808 et Général sont les mêmes que ceux des sections correspondantes : bouger l'un bouge l'autre. Le volume du backing dans sa section agit en plus, sur Basse et Claviers ensemble.

## Entraînement

Deux outils de la section Entraînement travaillent l'endurance et le tempo intérieur ; ils se combinent entre eux et avec tout le reste.

- **Accélérer** : ajoute N BPM toutes les M mesures jusqu'à un tempo maximum. Exemple : +2 BPM toutes les 4 mesures, de 100 à 140, soit 80 mesures de montée progressive. Le backing et la 808 suivent.
- **Mesures fantômes** : joue X mesures puis en coupe Y. Le clic, la clave et la 808 se taisent ; le backing continue et les LED aussi, avec « Silence » affiché sous la signature. Tu vérifies si tu retombes pile sur le 1 au retour du son.

Un bon point de départ pour les mesures fantômes est 3 jouées, 1 muette, puis 2/2, puis 1/3 quand c'est stable.

## Play along

Le micro du téléphone écoute tes coups de caisse claire (ou de pad) et l'appli mesure leur écart avec les clics, au casque. Le bouton cible de la rangée sous le tempo, en mode Full : tap = écouter (et lancer le métronome), tap pendant l'écoute = nouvelle série, double tap = arrêter, appui long = réglages.

1. **Calibration, une seule fois** : pose un écouteur du casque contre le micro, touche Calibrer et reste silencieux 4 secondes. L'appli joue 8 bips et mesure le retard total sortie casque + micro. À refaire seulement en changeant de casque ou de téléphone ; éviter le Bluetooth, dont le retard varie.
2. **Jouer au casque** : le micro ne doit entendre que la caisse claire.
3. **Lire le résultat** : chaque LED se souligne en vert (dans la tolérance), orange (jusqu'au double) ou rouge ; sous la signature s'affichent le décalage moyen et la régularité, par exemple « +8 ms · ±11 ms » (+ = en retard, − = en avance).

L'appui long donne le détail : nombre de coups, part dans la tolérance, tendance (presser ou retenir), coups hors grille, et décalage par temps ou par subdivision. On y règle aussi la sensibilité du micro, avec un vu-mètre, et la tolérance : ±10 ms exigeant, ±20 ms, ±35 ms débutant.

### Exercice MIDI

Dans les réglages du play along, **Charger un MIDI…** prend un fichier .mid du téléphone (export MuseScore, Groove Scribe…). L'appli garde la caisse claire (notes 38 et 40), ou toutes les notes s'il n'y en a pas, et reprend la mesure et le tempo du fichier ; tu peux ensuite changer le tempo pour travailler lentement. Le fichier reste chargé d'une séance à l'autre ; Retirer revient à la comparaison aux clics.

- **Tap sur la cible** : une mesure de décompte, puis l'exercice. Sous la signature s'affiche « Mesure 12/48 ».
- **Une seule grosse LED** remplace la rangée de temps et clignote à chaque coup : vert = juste (dans la tolérance), orange = en avance, violet = en retard. Rien ne s'allume pour une note manquée.
- **L'oreille** à côté de la LED fait entendre l'exercice dans le casque (caisse claire 808, accents compris) ou, barrée, seulement le clic. Même réglage dans les réglages du play along.
- **À la fin**, le métronome s'arrête et les réglages s'ouvrent sur le résumé : justes, en avance, en retard, manqués, en trop, et les mesures à retravailler.

Les mesures fantômes restent comptées : c'est le meilleur test du tempo intérieur. Le micro ne fonctionne pas dans la page claude.ai, qui le bloque : il faut ouvrir le fichier Metronome.html ou une copie publiée sur une adresse https.

## Sauvegarde

Les réglages s'enregistrent tout seuls dans le navigateur, à chaque changement et quand on quitte la page ; la section Sauvegarde du mode Full permet en plus de garder des profils et de choisir un fichier de sauvegarde.

L'option **À l'ouverture** choisit ce que l'appli affiche au démarrage :

| Choix | Au démarrage |
| --- | --- |
| Mini (par défaut) | Interface mini, avec les derniers réglages |
| Reprise | Exactement la dernière session, mode Full compris |
| Profil | Le profil choisi dans la liste, rechargé à chaque ouverture ; les changements faits pendant une session ne le modifient pas |

- **Profils** : donne un nom (ex. « Salsa 95 ») et touche Enregistrer. Le profil garde tout : tempo, signature, accents, sons, backing, clave, congas, rythme 808, mixage. Un tap sur son nom le recharge, × le supprime.
- **Choisir l'emplacement…** : sur ordinateur avec Chrome ou Edge, en ouvrant le fichier `Metronome.html`, tu choisis où enregistrer le fichier `metronome-reglages.json`. Il est ensuite mis à jour automatiquement à chaque réglage. À la réouverture, le bouton Réactiver redonne l'autorisation d'écrire.
- **Ailleurs** (téléphone, Firefox, Safari) : le même bouton télécharge le fichier de réglages ; le navigateur demande où l'enregistrer ou le range dans Téléchargements, selon ses réglages.
- **Charger un fichier…** : recharge un fichier de réglages, depuis n'importe quel appareil.
- **Copier / Coller les réglages** : transfère tout par le presse-papiers, par exemple vers un autre appareil par message.

Dans la version en ligne, le bouton devient « Enregistrer le fichier de réglages… » : l'appareil demande où enregistrer, mais le fichier n'est pas mis à jour automatiquement ensuite. La sauvegarde automatique dans un fichier choisi demande le fichier `Metronome.html` ouvert dans Chrome ou Edge sur ordinateur.

## Usages atypiques

En combinant accents, note du clic, volumes et mesures fantômes, le métronome devient un outil de travail du placement bien au-delà du clic régulier.

| Usage | Réglage |
| --- | --- |
| Clic sur 2 et 4 seulement (feeling jazz, swing) | 4/4, LED 1 et 3 en muet, LED 2 et 4 en accent |
| Clic uniquement sur les contretemps (ska, reggae, travail du « et ») | Subdivision croches, volumes Premier temps et Temps à 0, le « et » seul reste audible |
| Hémiole 2 contre 3 | 3/4, clic à la noire pointée : 2 clics réguliers sur 3 noires |
| Tresillo comme pulsation (3+3+2) | 4/4, clic à la noire pointée |
| Changement d'unité de battue, façon modulation métrique | Passer de 4/4 à 4/♩. au même BPM : la mesure s'allonge de moitié, l'unité de battue devient pointée |
| Phrases de 8 mesures | 32/4, seule la LED 1 en accent, les autres en faible : un repère toutes les 8 mesures de 4/4 |
| Contrôle du placement à très bas tempo | 30 à 40 BPM avec doubles ou sextolets, le clic devient une grille fine |
| Test du tempo intérieur | Mesures fantômes 1 jouée / 3 muettes, clave ou backing coupés pendant le silence |
| Clic « humain » avec swing | 808 avec seulement le charley en doubles, accents sur les croches, swing 25 à 33 % |
| Jouer avec un groupe sans clic | Backing + Couper le clic, la clave en option pour rester calé en latin |
| Trouver le tempo d'un morceau | Taper TAP sur le morceau qui passe, le BPM s'affiche après quelques frappes |
| Carnet de grooves | Programmer un pattern de 2 à 4 mesures dans la 808, le jouer, puis le reprendre de mémoire en mesures fantômes |

En dehors de la musique, le même outil cadence n'importe quelle activité répétitive : une cadence de course autour de 170–180 pas par minute, un rythme de respiration lent (20 BPM, le minimum, avec par exemple 4 temps et un accent au début de chaque cycle), ou des exercices de diction et de lecture rythmée.

## Astuces et limites

- **Sur iPhone**, le bouton silencieux coupe le son des pages web : désactive-le avant de lancer.
- **Écran allumé** : l'appli demande au téléphone de ne pas mettre l'écran en veille pendant la lecture, quand le navigateur le permet.
- **Réactivité** : le son est préparé 0,25 s à l'avance pour encaisser un téléphone occupé ; un réglage changé en cours de jeu s'entend donc avec ce léger délai, et la plupart s'appliquent à la mesure suivante.
- **Premier lancement d'un style** : les notes du backing sont calculées en tâche de fond au choix du style ou à START ; laisse une ou deux mesures au premier lancement.
- **Hors ligne** : le fichier `Metronome.html` fonctionne sans connexion, seules les polices d'écran sont remplacées par celles du système.
- **Réglages séparés** : la page en ligne et le fichier, ou deux navigateurs, gardent chacun leurs propres réglages et grooves 808.
- **Sons** : tout est synthétisé en direct, aucun échantillon enregistré ; le rendu reste celui d'un instrument d'étude.

## Crédits

- **Polices** : [Big Shoulders Display](https://fonts.google.com/specimen/Big+Shoulders+Display) et [Archivo](https://fonts.google.com/specimen/Archivo), chargées depuis Google Fonts, sous licence SIL Open Font License.
- **Sons** : tous synthétisés dans le navigateur (Web Audio), sans échantillon externe.
- **Rythmes** : les claves, tumbaos et autres motifs sont des rythmes traditionnels du domaine commun.
- **Développement** : Thierry, avec l'aide de Claude (Anthropic).
