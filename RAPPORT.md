# Rapport · Projet TP dirigé LocaPro

**Étudiant :** <login> 

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL |cases vides (%)": 82.1 + nombre de jointure pour 3 critère: 3| le modèle fixe de colonnes ne suit pas des attributs variables : cases vides en table large, jointures multipliées en EAV (explication plus détaillé à la fin du code de étape1)| un document porte ses propres champs, sans colonnes vides ni jointures par critère |
| 2 | MongoDB | location atomique : locations confirmées pour 10 unités : 10, pour 32 clients, p95 (ms) : 9.181 + débit (par s) : 7880 | le temps de réponse augmente avec le nombre de clients et le débit stagne à un moment donné à cause du travail répetitif de chercher en mémoire des fiches inchangés (explication plus détaillé à la fin du code de étape2)|Redis évite le travail que chaque lecture refait avec un cache et permet l'usage de panier éphémère|
| 3 | Redis |MongoDB avec 16 clients p95 (ms)': 8.033, cache avec 16 clients p95 (ms)': 2.371, la durée d’un tarif périmé (cache de 10 s): 10.0, un an d'historique en mémoire (Go)": 413 |tout doit tenir en mémoire sur une machine (413 Go contre 8 Go), et le cache peut servir un tarif périmé pendant toute sa durée de vie. (explication plus détaillé à la fin du code de étape3)| Il faut une base qui écrit sur disque, répartit les données sur plusieurs machines et les copie d'où l'usage de Cassandra|
| 4 | Cassandra | ONE répond (3.528 ms), QUORUM  répond (4.746 ms), ALL ÉCHEC (Unavailable) |Avec une seconde table partitionnée par équipement, on a un gain de ×7,8 qui se paie par une double écriture de chaque événement, 100 000 lignes dupliquées (le double de place disque) et par la charge de maintenir les deux tables cohérentes. | Cependant pour repondre à « les clients qui ont loué cet équipement ont aussi loué »  sans jointure demande deux tables écrites en double et un code applicatif qui fait les lectures en chaîne puis compte les résultats, ce qui est lourd (une lecture par client) : c'est cette limite qui justifie le passage à Neo4j, où l'on suit directement les liens.|
| 5 | Neo4j |2 sauts: Cypher (9.31 ms) et SQL (91.998 ms), 3 sauts: Cypher (38.113) et SQL (2095.437 ms), équipements pour la terrasse introuvables par le nom': 337 | L'écart relatif entre SQL et Cypher dépend fortement de la popularité de l'équipement. il passe de 7,8× pour l'équipement très loué à 18,8× pour l'équipement peu loué. Cependant le graphe n'arrive pas a deviner qu'un objet est pertinent s'il n'a ni le mot exact cherché, ni un lien avec ce que le client a déjà loué donc il balaye pas toutes les données, même les pertinentes. (explication plus détaillé à la fin du code de étape5)| On passe à une recherche vectorielle pour des retrouver des items celon leurs sens sémantique au lieu de se fier aux mots employés.|
| 6 | pgvector | le rappel@10 monte avec `ef_search` (0,367 à 10, 0,479 à 20, 0,55 à 40, 0,592 à 80, 0,70 à 160, 0,796 à 320) alors que la médiane reste entre 2,7 et 4,1 ms. Aucun réglage n'atteint 0,95 : on retient 320. Qualité (MRR) : Mots-clés (Mots: 1.0, Sens: 0.5, Fusion: 1.0), Intention (Mots: 0.62, Sens: 0.52, Fusion: 0.75) et Référence (Mots: 1.0, Sens: 0.0, Fusion: 0.88)|Le sens perd les références exactes, et l'index HNSW est approché : le rappel@10 plafonne à 0,796 même avec ef_search = 320, donc aucun réglage n'atteint 0,95. (explication plus détaillé à la fin du code de étape6)| les mots gagnent sur ce qui est nommé, la fusion sur l'intention (0,75 contre 0,62 et 0,52). Aucune base ne fait tout : on les combine, il faut donc les faire travailler ensemble sur une même location |
| 7 | Assemblage | une location de deux articles sur quatre bases coûte 62,2 ms (médiane) en version directe et 70,3 ms en version fiable, soit environ 13 % de plus pour la boîte d'envoi. Lors d'une panne du graphe pendant les 7 dernières locations sur 20, la location directe fait voir 7 erreurs au client alors que ses réservations sont passées, et laisse 24 désaccords entre les bases. La location fiable ne montre aucune erreur (0 sur 20) : 7 événements restent en attente et 35 désaccords existent pendant la panne, puis 0 après le rattrapage de propager(), qui prend 409,1 ms.|Avec une panne de 3, 7 puis 15 locations, il reste respectivement 3, 7 et 15 événements en attente, et propager() les rattrape en 82,8 ms, 196,9 ms et 756,8 ms, sans aucune erreur vue par le client ni incohérence après rattrapage. Aucune transaction ne couvre les quatre bases, donc une panne au milieu d'une location les laisse en désaccord. La boîte d'envoi n'assure que la cohérence à terme : tant que la panne dure, et jusqu'au rattrapage, les autres bases ignorent la location.| Aucune base ne fait tout, et leur assemblage a un coût mesuré (+13 % par location) et une cohérence seulement à terme. Il faut donc choisir pour chaque donnée la base, les copies et le niveau de garantie que justifie une mesure. |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
 Les couples (R, W) qui garantissent de relire la dernière écriture sont ceux où R + W > 3, soit (1,3), (2,2), (2,3), (3,1), (3,2) et (3,3), le plus courant étant (2,2) avec `QUORUM` en lecture et en écriture, car il tolère une panne. 

- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?
Avec N = 3, `QUORUM` exige 2 réponses sur 3 : si un nœud tombe, il en reste 2 et la lecture réussit, alors que `ALL` exige les 3 réponses et échoue dès qu'un nœud manque.

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
PostgreSQL passe en premier car s'il refuse la réservation (parc insuffisant), rien n'est écrit ailleurs et il n'y a rien à défaire dans trois autres bases. L'événement est écrit dans la même transaction que la réservation pour que « réservée » et « à propager » soient vrais ensemble ou faux ensemble : sans cela, un plantage entre les deux perdrait la trace de ce qu'il reste à faire.

- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
 Pendant la panne du graphe, avec la location directe, le client voit une erreur pour 7 locations sur 20 alors que ses réservations sont passées, et 24 incohérences subsistent (locations absentes de Cassandra et du graphe, classement faux, fiches périmées). Avec la location fiable, il ne voit aucune erreur (0 sur 20) : 7 événements restent en attente et les incohérences atteignent 35 pendant la panne, puis tombent à 0 après un rattrapage de 409 ms. 

- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
Chaque effet est rejouable car l'appliquer deux fois donne le même résultat : supprimer une clé de cache, l'`INSERT` Cassandra qui écrase la ligne de même clé et le `MERGE` du graphe qui ne recrée pas une relation existante sont idempotents, et le classement Redis est protégé par un marqueur d'événement (script Lua atomique) ; sans cela, une reprise compterait deux fois et fausserait le classement. 

- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?
La boîte d'envoi garantit la cohérence à terme : aucun événement n'est perdu et les bases s'accordent une fois le graphe revenu. Elle ne garantit pas quand : une recommandation peut ignorer une location pendant toute la durée de la panne, plus le temps de rattrapage, qui croît avec le nombre d'événements en attente (de 83 ms pour 3 à 757 ms pour 15). Enfin, une transaction unique sur les quatre bases (validation à deux phases) est écartée : Redis, Cassandra et Neo4j ne savent pas « préparer » une transaction, une seule base en panne bloquerait toute location, et la latence augmenterait, alors que la boîte d'envoi laisse PostgreSQL valider seul pour un surcoût faible (70,3 ms contre 62,2 ms par location).

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | PostgreSQL | 1 (source de vérité, fait foi) | Transaction « tout ou rien » et contrainte `quantite >= 0` : aucune surréservation | Table large : 82,1 % de cases vides ; 10 locations confirmées pour 10 unités avec 50 clients simultanés |
| Catalogue des équipements | MongoDB | 1 document par équipement, copié depuis PostgreSQL | Mise à jour atomique du parc (`$inc` avec condition) ; lecture d'un bloc | Un document porte ses propres attributs, sans cases vides ni jointures (3 jointures en EAV pour 3 critères) |
| Panier | Redis (hash) | 1 (éphémère, non répliqué) | Expiration après 30 min ; perte acceptable | Données éphémères qui encombrent MongoDB ; Redis les efface seul |
| Cache des fiches, équipements les plus loués | Redis (cache avec expiration, sorted set) | 1 copie en cache de la fiche MongoDB ; le classement se reconstruit depuis PostgreSQL | Cohérence à terme : tarif périmé au plus pendant la durée du cache (10,0 s mesurés pour 10 s) | À 16 clients, p95 de 2,4 ms contre 8,0 ms pour MongoDB, et 14 415 contre 5 003 lectures/s |
| Historique de navigation | Cassandra | 3 nœuds (N = 3) | `QUORUM` : survit à la panne d'un nœud (4,7 ms), alors que `ALL` échoue | Un an d'historique représente 413 Go, contre 8 Go de mémoire sur la machine : trop pour Redis |
| Recommandations | Neo4j | 1 graphe, alimenté depuis PostgreSQL par la boîte d'envoi | Cohérence à terme (en retard pendant une panne, rattrapée ensuite) | 2 sauts : 9,3 ms contre 92,0 ms en SQL ; 3 sauts : 38,1 ms contre 2 095,4 ms |
| Recherche (mots et sens) | PostgreSQL : plein texte et pgvector (HNSW) | 1 index vectoriel (vecteurs fournis) | Approchée : rappel@10 de 0,796 au mieux ; les mots garantissent les références exactes | MRR sur la référence : mots 1,0, sens 0,0, fusion 0,88 ; sur l'intention : fusion 0,75 contre 0,62 et 0,52 |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :** 

le premier point de rupture serait la chaîne PostgreSQL, `propager()`. Toutes les réservations passent par un seul PostgreSQL qui fait foi, et la propagation vers les trois autres bases se fait événement par événement : 756,8 ms pour 15 événements, soit environ 50 ms chacun. Une location directe coûte déjà 62 ms. À cent fois plus de locations, `propager()` ne tiendrait plus le rythme : les événements s'accumuleraient et les recommandations, l'historique et le classement prendraient un retard qui ne se rattrape plus. Ce retard est le coût de la cohérence à terme que nous avons choisie. Sur PostgreSQL, les équipements très demandés concentreraient les `UPDATE` du parc sur les mêmes lignes. Viendrait ensuite Redis, dont les 1 Go de mémoire (`maxmemory`) et le serveur unique, non répliqué, limitent le cache et les paniers. MongoDB, lui, saturait déjà à 16 clients (7 880 lectures/s, p95 de 9,2 ms à 32 clients), et le cache ne le protège que tant qu'il tient en mémoire. Cassandra et Neo4j, conçus pour être répartis ou rapides sur les liens, casseraient en dernier.
