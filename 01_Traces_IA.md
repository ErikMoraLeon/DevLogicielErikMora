# Habitudes · 01 — Traces d’utilisation de l’IA

Erik Mora León · M1 Sciences cognitives · Développement logiciel

- [`Traces_IA_Habitudes`](#doc-002)
- [`Conception_initiale/07_Traces_IA.pdf`](#doc-001)

---

<a id="doc-002"></a>

# Habitudes • De l’idée au prototype

**Erik Mora León | M1 Sciences cognitives | Université de Lorraine · IDMC**  
Développement logiciel · Traces d’utilisation de l’intelligence artificielle  
**Analyse des besoins, conception logicielle, développement et tests**  
Octobre – décembre 2026 · 18 décembre 2026 · Édition enrichie avec les obstacles et leurs corrections

**Mon point de départ** — Je viens de la psychologie. Quand une personne laisse une case vide, je sais que je ne peux pas en conclure qu’elle a répondu « non ». Comment garder cette distinction dans une application qui affiche un calendrier et attribue des points ? Pour suivre cette question jusqu’au bout, je vais prendre un exemple très simple, celui d’une personne qui veut lire régulièrement en français.

> **Nature du dialogue.** Erik et ChatGPT reprennent les décisions du projet sous forme de conversation pédagogique reconstituée. Erik a conduit l’analyse des besoins et la conception avec l’aide de ChatGPT. Un collègue a réalisé le développement et les tests avec Codex. Le dialogue explique ce travail à partir des documents et des échanges disponibles. Les relances, les exercices et les répétitions de soutenance ont été ajoutés pour rendre le raisonnement accessible. Les citations originales sont signalées explicitement.

**Comment lire les dates** — Les sections 01 à 45 présentent le projet initial et les 17 pièces consolidées le 6 décembre. Les passages de relecture signalent les évolutions ultérieures. Les sections 46 à 58 suivent les échanges techniques du 8 au 13 décembre. Les références aux conversations et aux lignes de cette seconde partie renvoient à `TRANSCRIPT_GRAVL_HABITOS(1).md`. Les questions métier y sont reformulées en langage courant puis accompagnées de leur repère technique.

<a id="sommaire"></a>

## Comment utiliser cette édition

- **Pour suivre les essais et les corrections**, ouvrir le [parcours des vingt scènes](#incidents) ou le [laboratoire de vérification](#labo).
- **Pour suivre une décision**, commence par le problème, puis cherche les codes BF et US. La [matrice de vérification](#couverture) renvoie aux preuves d’exécution V01 à V27.
- **Pour apprendre à lire le programme**, suis [la case cochée du formulaire à la base](#pasapas), puis [la correction de quatorze à dix points](#v07).
- **Pour préparer une démonstration**, compare [la règle initiale et la règle livrée](#versions), puis distingue [les essais exécutés](#validation) des [séances d’usage proposées](#usage).

Les ateliers supplémentaires sont des explications construites lors de cette édition. La nouvelle exécution des tests est une vérification technique effectuée pour ce document. Les dialogues ne sont pas attribués mot pour mot aux conversations d’origine.

## Sommaire

### Étape 1 · Analyse des besoins

1. [Formuler le problème avant de dessiner l’application](#idee)
2. [Préparer le questionnaire et relire les 16 variables](#questions)
3. [Refaire l’analyse descriptive et vérifier la provenance des données](#analyse)
4. [Passer des besoins aux 14 User Stories et aux tests prévus](#besoins)

### Étape 2 · Conception logicielle

5. [Comprendre ce que l’IA a proposé et ce qu’Erik a validé](#choix)
6. [Lire les trois vues C4 et le modèle de données](#conception)
7. [Reprendre les 15 décisions d’architecture](#adr)
8. [Calculer les points et les niveaux sur papier](#xp)
9. [Dérouler les trois séquences et préparer la suite](#suite)
10. [Retrouver les 17 pièces et répéter la soutenance](#sources)

### Étape 3 · Développement et intégration

11. [Du cahier des charges aux écrans · 46 à 52](#besoin)
12. [Les 76 questions métier · 53 et 54](#metier)
13. [Lancement, enregistrement et tests · 55 et 56](#tests)

### Étape 4 · Tests et validation

14. [Lire le résultat et les 27 scénarios](#validation) · [Métier](#vm) · [HTTP et HTML](#vh) · [PostgreSQL](#vp)
15. [Les huit contrôles complémentaires, la couverture et les essais à prévoir](#limites)
16. [Soutenance, glossaire et bilan · 57 et 58](#fin)
17. [Annexe · Extraits originaux en anglais et sources](#extraits)

**Navigation rapide** — [Données du questionnaire](#croisement) · [Modèle sur papier](#papier) · [Code commenté](#pasapas) · [Contrat OpenAPI](#contrat) · [Couverture par besoin](#couverture) · [Évaluation future](#usage)

**Pour suivre une décision de bout en bout** — Le premier geste de lecture apparaît dans la [définition du besoin](#idee), puis dans les [critères d’acceptation](#besoins). Le [calcul sur papier](#xp) révèle une difficulté du premier barème. La [comparaison des versions](#versions) explique la correction. Les [tests du prototype](#tests) montrent comment contrôler le résultat.

<a id="incidents"></a>

## Parcours des corrections

**Erik** — J’ai du mal à raconter ce qui s’est passé entre le moment où j’ai formulé une idée et celui où j’ai vu le résultat. Quand je regarde le dossier terminé, tout semble avoir fonctionné du premier coup.

**ChatGPT** — Prenons deux erreurs qui portent le même numéro, 409. Dans [le premier cas](#d17), corriger la règle permet de revenir sur une ancienne réponse. Dans [le deuxième](#d18), modifier la règle aurait autorisé deux objectifs portant le même titre. Il fallait changer les données préparées pour le test. Si tu peux expliquer ce qui t’a permis de faire la différence, tu sais déjà raconter une partie importante du projet.

**Erik** — Et pour les moments dont je n’ai pas gardé de message ?

**ChatGPT** — On peut refaire le raisonnement sur un exemple. Chaque scène indique ce qui lui sert de point de départ. Dans une scène documentaire, la source atteste le problème ou le changement. Les répliques sont reconstituées. Dans un exercice, l’erreur est inventée pour examiner un risque précis. Les quatre reproductions R1 à R4 ont été effectuées pour cette édition sur des copies de la version livrée. Elles reproduisent un symptôme du journal sans reconstituer tout l’environnement de décembre.

| Étape | Scène | Point de départ |
|---|---|---|
| Besoins | [D01 · La solution que j’avais choisie avant de connaître le problème](#d01) | Exercice reconstitué |
| Besoins | [D02 · Une réponse impossible à interpréter](#d02) | Évolution documentée |
| Besoins | [D03 · Quand deux noms de fichiers donnent une fausse impression de confirmation](#d03) | Correction documentaire |
| Besoins | [D04 · L’erreur que mon tableur ne signale pas](#d04) | Exercice reconstitué |
| Besoins | [D05 · Un critère qui permettait de réussir sans rendre le service attendu](#d05) | Relecture des pièces 04 à 06 |
| Conception | [D06 · J’avais mis ChatGPT dans le trajet de toutes les lectures](#d06) | Exercice de dessin |
| Conception | [D07 · Une mauvaise correction qui effaçait encore plus d’informations](#d07) | Exercice sur papier |
| Conception | [D08 · Le jour où une décision explicite et une simple proposition ont changé de place](#d08) | Rectification documentaire |
| Conception | [D09 · Une correction juste sur une séance, injuste sur plusieurs semaines](#d09) | Exercice de conception |
| Conception | [D10 · Le sens du mot « archiver » a changé entre deux versions](#d10) | Divergence documentée |
| Développement | [D11 · La fenêtre prévue et la page réellement démontrée](#d11) | Évolution documentée |
| Développement | [D12 · « No matching distribution » ne disait pas tout](#d12) | Incident documenté |
| Développement | [D13 · Le serveur ne démarre pas, puis une page s’ouvre](#d13) | Incident documenté |
| Développement | [D14 · Une erreur JSON qui commence dans Make](#d14) | Incident documenté |
| Développement | [D15 · Une commande terminée avec succès qui contient pourtant une erreur](#d15) | Incident documenté |
| Tests | [D16 · Un test annoncé alors qu’aucune règle métier n’avait encore été examinée](#d16) | Incident documenté et reproduit sur copie |
| Tests | [D17 · Premier conflit 409, une ancienne réponse devenue impossible à corriger](#d17) | Incident documenté et reproduit sur copie |
| Tests | [D18 · Deuxième conflit 409, la règle avait raison et le scénario était mal préparé](#d18) | Incident documenté et reproduit sur copie |
| Tests | [D19 · Le refus était attendu, mais la page d’erreur ne revenait pas correctement](#d19) | Incident documenté |
| Tests | [D20 · Pourquoi le bouton de retour empêchait toute la page de s’ouvrir](#d20) | Incident documenté et reproduit sur copie |

**Pour vérifier ce qu’un test détecte vraiment**, suivre les [onze expériences sur copies](#labo). Pour une lecture courte, commencer par [les deux tests qui restent verts](#l02), [la pénalité invisible dans le solde](#l09) et [les deux liens qui provoquent le même message](#l11).

[Retour au sommaire](#sommaire)

<a id="idee"></a>

## I · Avant d’écrire une seule ligne de code

### 01 — Je sais décrire mon problème, mais par où commencer ?

*Repères · Premiers échanges du projet, fiche personnelle de novembre, rapport 01.*

**Erik** — J’aimerais construire une application pour m’aider à tenir mes habitudes. Je pense déjà à un calendrier, à une alarme et à une sorte de récompense. Est-ce qu’il faut que j’apprenne à programmer ces trois choses avant de savoir si mon idée est possible ?

**ChatGPT** — Faisons une expérience. Je retire le calendrier, le téléphone et les récompenses. Quel problème te reste-t-il demain matin ?

**Erik** — Je commence souvent avec beaucoup d’envie. Je prépare mes affaires, je décide de changer plusieurs choses et, au bout de quelques jours, je commence à manquer des séances. Le problème, c’est de continuer quand l’envie du début est passée.

**ChatGPT** — Tu viens de formuler une difficulté que l’on peut étudier. Maintenant, imagine deux personnes. La première oublie son livre à la maison. La seconde a le livre devant elle, mais l’idée de devoir lire cinquante pages la décourage. Est-ce que la même alarme va les aider toutes les deux ?

**Erik** — Peut-être pas. Pour la première, il faudrait même lui rappeler de prendre le livre avant de partir. Pour la seconde, je pourrais proposer de lire une seule page.

**ChatGPT** — Tu as distingué l’obstacle, l’aide que tu imagines et la fonction qui pourrait la fournir. Dans l’analyse des besoins, on garde cette distinction assez longtemps pour ne pas choisir trop tôt une solution.

**Erik** — J’essaie de l’écrire pour mon rapport. Des personnes veulent acquérir une habitude ou réduire un comportement. Elles commencent, mais elles ont du mal à maintenir leurs efforts dans le temps. J’aimerais comprendre où ça bloque et ce qu’une application pourrait leur permettre de faire.

**ChatGPT** — C’est une bonne base de travail. La trace antérieure relie cette formulation au choix C sur le problème central. On peut en tirer deux parcours à étudier, commencer une action et réduire un comportement. On va garder les deux jusqu’à la fin pour éviter de concevoir une application qui ne sait traiter que le premier.

**Note de méthode** — Les lettres C pour le problème, B pour le public et A pour le parcours viennent de la reconstitution antérieure des choix de cadrage. Elles appartiennent à des questions distinctes. Elles n’ont aucun rapport avec les six options techniques retenues en décembre.

### 02 — D’où vient exactement Habitudes ?

**Erik** — Au début, j’avais aussi parlé d’un agent conversationnel. Qu’est-ce que je dois raconter pour que l’on comprenne le chemin sans avoir l’impression que je présente plusieurs projets en même temps ?

**ChatGPT** — Tu peux dire qu’en octobre tu explorais différents sujets. L’un portait sur la manière dont une personne pouvait préciser elle-même une émotion pendant un échange. L’idée des habitudes a donné lieu à un autre projet. Elle mettait l’accent sur les actions déclarées, leur répétition et la possibilité de les partager. Pour le dossier Habitudes, c’est cette évolution qui nous intéresse.

**Erik** — Dans les travaux dirigés, j’avais déjà manipulé des questionnaires. Est-ce que je peux reprendre les résultats de mes premiers tests ?

**ChatGPT** — Garde la méthode apprise en TD. Tu as appris à vérifier les informations reçues et à te demander ce qu’une fonction doit renvoyer. Les programmes et les résultats de tests d’OpenStudy concernent un autre système. Ils n’établissent rien sur le fonctionnement d’Habitudes.

**Erik** — Je vois. Je peux reprendre l’habitude de préciser un résultat attendu avant de lancer un essai, mais je dois choisir des exemples de lecture, de marche ou de téléphone.

**ChatGPT** — Oui. Et tu peux distinguer trois personnes. Le professeur évalue ton dossier. Toi, tu es le premier utilisateur envisagé pour le prototype individuel. Le public futur se définit par la difficulté rencontrée. Ces rôles n’impliquent pas les mêmes besoins.

#### Atelier · Distinguer une difficulté, une préférence et une demande de logiciel

**Erik** — Je me rends compte que je commence souvent par la réponse. J’ai dit « il me faut une alarme » avant de savoir à quel moment je laisse tomber. Si je veux refaire l’analyse correctement, quelle est la première chose à écrire sur une feuille ?

**ChatGPT** — Prends un moment précis où tu avais l’intention de faire quelque chose. Pour l’exercice, nous allons inventer une scène. À 19 h 30, tu sors de cours. À 20 h 15, tu rentres. Tu avais prévu une séance de sport de quarante minutes. À 21 h, tu regardes l’heure et tu décides de reporter. Quelle partie de cette histoire pourrait être observée par quelqu’un d’autre ?

**Erik** — Les horaires, le fait que j’avais préparé mon sac et que je n’ai pas fait la séance. Si j’écris « j’ai été paresseux », j’ajoute une interprétation.

**ChatGPT** — Garde cette prudence quand on passe de la scène à l’application. Une personne peut avoir préparé son sac et découvert que la salle était fermée. Une autre peut avoir réalisé quelques exercices chez elle. Une troisième peut avoir fait la séance et oublié de la déclarer. Si l’écran ne connaît que « aucune validation », il ne permet pas de retrouver la cause.

**Erik** — Alors mon premier document pourrait être une feuille avec ce que je sais, ce que je suppose et ce qu’il me faut demander.

| Observation possible dans la scène fictive | Explications compatibles | Question qui aiderait à les départager | Conséquence possible pour le produit |
|---|---|---|---|
| Le sac est prêt et la personne reste chez elle. | Activité inaccessible, fatigue, changement d’horaire. | « Qu’est-ce qui a changé entre la préparation du sac et le moment de partir ? » | Permettre de modifier la séance ou de retenir un premier geste déjà accompli. |
| Le livre reste ouvert sur la table. | Lecture commencée, lecture interrompue, livre simplement déplacé. | « Qu’est-ce que vous avez effectivement fait après avoir ouvert le livre ? » | Définir la première étape avec un verbe que la personne comprend. |
| Le calendrier est vide pendant trois jours. | Absence de pratique, oubli de saisie, période de pause. | « Comment vous êtes-vous servi du calendrier pendant ces trois jours ? » | Distinguer déclaration négative, absence de réponse et suspension. |
| La personne coupe les alertes. | Trop de messages, mauvaise heure, action devenue automatique. | « Qu’est-ce qui vous a conduit à modifier ce réglage ? » | Donner le choix de désactiver et conserver la préférence. |

**Erik** — Je comprends maintenant le risque d’une question comme « Est-ce que l’alarme vous aiderait à être plus discipliné ? ». Elle contient déjà mon diagnostic.

**ChatGPT** — Essaie plutôt « La dernière fois que vous avez voulu faire cette action, comment vous en êtes-vous souvenu ? ». Si la personne dit qu’elle n’a rien oublié, laisse tomber la piste de l’oubli pour cet épisode. Tu peux conserver l’idée d’une alarme dans la liste des options sans l’imposer au récit.

**Erik** — L’IA pourrait me proposer vingt explications différentes. Comment est-ce que je décide lesquelles valent la peine d’être gardées ?

**ChatGPT** — Commence par les explications qui changeraient une décision concrète. Si la cause est un manque de temps, tu veux examiner le découpage de l’action. Si le problème est une saisie trop longue, tu veux examiner la fiche. Si deux explications conduisent au même premier essai, tu peux reporter leur distinction jusqu’à ce qu’elle devienne utile. Documente ce report pour éviter de présenter l’explication comme certaine.

> **Trace de méthode.** Cette scène est construite pour la relecture. Elle montre la différence entre une piste formulée avec ChatGPT et une observation recueillie auprès d’une personne. Aucun propos de participant ne lui est attribué.

<a id="d01"></a>

#### D01 · La solution que j’avais choisie avant de connaître le problème

*Exercice reconstitué · Cadrage, pièce 01*

**Erik** — Je reprends ma première phrase de travail. « Je veux une application qui me rappelle de faire du sport parce que je manque de régularité. » Je trouve qu’elle dit à la fois le problème et la solution. Qu’est-ce que tu enlèverais ?

**ChatGPT** — Je commencerais par couvrir les mots « qui me rappelle ». Maintenant, raconte-moi ta dernière occasion de pratiquer. Pour l’exercice, supposons que ton sac était prêt et que tu avais même reçu une alerte.

**Erik** — Dans ce cas, l’alarme a fait son travail. Je n’ai pas oublié. J’ai regardé l’heure et je me suis dit que ça ne valait plus la peine de sortir pour dix minutes.

**ChatGPT** — Tu fais donc face à une autre question. À partir de quelle durée estimes-tu qu’une séance compte ? Si ton application exige la totalité de l’entraînement pour accepter une réponse positive, elle risque de reproduire la difficulté que tu veux réduire.

**Erik** — Alors j’efface les rappels du projet ?

**ChatGPT** — Ce serait aller trop vite une deuxième fois. Tu viens d’identifier un cas dans lequel un rappel ne suffit pas. Reprends une autre soirée. Tu disposais d’une heure et tu as pensé à l’entraînement seulement au moment de te coucher. Quelle aide aurait eu du sens ?

**Erik** — Là, un signal envoyé plus tôt aurait peut-être été utile. J’ai pris deux événements différents et je les ai appelés tous les deux « manque de régularité ».

**ChatGPT** — Écris deux lignes dans ton cahier. Sur la première, note « j’ai pensé à l’action trop tard ». Sur la seconde, « j’y ai pensé, mais je n’ai pas commencé parce que la séance entière semblait hors de portée ». Pour chacune, ajoute la première information qui te permettrait de vérifier ton interprétation.

| Brouillon de travail | Ce qui manque pour conclure | Reformulation retenue pour l’exercice |
|---|---|---|
| « Il lui faut une alarme. » | La personne a-t-elle pensé à son action au moment voulu ? | Permettre de choisir un rappel et de s’en passer lorsque le geste est déjà bien installé. |
| « Il faut la motiver. » | Quel effort lui paraissait encore possible ? | Lui permettre de préparer et de déclarer une première étape accessible. |

**Erik** — Mon erreur a été de partir du bouton que j’imaginais. Si je reviens à l’histoire de la personne, j’obtiens une question à lui poser avant même de dessiner la page.

**ChatGPT** — Et tu obtiens un moyen de contester une suggestion de l’IA. Demande-lui un cas où son idée ne servirait à rien. Si elle propose une alarme, le cas de la personne qui a déjà reçu le signal suffit à rouvrir la discussion.

[Retour au parcours des corrections](#incidents)

### 03 — Pourquoi ne pas écrire que l’application est destinée à tout le monde ?

**Erik** — Les habitudes concernent tout le monde. En limitant le public, est-ce que je ne réduis pas inutilement l’intérêt de mon idée ?

**ChatGPT** — Prenons quelqu’un qui joue déjà du piano tous les matins depuis quinze ans et ne souhaite rien changer. S’il répond « je n’ai aucune difficulté », qu’as-tu appris sur les obstacles rencontrés par les personnes qui essaient de commencer ?

**Erik** — Pas grand-chose. J’aimerais interroger des adultes qui ont essayé de changer une habitude et qui n’ont pas réussi à maintenir ce changement.

**ChatGPT** — C’est le public décrit dans le rapport 01. Le filtre du questionnaire sert à retrouver cette expérience. Il a une conséquence importante. Si tu conserves uniquement des personnes ayant déjà rencontré cette difficulté, la proportion qui la déclare dans ce groupe ne te dira pas combien d’adultes la rencontrent dans la population générale.

**Erik** — Donc je ne peux pas commencer ma soutenance en annonçant que toutes les personnes interrogées ont des difficultés et utiliser cela comme une découverte.

**ChatGPT** — Exact. C’est une condition d’entrée dans l’analyse. On peut ensuite examiner, avec des données de collecte vérifiées, la nature des obstacles et les différences entre situations.

### 04 — Ce que je reprends de *Atomic Habits*

**Erik** — Le livre de James Clear m’a donné l’idée de partir de l’identité. Je ne veux pas simplement écrire « lire trente minutes ». J’aimerais que la personne voie à quoi ça lui sert. Comment l’expliquer sans donner un cours de psychologie ?

**ChatGPT** — Réponds à quatre questions. Qui aimerais-tu devenir ? Quel résultat te montrerait que tu avances ? Que pourrais-tu répéter ? Par quoi pourrais-tu commencer un soir difficile ?

**Erik** — J’aimerais devenir quelqu’un qui lit régulièrement en français. Finir un premier roman en français serait un résultat concret. Je pourrais lire après le dîner. Mon premier geste serait d’ouvrir le livre et de lire le premier paragraphe.

| Question posée | Réponse dans l’exemple | Mot utilisé dans Habitudes |
|---|---|---|
| Qui aimerais-je devenir ? | Une personne qui lit régulièrement en français. | Identité souhaitée |
| Qu’est-ce que je veux accomplir ? | Terminer un roman en français. | Objectif |
| Quelle action vais-je répéter ? | Lire après le dîner. | Habitude |
| Comment commencer même un mauvais jour ? | Ouvrir le livre et lire quelques lignes. | Première étape ou microhabitude |

**Erik** — Ce qui me gêne, c’est qu’on appelle aussi « identité » le nom ou l’adresse électronique de quelqu’un. Est-ce qu’on risque de demander des données personnelles pour rien ?

**ChatGPT** — Dans notre projet, « lecteur régulier » est une description choisie par la personne. Un même profil peut contenir plusieurs identités souhaitées. Cela explique pourquoi la conception distingue l’utilisateur et les identités qu’il crée. On pourra retrouver cette différence jusque dans le modèle de données.

**Erik** — J’avais aussi imaginé un programme de trente jours, avec des leçons. Si je dis que j’ai compris une leçon, est-ce déjà une réalisation ?

**ChatGPT** — Pour un parcours d’apprentissage, tu pourrais déclarer qu’une notion est comprise. Pour notre calendrier, tu dois pouvoir dire qu’un geste a eu lieu. Comprendre pourquoi une petite action aide à commencer ne permet pas de déduire que tu as ouvert ton livre. Le premier prototype se concentre sur le geste.

**Erik** — Et les deux minutes ? Est-ce que je peux dire qu’il est scientifiquement prouvé qu’au-delà ça ne marche plus ?

**ChatGPT** — Les pièces du projet ne démontrent aucun seuil scientifique. Tu peux dire que la règle du livre a inspiré une contrainte simple à comprendre et à tester. Son intérêt réel pour les personnes visées reste à étudier. Les pistes de lecture sur la mémoire et l’oubli ne justifient pas non plus de présenter un algorithme de répétition espacée comme acquis.

### 05 — Mon deuxième exemple ne rentre pas dans les mêmes cases

**Erik** — Je voudrais aussi réduire le temps passé sur mon téléphone le soir. Si j’ai réussi, je n’ai peut-être rien fait de particulier. Qu’est-ce que je coche ?

**ChatGPT** — Imaginons trois soirées. Lundi, tu as laissé ton téléphone de côté. Mardi, tu l’as consulté moins longtemps que d’habitude. Mercredi, tu n’as pas rempli la fiche. Une case intitulée « fait » pourrait signifier quoi ?

**Erik** — Si je coche « fait », on pourrait croire que j’ai utilisé le téléphone. Si je ne coche rien, on ne sait pas si je l’ai évité ou si j’ai oublié de répondre.

**ChatGPT** — C’est une raison de séparer les deux parcours. Pour la lecture, on peut décrire les gestes réalisés. Pour la réduction, on demande un bilan de la journée. À l’étape initiale, il fallait déjà pouvoir distinguer les types d’habitudes. La place du résultat partiel s’est précisée dans les règles métier suivantes.

**Erik** — Est-ce que je pourrais proposer d’ouvrir un livre au lieu de prendre mon téléphone ?

**ChatGPT** — Oui, comme action de remplacement. Mais si la personne s’est couchée sans regarder son téléphone et sans lire, elle a peut-être atteint son objectif de réduction. Rendre la lecture obligatoire effacerait ce succès.

**Exercice de conception · Deux fiches fictives**

| Ce que j’observe | Construire une habitude | Réduire un comportement |
|---|---|---|
| Question utile | Quelles étapes ai-je faites ? | Comment s’est passée la journée ? |
| Premier geste | Lire quelques lignes. | Une action de remplacement peut être proposée. |
| Difficulté de mesure | Une partie des étapes peut manquer. | Le sens de « réduire » peut varier selon la personne. |
| Silence | La séance n’est pas renseignée. | Le résultat de la journée reste inconnu. |
| Erreur à éviter | Exiger la séance entière pour reconnaître le départ. | Déduire une réussite du seul fait qu’aucune réponse n’est arrivée. |

### 06 — Pourquoi avons-nous retiré autant d’idées ?

**Erik** — Dans ma première idée, deux personnes pouvaient se suivre et se retrouver pour faire une activité. J’avais aussi pensé aux amis approuvés, aux médailles, à des images pour chaque identité et à une réflexion après une journée difficile. Je ne retrouve pas tout dans les quatorze besoins. Est-ce que nous avons perdu une partie du projet ?

**ChatGPT** — Regarde tout ce qu’une seule fonction de partage ajoute. Qui envoie la demande ? Qui accepte ? Que devient l’historique si l’amitié prend fin ? Que voit un ami lorsqu’une habitude est suspendue ? Avant même d’avoir testé la lecture du premier jour, on doit gérer les droits de plusieurs personnes.

**Erik** — Je comprends pourquoi les discussions sur les comptes et la suppression avaient pris autant de place. Je voulais répondre à tous les cas pour être sûr de ne rien oublier.

**ChatGPT** — L’étude des cas limites est utile. Elle a aussi révélé que le projet dépassait la démonstration prévue. La première simplification a gardé huit besoins centrés sur les objectifs, les habitudes, les liens, le rythme, les déclarations, l’historique, la progression et la conservation locale. Le dossier du 6 décembre les réorganise ensuite en quatorze besoins, en faisant réapparaître explicitement l’identité et les extensions mobiles.

**Erik** — Je dois donc signaler la version quand je parle de BF-01 ?

**ChatGPT** — Oui. Dans le périmètre simplifié antérieur, le premier besoin concernait les objectifs. Dans le rapport 01 du 6 décembre, BF-01 correspond aux identités. Dans ce document, les numéros BF, US et T sans autre précision renvoient à la série du 6 décembre.

**Erik** — Si on ne réalise qu’une partie de ce que j’ai imaginé, comment savoir si ce qui reste est suffisant ?

**ChatGPT** — Imagine que tu présentes le projet sans utiliser le mot « bientôt ». Tu dois pouvoir décrire un parcours utile de bout en bout. Tu crées une intention, tu la traduis en petites actions, tu déclares ce que tu as fait et tu le retrouves plus tard. Ce parcours donne un sens au prototype minimal, souvent appelé MVP.

<a id="questions"></a>

## II · Construire un questionnaire que je peux interpréter

#### Mon plan de recueil si je devais le refaire

**Erik** — Je sais que j’ai retenu un questionnaire. J’aimerais comprendre pourquoi on a aussi parlé d’entretien et de maquette. Est-ce que je dois utiliser les trois pour chaque besoin ?

**ChatGPT** — Pose-toi la question inverse. Quelle information te manque exactement ? Tu peux explorer plusieurs méthodes sans prétendre les avoir toutes appliquées. Voici trois questions sur le même bouton.

| Ma question | Démarche possible | Résultat que je pourrais conserver | Ce qui resterait inconnu |
|---|---|---|---|
| À quelle fréquence une personne dit-elle oublier son geste ? | Questionnaire sur une période définie. | Distribution des réponses après contrôle de la collecte. | La séquence exacte de la dernière journée difficile. |
| Pourquoi a-t-elle renoncé à renseigner sa séance mardi ? | Entretien centré sur cet épisode. | Description du déroulement et explications proposées par la personne. | La fréquence de cette difficulté dans l’ensemble du public. |
| Comprend-elle la différence entre « commencé » et « terminé » ? | Tâche sur une maquette, suivie d’une reformulation. | Parcours suivi, erreurs, hésitations, interprétation du résultat. | La capacité de l’outil à changer la pratique sur plusieurs mois. |

**Erik** — Si je ne peux présenter qu’une seule chose aujourd’hui, je peux donc décrire ce que le questionnaire devait explorer et garder la maquette comme moyen de vérifier une autre question.

**ChatGPT** — Oui. Le dossier distingue la préparation du questionnaire, les calculs sur le jeu disponible et la validation future de l’usage. Tu peux montrer une tâche précise prévue pour la maquette sans lui attribuer de résultats.

**Erik** — Faisons comme si je préparais un entretien. J’ai surtout peur de donner la réponse à la personne en lui expliquant ce que j’espère trouver.

**ChatGPT** — Garde un exemple de chaque formulation. Commence par une question ouverte puis choisis une seule relance selon sa réponse.

| Formulation trop dirigée | Formulation plus ouverte | Ce que je noterais sans conclure à la place de la personne |
|---|---|---|
| « Vous avez abandonné parce que l’action était trop longue ? » | « Racontez-moi la dernière fois où vous avez décidé de reporter. » | Heure, contexte et moment du changement de décision. |
| « Une petite récompense vous aurait motivé ? » | « Après avoir terminé, qu’est-ce qui vous a donné envie de recommencer, s’il y a eu quelque chose ? » | Ce que la personne cite spontanément et ce qu’elle ne cite qu’après relance. |
| « Le calendrier est assez clair, non ? » | « Que pensez-vous qu’il s’est passé mercredi en regardant cette page ? » | Différence entre le résultat prévu et son interprétation. |
| « Vous voulez partager votre progression avec vos amis ? » | « Qui peut voir ces informations aujourd’hui ? Qu’aimeriez-vous garder pour vous ? » | Limites de partage, choix de l’audience et possibilité de revenir sur son accord. |

**Erik** — Si je demande à une IA de résumer les réponses, est-ce que je peux lui donner directement tout le fichier ?

**ChatGPT** — Pour le travail présenté ici, le tableau agrégé suffit à illustrer beaucoup de contrôles. Si des réponses libres sont utilisées plus tard, il faut d’abord regarder ce qu’elles contiennent et ce que les personnes ont accepté. Un prénom retiré ne suffit pas toujours à rendre anonyme le récit détaillé d’une situation. Conserve une version de travail limitée aux informations utiles pour la question étudiée.

### 07 — Pourquoi poser des questions avant de commencer les écrans ?

*Repères · Documents 01, 02, 03 et 06. Les formulations pédagogiques qui suivent sont tirées des thèmes du classeur. Le libellé complet du formulaire d’origine n’est pas disponible pour chaque question.*

**Erik** — En psychologie, j’ai appris qu’il faut savoir ce qu’on veut mesurer avant d’écrire les questions. Ici, je suis tenté de demander directement « Voulez-vous des rappels ? ». Est-ce que ce serait suffisant ?

**ChatGPT** — Imagine deux réponses positives. Une personne veut penser à prendre son livre le matin. L’autre veut faire un bilan le dimanche. Tu obtiens deux « oui » sans savoir quoi proposer ni quand le proposer.

**Erik** — Je pourrais d’abord demander si la personne manque de temps, si l’action est trop difficile ou si elle n’arrive pas à la placer dans son quotidien.

**ChatGPT** — C’est le principe de la séparation en Q3-A, Q3-B et Q3-C. Une alarme, une première étape plus courte et la possibilité de déplacer un rendez-vous ne répondent pas à la même difficulté.

**Erik** — Dans quel ordre devrais-je présenter tout cela ?

**ChatGPT** — D’abord l’accord pour répondre et l’expérience qui situe la personne dans le public recherché. Ensuite les difficultés d’acquisition et de réduction. Puis les obstacles, la perception des progrès et des récompenses. Enfin le rapport à l’identité souhaitée. Cet ordre permet d’expliquer à quoi sert chaque groupe avant d’ouvrir un tableur.

### 08 — Un exemple de question que je dois découper

**Erik** — Je propose cette phrase pour m’entraîner. « À quelle fréquence manquez-vous de temps ou de motivation pour commencer une habitude et la maintenir ? »

**ChatGPT** — Je vais jouer le rôle d’une personne fictive. J’ai une heure disponible tous les jours. Je commence facilement une nouvelle activité, mais je me lasse après quatre jours. Si je coche « presque toujours », que vas-tu comprendre ?

**Erik** — Je ne saurai pas si tu manques de temps, si tu es démotivé avant même de commencer ou si tu abandonnes après le début. J’ai mis plusieurs questions dans une seule phrase.

**ChatGPT** — Reprends-la en séparant trois idées. Tu peux garder un même contexte temporel pour chacune et faire varier seulement l’obstacle.

| Proposition pédagogique de reformulation | Ce que je cherche à distinguer |
|---|---|
| À quelle fréquence le temps disponible vous a-t-il manqué pour réaliser l’action prévue ? | Une contrainte de temps. |
| À quelle fréquence l’action choisie vous a-t-elle semblé trop difficile ? | La difficulté ressentie. |
| À quelle fréquence avez-vous eu du mal à trouver une place régulière pour cette action dans votre journée ? | L’intégration dans le quotidien. |

**Erik** — Quelqu’un pourrait avoir du temps et ne jamais trouver un moment stable. Je comprends pourquoi la troisième ligne apporte quelque chose.

**ChatGPT** — Fais maintenant le même exercice avec les progrès et les récompenses. Voir une semaine complète sur un calendrier peut encourager une personne qui n’aime pas du tout recevoir des médailles. C’est la raison de lire Q4 et Q5 séparément.

<a id="d02"></a>

#### D02 · Une réponse impossible à interpréter

*Évolution documentée · Séparation des questions Q1, Q2 et Q3, pièces 02 et 03*

**Erik** — Je me demande si on a rendu le questionnaire trop long. Pour aller plus vite, je pourrais réunir l’acquisition et l’abandon d’une habitude. Les deux portent sur le changement.

**ChatGPT** — Essayons avec une personne fictive qui commence facilement à marcher chaque matin, mais qui a beaucoup de mal à arrêter de consulter son téléphone le soir. Si elle lit une seule question sur ces deux difficultés, que doit-elle cocher ?

**Erik** — Elle pourrait répondre « parfois », une moyenne entre les deux. Moi, je lirais ça comme une difficulté moyenne dans les deux circonstances.

**ChatGPT** — Et si une deuxième personne répondait « parfois » parce qu’elle rencontre réellement une difficulté modérée dans les deux cas, pourrais-tu distinguer leurs situations ?

**Erik** — Non. La même case cacherait deux profils très différents. Mais je pourrais ajouter un commentaire libre après la question.

**ChatGPT** — Cela pourrait apporter un exemple. Cela obligerait aussi les personnes à expliquer elles-mêmes une ambiguïté que tu peux lever dès la rédaction. Certaines ne laisseront pas de commentaire. Peux-tu obtenir l’information essentielle avec deux réponses courtes ?

**Erik** — Oui. Je sépare la difficulté à garder une nouvelle habitude de celle à réduire une habitude indésirable. Je garde la même période et les mêmes choix de fréquence pour les deux.

**ChatGPT** — La structure du classeur permet effectivement de lire Q1-A et Q1-B séparément. On peut appliquer le même raisonnement à Q2-A et Q2-B. Une personne peut encore avoir envie de pratiquer et pourtant ne pas réussir à le faire régulièrement.

**Erik** — Si je dis à ChatGPT de raccourcir mon questionnaire, il risque de remettre ensemble les questions que je viens de séparer. Comment l’éviter ?

**ChatGPT** — Précise ce que tu veux protéger. Voici une consigne que tu pourrais réutiliser. C’est une proposition de travail, pas une citation d’un ancien message.

> Raccourcis les formulations sans fusionner les dimensions. Pour chaque rapprochement proposé, imagine deux personnes qui donneraient la même réponse à la version courte alors qu’elles auraient répondu différemment aux questions séparées. Indique quelle information serait perdue.

**Erik** — Je comprends aussi pourquoi le nombre de lignes seul n’est pas un bon critère. Une question plus courte peut demander plus d’effort si je dois décider moi-même quelle partie de la phrase mérite ma réponse.

**Vérification** — Le fichier 02 comporte deux colonnes pour Q1, deux pour Q2 et trois pour Q3. Le découpage se vérifie dans les données. Les exemples de marche et de téléphone ci-dessus sont inventés pour expliquer son intérêt. Ils ne constituent pas les réponses d’un prétest.

[Retour au parcours des corrections](#incidents)

### 09 — Quelle période et quelles réponses proposer ?

**Erik** — Si je demande « Est-ce que vous avez souvent des difficultés ? », quelqu’un peut penser à son adolescence et quelqu’un d’autre à ce matin.

**ChatGPT** — Le travail de cadrage a retenu une période de trois mois pour situer les expériences passées concernées. Pour les questions qui parlent de la situation actuelle, garde ce repère explicite. La question sur la projection dans les prochaines années a encore une autre perspective.

**Erik** — Pourquoi cinq réponses ?

**ChatGPT** — C’est une décision de construction du questionnaire. Les cinq modalités ordonnées de fréquence donnent une progression verbale de « Jamais » à « Toujours ». Une réponse comme « Parfois » donne un ordre de fréquence perçu. Elle ne signifie pas automatiquement trois jours sur sept.

**Erik** — Certains jours, je ne suis même pas en train d’essayer de changer une habitude. Je choisis « Jamais » ?

**ChatGPT** — Si la situation est sans objet pour toi et que l’option existe, « Non concerné(e) actuellement » permet de l’indiquer. « Jamais » veut dire que tu te reconnais dans la situation, mais que l’obstacle évoqué ne se présente jamais. Une case vide signifie qu’aucune modalité n’a été enregistrée.

**Erik** — Et si je veux donner un chiffre à chaque réponse pour faire une moyenne ?

**ChatGPT** — Commence par les effectifs et les proportions. Tu peux ordonner les modalités sans prétendre que l’écart entre « Jamais » et « Rarement » vaut exactement l’écart entre « Parfois » et « Presque toujours ». N’attribue surtout pas la valeur six à « Non concerné ». Cette réponse est extérieure à l’ordre des fréquences.

### 10 — Comment lire les colonnes une à une ?

**Erik** — Quand j’ouvre le classeur, je vois dix-sept colonnes. Pourtant, le dernier numéro est Q10. Est-ce qu’il manque une partie du formulaire ?

**ChatGPT** — La première colonne donne un identifiant de ligne. Les seize autres sont des variables. Q1 se divise en deux, Q2 en deux et Q3 en trois. Les deux filtres sont également des colonnes. Je vais suivre l’ordre de la feuille « Réponses (33) » et indiquer chaque fois le risque d’interprétation.

#### Q0 — Consentement · colonne B

**Erik** — Si quelqu’un ouvre le formulaire, est-ce que je peux déjà compter ses réponses ?

**ChatGPT** — Ouvrir une page et accepter de participer sont deux actions distinctes. Le filtre prévu demande un accord avant de conserver les réponses concernées. Le tableau fourni ne permet pas de vérifier les réglages effectifs du formulaire ni de dénombrer les refus.

> **Décision de lecture** — Éviter de lire une colonne entièrement positive comme un taux d’acceptation sur l’ensemble des invitations.

#### Q0-A — Tentative de changement non maintenue · colonne C

**Erik** — Est-ce que cela suffit de vouloir changer quelque chose un jour ?

**ChatGPT** — Le public retenu a déjà tenté un changement qu’il n’a pas maintenu. Une intention future ne décrit pas cette expérience. Le second filtre aide à cadrer les difficultés dont la suite du questionnaire veut parler.

> **Décision de lecture** — Préciser le critère avant de comparer des réponses.

#### Q1-A — Échec maintien nouvelle habitude · colonne D

**Erik** — Je me suis inscrit à la salle de sport et j’ai arrêté après deux semaines. Qu’est-ce que cet exemple m’apprend ?

**ChatGPT** — Tu as réussi à commencer au moins une fois. Le maintien pose une question différente de l’inscription. Ce cas donne une raison de proposer une habitude qu’on retrouve plusieurs jours, avec un historique.

> **Décision de lecture** — BF-03 et BF-14 sont reliés au couple Q1-A/B dans la matrice. Ici, le parcours d’acquisition est le plus directement concerné.

#### Q1-B — Échec réduction/abandon habitude indésirable · colonne E

**Erik** — Je voudrais arrêter de consulter mon téléphone pendant le dîner. Pourquoi ne pas utiliser la même formulation que pour la salle de sport ?

**ChatGPT** — Le geste recherché peut être une abstention. Une liste d’actions réalisées ne sait pas, à elle seule, représenter cette réussite. Le second item évite que la personne choisisse une réponse intermédiaire pour deux expériences opposées.

> **Décision de lecture** — BF-14 ouvre un parcours de réduction avec une signification propre.

#### Q2-A — Difficulté à maintenir une nouvelle habitude · colonne F

**Erik** — Si quelqu’un a abandonné il y a deux mois mais que sa nouvelle routine se passe bien, quelle réponse faut-il garder ?

**ChatGPT** — Les deux peuvent coexister. La tentative passée permet de comprendre l’expérience de la personne. La question actuelle décrit sa difficulté au moment considéré. Une amélioration ne rend pas la réponse au filtre incohérente.

> **Décision de lecture** — Q2-A apporte du contexte. La matrice ne lui attribue pas une fonction exclusive.

#### Q2-B — Baisse de motivation après les premiers jours · colonne G

**Erik** — Comment savoir si le problème est vraiment la motivation ?

**ChatGPT** — Tu peux demander à la personne comment son envie a évolué après les premiers jours. Son ressenti est une information. Il ne permet pas, à lui seul, d’écarter un changement d’emploi du temps, une fatigue ou une action trop exigeante.

> **Décision de lecture** — Ne pas transformer une association possible en explication causale.

#### Q3-A — Manque de temps · colonne H

**Erik** — Si une personne me dit qu’elle n’a pas le temps, à quoi lui servirait un calendrier ?

**ChatGPT** — Le calendrier ne lui crée pas du temps. Il peut lui permettre de choisir les jours réalistes et d’écarter ceux où elle est indisponible. On peut ensuite lui demander si cette liberté facilite réellement l’organisation.

> **Décision de lecture** — BF-05 et BF-06 apparaissent ensemble pour Q3-A et Q3-C. Le rappel doit pouvoir être désactivé.

#### Q3-B — Action perçue comme trop difficile · colonne I

**Erik** — Est-ce que faire plus court rend toujours l’action plus facile ?

**ChatGPT** — Une tâche peut être courte et paraître intimidante. L’idée des deux minutes est de protéger la possibilité de commencer. On devra encore regarder si la personne arrive à choisir un premier geste pertinent.

> **Décision de lecture** — BF-04 concrétise cette hypothèse. La durée retenue vient du projet.

#### Q3-C — Difficulté d'intégration au quotidien · colonne J

**Erik** — Quelle différence entre avoir un quart d’heure libre et réussir à lire régulièrement ?

**ChatGPT** — Le quart d’heure peut changer de place tous les jours. Pour une personne, « après le dîner » sera plus utile que 20 h. Pour une autre, une heure précise conviendra mieux. Les premiers documents ont envisagé les deux, même si le prototype n’en traite qu’une partie.

> **Décision de lecture** — BF-05 et BF-06. Une préférence horaire ne démontre pas la détection d’une activité précédente.

#### Q4 — Progrès encourageants · colonne K

**Erik** — Si je me sens encouragé en voyant mes progrès, est-ce que j’ai demandé un système de niveaux ?

**ChatGPT** — Tu pourrais simplement apprécier de retrouver les jours où tu as lu. Le calendrier et les points sont deux pistes. Une future séance d’essai peut montrer laquelle t’aide à comprendre où tu en es.

> **Décision de lecture** — La matrice rapproche Q4 et Q5 de BF-08 et BF-09. Elle ne détermine aucun nombre de points.

#### Q5 — Récompense concrète motivante · colonne L

**Erik** — Une récompense concrète, pour moi, ce serait m’offrir un livre. Est-ce comparable à dix XP ?

**ChatGPT** — Un livre, une sortie et un score numérique n’ont pas la même valeur pour chaque personne. La question permet d’explorer l’intérêt d’une gratification, mais la forme et le montant restent à discuter.

> **Décision de lecture** — Distinguer une récompense personnelle envisagée et l’indicateur numérique du logiciel.

#### Q6 — Réflexion sur l'identité souhaitée · colonne M

**Erik** — Si je ne pense presque jamais à la personne que je veux devenir, est-ce que je peux quand même utiliser l’application ?

**ChatGPT** — C’est une difficulté potentielle du parcours choisi. On peut proposer un exemple court et vérifier si une personne trouve facilement une formulation. Si elle reste bloquée, il faudra réexaminer l’entrée par l’identité.

> **Décision de lecture** — BF-01. Une idée centrale du projet peut aussi devenir un obstacle à l’usage.

#### Q7 — Objectifs liés à l'identité souhaitée · colonne N

**Erik** — Si je veux devenir lecteur et améliorer mon français, est-ce qu’un même livre peut répondre aux deux ?

**ChatGPT** — Oui. Cette situation donne une raison de permettre qu’un même objectif soit rattaché à plusieurs identités. L’opération de lecture reste unique, ce qui posera ensuite un problème de comptage.

> **Décision de lecture** — BF-02 et BF-10. La relation multiple est une décision de modélisation.

#### Q8 — Visualisation de soi dans les prochaines années · colonne O

**Erik** — Pourquoi demander à quelqu’un de se projeter dans plusieurs années si je veux seulement savoir ce qu’il fait aujourd’hui ?

**ChatGPT** — Une projection lointaine et une action immédiate peuvent être liées. Tu peux te représenter en train de lire couramment en français et ne pas savoir quel livre ouvrir ce soir. La question aide à repérer cette distinction.

> **Décision de lecture** — Prévoir le passage d’une intention à un objectif, puis à un geste accessible.

#### Q9 — Habitudes actuelles cohérentes avec l'identité souhaitée · colonne P

**Erik** — Et si je sais exactement qui je veux devenir mais que ma semaine ressemble très peu à cette image ?

**ChatGPT** — Il faut pouvoir distinguer la clarté d’une intention de sa traduction dans le quotidien. Le suivi peut aider à examiner cet écart. Il serait injustifié d’utiliser une réponse isolée pour porter un jugement sur la personne.

> **Décision de lecture** — BF-10 rend les liens visibles. Sa compréhension devra être évaluée.

#### Q10 — Capacité à décrire ses habitudes/qualités futures · colonne Q

**Erik** — Pourquoi la dernière ligne ne propose-t-elle plus « Jamais » ou « Toujours » ?

**ChatGPT** — On demande la capacité à décrire des qualités ou habitudes futures. Une personne peut se sentir très capable de les décrire sans y penser souvent. La réponse doit donc exprimer une capacité perçue. L’item réunit aussi deux objets, qualités et habitudes, qu’un futur prétest pourrait proposer de séparer.

> **Décision de lecture** — Conserver une échelle distincte et éviter de calculer un score global arbitraire.

### 11 — Qu’est-ce qu’un prétest peut réellement montrer ?

**Erik** — J’aurais envie de dire que mon questionnaire est validé dès que plusieurs personnes ont réussi à le remplir.

**ChatGPT** — Une personne peut aller jusqu’au dernier écran tout en comprenant « récompense » dans un sens différent du tien. Pour un prétest, tu peux lui demander de reformuler la question et d’expliquer ce qui lui a fait choisir sa réponse. Ce que tu contrôles d’abord, c’est la compréhension.

**Erik** — Si quelqu’un comprend « récompense » comme acheter un livre et quelqu’un d’autre comme recevoir des points, la question ne nous dit pas directement s’il faut développer un système d’XP.

**ChatGPT** — Exact. Conserve une petite fiche de contrôle. Les exemples ci-dessous sont une proposition de méthode pour relire le questionnaire. Ils ne rapportent aucune réaction réelle de participant.

| À regarder | Relance possible pendant un prétest | Décision selon la réponse |
|---|---|---|
| Sens d’un mot | « Qu’avez-vous compris par “identité souhaitée” ? » | Simplifier ou illustrer le terme s’il évoque uniquement les données d’état civil. |
| Période | « À quelle période de votre vie pensiez-vous ? » | Rendre le repère temporel plus visible. |
| Modalité | « Qu’est-ce qui vous a fait choisir “Jamais” ? » | Vérifier si une option sans objet manque. |
| Deux idées dans un item | « Avez-vous hésité entre deux réponses différentes ? » | Séparer les dimensions si la réponse change selon la partie de la phrase. |
| Parcours | « Que se passe-t-il si vous refusez de participer ? » | Tester les embranchements avant la diffusion. |

**Erik** — Est-ce que le classeur suffit pour dire exactement combien de temps une personne a mis à répondre et combien de personnes ont été exclues ?

**ChatGPT** — Non. La feuille transmise ne donne pas les durées individuelles ni le parcours des personnes absentes du fichier. Les anciens résumés ne sont pas parfaitement concordants sur les effectifs intermédiaires. Le plus précis est d’indiquer ce que chaque pièce permet de retrouver et de ne pas reconstituer des chiffres manquants.

<a id="analyse"></a>

## III · Comprendre les résultats sans leur faire dire trop de choses

### Relecture du dossier d’enquête

<a id="d03"></a>

#### D03 · Quand deux noms de fichiers donnent une fausse impression de confirmation

*Correction documentaire · Classeur 02, rapport 03 et jeu de simulation*

**Erik** — J’ai un tableau de réponses et un rapport dont les pourcentages correspondent. Mon premier réflexe serait d’écrire que le rapport confirme les résultats du questionnaire. Où est le problème ?

**ChatGPT** — Que faudrait-il pour que le rapport constitue une vérification indépendante de l’origine des réponses ?

**Erik** — Il faudrait qu’on puisse retrouver la collecte dont elles viennent. Si le rapport utilise déjà ce tableau, il vérifie au mieux qu’on a correctement repris les chiffres.

**ChatGPT** — C’est exactement le point où la première présentation du dossier devait être corrigée. Le titre du fichier transmis suggérait un tableau de résultats. Un autre classeur, explicitement identifié comme simulé, contient les mêmes valeurs. La cohérence entre le rapport et le tableau peut donc subsister même si l’étiquette qu’on leur donne est incorrecte.

**Erik** — Je pourrais comparer les moyennes des deux fichiers. Si elles sont les mêmes, est-ce suffisant ?

**ChatGPT** — Non. Essaie deux colonnes fictives. Dans la première, écris 1, 3 et 5. Dans la seconde, écris 2, 3 et 4. Les deux moyennes valent trois. Pourtant, deux des trois valeurs diffèrent. On peut également permuter des réponses entre les lignes sans modifier les totaux de chaque colonne.

**Erik** — D’accord. Je dois comparer le contenu de chaque cellule à la même position. Est-ce qu’il faut inclure les noms des feuilles et la couleur des cases ?

**ChatGPT** — Pour la question « est-ce le même ensemble de valeurs dans le même ordre ? », les couleurs n’apportent rien. On vérifie les en-têtes pour connaître le sens des colonnes, puis les valeurs des données. Dans les deux premières feuilles concernées, la plage A2 à Q34 représente 561 positions. La comparaison retrouve les mêmes valeurs dans les 561 positions, y compris les identifiants.

**Erik** — Ma deuxième tentation serait de supprimer le questionnaire du rapport pour éviter toute ambiguïté.

**ChatGPT** — Ce serait perdre le travail de conception et le contrôle de tes calculs. Sépare les deux affirmations. La première décrit un outil conçu pour étudier une difficulté. La seconde porte sur la provenance des observations. On peut conserver le premier résultat et restreindre le second à ce qui a été vérifié.

| Passage à reprendre | Pourquoi le corriger | Formulation que les pièces permettent de soutenir |
|---|---|---|
| « Ces résultats représentent les préférences des utilisateurs. » | Le jeu comparé est identique à la simulation disponible. | « Ces données servent à illustrer le traitement des réponses et à vérifier les calculs. » |
| « Le rapport confirme la collecte. » | Le rapport peut reprendre le même jeu de départ. | « Les effectifs recalculés sont cohérents avec la synthèse. » |
| « Il n’y a jamais eu de collecte. » | La comparaison n’observe pas ce qui a pu être recueilli ailleurs. | « La collecte signalée et l’origine de ce fichier doivent être examinées séparément. » |

**Erik** — C’est aussi une correction de ta part. Tu avais toi-même repris les chiffres comme s’ils venaient de la collecte avant cette comparaison.

**ChatGPT** — Oui. J’avais accordé trop de poids à la manière dont le dossier présentait le fichier. Le contrôle cellule par cellule a changé ce que je pouvais soutenir. Conserver cette rectification montre un point essentiel de l’utilisation de l’IA. Une présentation précise et cohérente peut encore dépendre d’une hypothèse de départ à corriger.

[Retour au parcours des corrections](#incidents)

### 12 — Retrouver la provenance des chiffres

**Citation d’Erik dans cet échange, à propos de l’origine des réponses**

> Réponses individuelles recueillies via Google Forms

**Erik** — J’avais indiqué que j’avais utilisé Google Forms. Pourquoi revient-on sur cette question alors que le rapport contient déjà tous les chiffres ?

**ChatGPT** — Il faut distinguer ta déclaration sur la collecte et l’origine du fichier précis qui sert au calcul. J’ai comparé le contenu de la première feuille du document 02 joint à celui du classeur antérieur intitulé `Questionnaire_habitudes_33_reponses_simulees.xlsx`. Dans la plage A2 à Q34, les identifiants et les réponses coïncident dans le même ordre, soit 33 lignes de 17 valeurs. Le classeur antérieur indique que ses données sont synthétiques.

**Erik** — Est-ce que cela signifie que je n’ai pas diffusé de questionnaire ?

**ChatGPT** — Cette comparaison porte sur deux fichiers. Elle ne permet pas de trancher ce qui a pu être recueilli séparément. Elle empêche en revanche d’attribuer avec assurance les chiffres du document 03 à des personnes interrogées. Dans cette relecture, on s’en sert pour apprendre à produire et à contrôler une analyse descriptive.

**Erik** — Comment le dire dans mon dossier sans perdre le travail de conception ?

**ChatGPT** — Tu peux écrire que le questionnaire a été conçu pour décrire des difficultés de changement et que l’exemple chiffré disponible reproduit un jeu simulé. Les besoins restent des hypothèses de conception fondées sur le problème formulé, la lecture de *Atomic Habits* et les choix du projet. Si l’export brut de la collecte est analysé séparément, il faudra reprendre les chiffres à partir de cette source.

**Rectification documentaire** — La mention « 33 réponses » des pièces 01 et 03 désigne ici les 33 lignes du classeur. La formule « ancrage empirique » de la pièce 06 est à lire comme une correspondance entre thèmes du questionnaire et besoins. Cette relecture ne valide aucun résultat comportemental sur un échantillon réel.

### 13 — Refaire un pourcentage sans connaître Excel

**Erik** — Je suis devant Q3-B. Il y a plusieurs nombres et je ne sais pas lequel utiliser pour résumer la difficulté ressentie.

**ChatGPT** — Fixe d’abord ta question. Pour l’exercice, cherchons la part des lignes où la réponse est « Presque toujours » ou « Toujours ». Dans la colonne I, neuf lignes indiquent la première modalité et quatre la seconde.

**Erik** — Donc j’additionne neuf et quatre. J’ai treize. Ensuite je divise par trente-trois, ce qui donne environ 0,394. Je multiplie par cent et j’obtiens 39,4 %.

**ChatGPT** — C’est le calcul du rapport avec l’effectif total. Six lignes portent « Non concerné(e) actuellement ». Si tu veux répondre à une autre question, celle de la part parmi les seules lignes concernées, quel nombre vas-tu utiliser ?

**Erik** — Trente-trois moins six, donc vingt-sept. Treize divisé par vingt-sept donne environ 48,1 %. Je ne m’attendais pas à une telle différence avec exactement les mêmes treize réponses.

**ChatGPT** — C’est pour cela qu’il faut écrire ce qu’il y a sous la barre de division, le dénominateur. Les deux calculs sont cohérents, mais ils ne décrivent pas le même ensemble. Il faut choisir la convention avant de regarder lequel donne le plus grand pourcentage.

| Calcul sur les données simulées de Q3-B | Numérateur | Dénominateur | Résultat arrondi |
|---|---:|---:|---:|
| Ensemble des lignes, comme dans la pièce 03 | 13 | 33 | 39,4 % |
| Lignes concernées seulement, exercice complémentaire | 13 | 27 | 48,1 % |

**Erik** — Je voudrais le refaire seul, directement dans le fichier.

**ChatGPT** — Sur une copie de travail, ouvre la première feuille. Repère la colonne I et les lignes 2 à 34. Dans un tableur utilisant les noms de fonctions français, `NB.SI` compte les cellules qui contiennent une réponse donnée. La première formule donne neuf et la suivante quatre.

```text
=NB.SI(I2:I34;"Presque toujours")
=NB.SI(I2:I34;"Toujours")
```

**Erik** — Pourquoi les points-virgules dans cette écriture ?

**ChatGPT** — Ils séparent la plage à examiner et le texte recherché dans cette configuration du tableur. Les deux-points dans `I2:I34` indiquent le début et la fin de la plage. Si tu calcules directement `=13/33` puis appliques le format pourcentage, le tableur se charge de l’affichage. Inutile de multiplier encore par cent.

### 14 — Relire les distributions

**Erik** — Comment repérer une erreur de copie sans recalculer tous les pourcentages dans ma tête ?

**ChatGPT** — Pour chaque ligne du tableau ci-dessous, additionne les effectifs. Les six colonnes doivent totaliser 33. Pour vérifier les proportions du PDF, divise chaque effectif par 33 et arrondis à une décimale. Des arrondis indépendants peuvent donner un total légèrement différent de cent.

| Variable | Jamais | Rarement | Parfois | Presque toujours | Toujours | Non concerné(e) |
| --- | --- | --- | --- | --- | --- | --- |
| Q1-A | 1 | 2 | 16 | 9 | 5 | 0 |
| Q1-B | 1 | 6 | 13 | 12 | 1 | 0 |
| Q2-A | 2 | 4 | 9 | 10 | 5 | 3 |
| Q2-B | 2 | 11 | 9 | 7 | 2 | 2 |
| Q3-A | 4 | 3 | 11 | 8 | 2 | 5 |
| Q3-B | 1 | 2 | 11 | 9 | 4 | 6 |
| Q3-C | 2 | 0 | 14 | 9 | 5 | 3 |
| Q4 | 0 | 3 | 9 | 10 | 11 | 0 |
| Q5 | 3 | 4 | 9 | 11 | 6 | 0 |
| Q6 | 1 | 4 | 15 | 8 | 5 | 0 |
| Q7 | 1 | 10 | 11 | 7 | 4 | 0 |
| Q8 | 4 | 5 | 9 | 10 | 5 | 0 |
| Q9 | 4 | 12 | 9 | 7 | 1 | 0 |

**Erik** — Le tableau a-t-il une ligne de moins parce qu’une question a été oubliée ?

**ChatGPT** — Q10 porte sur une capacité. Les deux filtres portent sur des réponses de sélection. Les mettre dans les colonnes « Jamais » et « Toujours » serait une confusion. Ils se lisent séparément.

| Variable | Réponse du jeu simulé | Effectif |
| --- | --- | --- |
| Q0 | Oui, j'accepte. | 33 |
| Q0-A | Oui. | 33 |
| Q10 | Peu capable | 6 |
| Q10 | Très capable | 10 |
| Q10 | Tout à fait capable | 7 |
| Q10 | Moyennement capable | 9 |
| Q10 | Pas du tout capable | 1 |

**Erik** — Est-ce que je peux soustraire la proportion de Q5 à celle de Q4 et en déduire combien de personnes aiment voir leurs progrès, mais pas les récompenses ?

**ChatGPT** — Pour identifier ce profil, il faudrait regarder les deux réponses de chaque ligne ensemble. Les totaux séparés ne disent pas quelles réponses se trouvent sur les mêmes lignes. Même un croisement exact sur ce fichier resterait une illustration de méthode. Il ne justifierait pas une conclusion sur de vrais utilisateurs.

<a id="croisement"></a>

#### Atelier de vérification · Quand deux pourcentages racontent deux histoires

**Erik** — J’ai compris qu’il faut lire Q4 et Q5 sur la même ligne. J’aimerais le faire pour de vrai dans le classeur plutôt que de retenir cette consigne abstraite.

**ChatGPT** — Prenons uniquement les 33 profils simulés de la première feuille. Q4 se trouve dans la colonne K, Q5 dans la colonne L. Pour cet exercice, appelons « fréquence haute » les deux modalités « Presque toujours » et « Toujours ». Ce regroupement est un choix pédagogique. Garde les cinq modalités dans la source pour pouvoir refaire le calcul autrement.

**Erik** — Je commence par la colonne K. Je compte dix « Presque toujours » et onze « Toujours », donc vingt et un. Dans la colonne L, j’en trouve onze et six, donc dix-sept. Si je soustrais, j’obtiens quatre. Pourquoi quatre ne représente-t-il pas les personnes qui aiment le progrès sans aimer les récompenses ?

**ChatGPT** — Pour avoir cette information, il faut savoir si les dix-sept lignes de L se trouvent toutes parmi les vingt et une de K. Je viens de comparer les valeurs deux par deux. Voici le tableau recalculé sur le fichier 02. « Autre » regroupe les trois autres modalités de fréquence de ces deux colonnes.

| Q4 / Q5 · données simulées | Q5 haute | Q5 autre | Total |
| --- | --- | --- | --- |
| Q4 haute | 10 | 11 | 21 |
| Q4 autre | 7 | 5 | 12 |
| Total | 17 | 16 | 33 |

**Erik** — Je vois le problème. Il y a onze lignes où seul Q4 est dans la catégorie haute et sept où seul Q5 l’est. La différence de quatre est onze moins sept. Je ne pouvais pas retrouver les onze en regardant seulement les totaux.

**ChatGPT** — Exact. Tu peux vérifier les quatre nombres avec cinq additions. Les deux lignes donnent vingt et un et douze. Les deux colonnes donnent dix-sept et seize. Les quatre cases donnent trente-trois. Si l’un des totaux ne correspond pas au tableau de départ, reviens aux valeurs d’origine avant d’interpréter.

**Erik** — Comment le refaire sans programme ?

**ChatGPT** — Sur une copie de la première feuille, vérifie que les colonnes R, S et T sont libres. Dans R2, crée un indicateur pour Q4. Dans S2, fais la même chose pour Q5. Dans T2, associe les deux lettres. Les trois formules ci-dessous s’utilisent dans un tableur configuré en français. Recopie-les jusqu’à la ligne 34.

```text
=SI(OU(K2="Presque toujours";K2="Toujours");"H";"A")
=SI(OU(L2="Presque toujours";L2="Toujours");"H";"A")
=R2&S2
```

**Erik** — Si j’obtiens HA, la première réponse est haute et la seconde appartient aux autres modalités. Et AH, c’est l’inverse.

**ChatGPT** — Oui. Dans quatre cellules séparées, compte les combinaisons avec `=NB.SI(T2:T34;"HH")`, puis remplace HH par HA, AH et AA. Ces formules sont proposées comme exercice. La vérification de cette édition a été faite par lecture des valeurs du classeur, sans altérer tes feuilles. Les colonnes K et L du fichier examiné sont complètes. Si tu appliques la méthode à un autre export, crée un code distinct pour les valeurs vides et les réponses sans objet avant de regrouper quoi que ce soit.

**Erik** — Et si je veux savoir si le calendrier est plus utile que des points, est-ce que cette comparaison me permet de trancher ?

**ChatGPT** — Toujours pas. Q4 concerne l’encouragement perçu quand on voit ses progrès. Q5 concerne une récompense concrète. Le calendrier et les points sont deux manières de représenter des idées qui ne leur correspondent qu’en partie. En outre, les lignes étudiées proviennent du jeu simulé. Le résultat utile de cet exercice est d’avoir découvert une erreur d’interprétation possible et une façon de la contrôler.

#### Revenir à la source en cas de divergence

**Erik** — Si demain je retrouve un autre export avec le même nombre de lignes, est-ce que je peux remplacer le tableau actuel ?

**ChatGPT** — Commence par conserver les deux fichiers séparément. Écris d’où vient chacun, quand il a été exporté, quelle version du formulaire il représente et quelles transformations ont déjà eu lieu. Deux fichiers de trente-trois lignes peuvent contenir des réponses différentes. À l’inverse, donner deux noms différents au même tableau ne crée pas deux collectes.

**Erik** — Ensuite, je compare les lignes une par une ?

**ChatGPT** — D’abord les colonnes et leur sens. Si une ancienne Q3 portait sur trois aspects et qu’une nouvelle version les sépare, tu ne peux pas simplement aligner les colonnes par position. Ensuite, examine les doublons potentiels, les filtres et les réponses sans objet. Consigne chaque exclusion avec sa raison. Conserve le nombre de lignes avant et après chaque étape. Enfin seulement, recalcule les distributions et indique sur quel ensemble tu divises.

| Point à consigner | Exemple d’entrée pour le dossier examiné |
|---|---|
| Origine attestée par le fichier | Concordance de la plage de données avec le jeu antérieur identifié comme simulé. |
| Unité d’analyse retenue pour l’exercice | Une ligne de réponse simulée. |
| Nombre de colonnes | Une référence de ligne et seize variables. |
| Règle de dénominateur dans la pièce 03 | Toutes les 33 lignes, y compris les modalités sans objet lorsqu’elles existent. |
| Contrôle indépendant de la synthèse | Comparaison des 75 couples variable–modalité présents dans la feuille de synthèse avec les effectifs et les pourcentages recalculés. |
| Usage permis par cette vérification | Expliquer le calcul et détecter une erreur de transcription dans les tableaux. |
| Question encore ouverte | Les résultats d’un éventuel export distinct de la collecte Google Forms. |

<a id="d04"></a>

#### D04 · L’erreur que mon tableur ne signale pas

*Exercice reconstitué · Changement de dénominateur, Q3-B*

**Erik** — Je vais essayer une conclusion pour le rapport. « La difficulté est passée de 39,4 % à 48,1 %. » Les deux chiffres sont bien dans notre calcul, donc ma phrase me paraît correcte.

**ChatGPT** — Qu’est-ce qui a eu lieu entre les deux mesures ?

**Erik** — Rien. J’ai repris la même colonne. J’ai seulement retiré les six réponses « Non concerné(e) actuellement » de la base du second calcul.

**ChatGPT** — Alors le verbe « passer » suggère une évolution dans le temps qui n’existe pas. Imagine une personne qui lit uniquement cette ligne. Elle pourrait croire à un avant et un après, voire à une détérioration après l’installation du logiciel.

**Erik** — Je vais corriger en disant « La difficulté est supérieure de 8,7 % quand on retire les non-concernés ».

**ChatGPT** — Regarde encore tes deux nombres. La soustraction de pourcentages se lit ici en points de pourcentage. Et surtout, on n’a pas rendu la difficulté plus importante en changeant le dénominateur. On a changé la question à laquelle la proportion répond.

**Erik** — « Dans le jeu simulé, treize lignes sur trente-trois donnent une réponse de fréquence haute. Parmi les vingt-sept lignes concernées, ces mêmes treize réponses représentent 48,1 %. » Cette fois, la personne peut refaire le calcul.

**ChatGPT** — Oui. Si tu veux ajouter le premier pourcentage, place-le juste après « treize sur trente-trois ». Si tu n’as besoin que d’une seule valeur dans un tableau, choisis une base et indique-la dans l’en-tête. Les deux nombres n’ont pas à être présentés comme une amélioration ou une détérioration.

**Erik** — J’étais tellement concentré sur la division que j’avais oublié que ma phrase pouvait encore être fausse après un calcul exact.

**Petit contrôle avant de publier un chiffre** — Cacher le nombre et lire seulement la phrase. Si les mots « davantage », « depuis », « grâce à » ou « améliore » impliquent une comparaison, retrouver dans les données les groupes ou les dates qui la justifient. S’ils n’existent pas, corriger la phrase avant de vérifier l’arrondi.

[Retour au parcours des corrections](#incidents)

### 15 — Décider ce que je peux retenir de l’analyse

**Erik** — Si l’enquête ne me permet pas d’affirmer que les gens veulent des points, comment justifier le moteur XP ?

**ChatGPT** — Présente-le comme une hypothèse de conception. Tu souhaites rendre visible un petit effort qui pourrait passer inaperçu. Le calendrier est une première manière de le faire. Des points sont une autre possibilité. L’intérêt d’une future évaluation serait de voir quelle information aide les personnes et si certaines se sentent pénalisées.

**Erik** — Je pourrais alors comparer deux versions de la même fiche, l’une avec seulement le calendrier et l’autre avec le calendrier et les points. Je demanderais d’abord ce que les personnes comprennent après une petite réussite.

**ChatGPT** — C’est une proposition pertinente pour évaluer la compréhension. Pour étudier la régularité dans le temps, il faudrait définir ce qu’on compte, observer plusieurs semaines et anticiper les abandons. Une préférence déclarée après une démonstration ne suffit pas à prouver un effet durable.


<a id="besoins"></a>

## IV · Transformer les décisions en exigences que je peux vérifier

### 16 — BF, US, T… pourquoi trois codes pour la même chose ?

*Repères · Rapport 01, catalogue 04, backlog 05 et matrice 06.*

**Erik** — J’ai l’impression de recommencer mon travail chaque fois que je change de document. Dans le rapport, je lis « consulter le calendrier ». Dans les User Stories, je retrouve « consulter le calendrier ». Dans la matrice, encore la même idée. À quoi servent ces répétitions ?

**ChatGPT** — Prenons la situation où tu veux savoir si tu as lu jeudi dernier. Quand tu écris BF-08, tu nommes une fonction que le logiciel doit offrir. Quand tu écris US-08, tu expliques l’intérêt qu’elle a pour toi. Avec T-08, tu définis ce que l’on doit pouvoir constater.

**Erik** — Je vais essayer. Le besoin est de consulter l’historique par date. En tant qu’utilisateur, je voudrais retrouver ce que j’ai fait jeudi dernier pour comprendre quand ma routine s’est interrompue. Pour le vérifier, je crée deux séances différentes et je regarde si elles sont bien séparées.

**ChatGPT** — Tu viens d’ajouter une raison et une façon de vérifier. C’est cela qui évite de simplement recopier un titre. La matrice permet aussi de faire le chemin inverse. Si le test échoue, elle aide à retrouver la fonction que l’utilisateur risque de perdre.

| Point de départ | Ce que je cherche | Exemple |
|---|---|---|
| BF, besoin fonctionnel | Quelle capacité fournir ? | Consulter le calendrier. |
| US, User Story | Pour qui et dans quel but ? | Retrouver la date d’une interruption. |
| Composant | Quelle partie du logiciel s’en occupe ? | Calendrier. |
| T, test prévu | Quelle observation décidera si c’est acceptable ? | Une séance connue apparaît sous la bonne date. |

**Erik** — Est-ce que T-08 est le huitième test Python que je retrouverai dans le dossier final ?

**ChatGPT** — Non. Ici, T-08 désigne le critère prévu dans la matrice avant développement. Un même critère peut nécessiter plusieurs tests et une seule vérification technique peut couvrir plusieurs besoins. Les identifiants des contrôles exécutés plus tard ont une autre fonction.

### 17 — Comment savoir si ma User Story est trop grande ?

**Erik** — J’ai écrit « En tant qu’utilisateur, je veux améliorer ma vie pour devenir la personne que je souhaite être ». Est-ce suffisamment clair ?

**ChatGPT** — Je comprends le but personnel. Mais à la fin de la semaine, quelle action dans l’application permettrait de dire que le travail est terminé ?

**Erik** — Impossible de le savoir. Je pourrais réduire la demande à « je veux retrouver mon identité après avoir enregistré son nom ». Cela me donne quelque chose à regarder.

**ChatGPT** — La grille INVEST permet de refaire cette vérification sans exiger d’être développeur.

| Lettre | Question que je peux poser en français | Application à Habitudes |
|---|---|---|
| I · Independent | Puis-je vérifier ce morceau sans tout terminer ? | Utiliser une identité d’exemple pour essayer la création d’un objectif. |
| N · Negotiable | Qu’est-ce qui peut encore changer ? | Le sélecteur peut être une liste ou un autre contrôle, tant que l’association est claire. |
| V · Valuable | Quel intérêt la personne en retire-t-elle ? | Savoir pourquoi elle répète une activité. |
| E · Estimable | Avons-nous assez de précisions pour estimer le travail ? | Un rappel enregistré et une notification sur téléphone demandent des efforts différents. |
| S · Small | Peut-on isoler une petite partie cohérente ? | Séparer la consultation hors ligne de la transmission après reconnexion. |
| T · Testable | Que dois-je pouvoir observer ? | Une seule réalisation et un seul gain après deux envois identiques. |

**Erik** — Mais un objectif dépend bien d’une identité. Comment peut-il être indépendant ?

**ChatGPT** — On cherche autant d’autonomie que possible pour développer et vérifier une histoire. On peut préparer une identité fictive et vérifier la liaison sans avoir fini le calendrier. Cela ne supprime pas le lien réel entre les deux objets.

### 18 — Pourquoi le rappel est-il classé après les points ?

**Erik** — J’avais imaginé des alarmes dès les premières discussions. En lisant le backlog, je vois « Should » pour les rappels et « Must » pour les points. Est-ce une conclusion tirée des statistiques ?

**ChatGPT** — C’est une priorité décidée pour la démonstration. La progression fait partie du parcours que le dossier veut montrer. Une personne peut encore enregistrer sa lecture et consulter son progrès sans recevoir une alarme. On peut discuter ce classement si le but de la démonstration change.

**Erik** — Est-ce que « Should » veut dire que personne ne le fera ?

**ChatGPT** — Non. Le classement MoSCoW exprime ce qu’on s’engage à viser dans une version. Certaines fonctions souhaitées peuvent être réalisées plus tôt si le temps le permet.

| Catégorie | Comment je la comprends | Contenu du backlog 05 |
|---|---|---|
| Must | Indispensable pour le parcours retenu. | US-01 à 05, US-07 à 09 et US-14, soit neuf histoires. |
| Should | Important, mais la première démonstration peut exister avec une couverture limitée. | US-06 et US-10 à 13, soit cinq histoires. |
| Could | Apport possible si les priorités sont couvertes. | Statistiques avancées, personnalisation, médailles supplémentaires. |
| Won’t pour cette version | Décision explicite de reporter. | Réseau social, événements géolocalisés, Android au premier lancement. |

**Erik** — Je comprends mieux pourquoi « hors ligne » peut être souhaitable ici et obligatoire plus tard. On ne parle pas de la même version.

**ChatGPT** — Oui. Le prototype local, la démonstration web et la cible mobile sont trois contextes d’usage différents. Chaque fois que tu emploies « obligatoire », précise pour quelle version.

<a id="d05"></a>

#### D05 · Un critère qui permettait de réussir sans rendre le service attendu

*Relecture des pièces 04 à 06 · Exemple de contrôle supplémentaire*

**Erik** — Dans ma première liste, le critère du suivi des habitudes à réduire tient en quelques mots. Il faut que le type « réduction » soit disponible. Si je vois le mot dans un menu, je peux cocher la ligne ?

**ChatGPT** — Tu peux dire que le menu contient ce choix. Essaie maintenant trois actions. Sélectionne « réduction », décris le comportement, puis indique qu’aujourd’hui tu l’as évité. À quel moment le critère initial t’oblige-t-il à vérifier la troisième action ?

**Erik** — À aucun. Je pourrais avoir une belle liste de choix et me retrouver ensuite sur le formulaire qui exige de cocher « première étape accomplie ».

**ChatGPT** — C’est le piège d’un critère qui porte seulement sur un élément visible. Il accepte une situation dans laquelle le but n’est pas atteint. On peut garder le critère initial dans la matrice et ajouter des cas plus précis pour la relecture.

**Erik** — Je propose trois situations. Dans la première, le comportement a été évité. Dans la deuxième, il a été réduit en partie. Dans la troisième, je n’ai rien rempli.

**ChatGPT** — Ajoute aussi le cas où la personne dit explicitement qu’elle n’a pas évité le comportement. C’est celui qui risque le plus d’être confondu avec la case vide.

| Situation fictive | Réponse à reconnaître | Ce qui ferait échouer l’essai |
|---|---|---|
| J’ai passé le dîner sans consulter mon téléphone. | Évitement complet. | Le formulaire exige encore un geste de substitution. |
| Je l’ai consulté moins que prévu. | Réduction partielle déclarée. | Le bilan est converti en évitement complet. |
| Je n’ai pas réussi à réduire. | Réponse négative conservée. | La réponse disparaît comme si je n’avais jamais ouvert la fiche. |
| Je n’ai pas rempli le bilan. | Absence de déclaration. | Une réussite apparaît automatiquement. |

**Erik** — Si le troisième cas échoue, je pourrai enfin dire ce qui a été perdu. La personne a répondu et le système a effacé la différence entre sa réponse et le silence.

**ChatGPT** — Voilà pourquoi un bon test peut commencer par une question de psychologie. Demande-toi quelles informations deux personnes différentes risquent de voir confondues dans la même catégorie. Les quatre lignes de cette table sont des propositions de vérification. La fiche V10 documente l’essai exécuté sur la réduction partielle et la transmission tardive.

[Retour au parcours des corrections](#incidents)

### 19 — Les quatorze besoins, un par un

**Mode de lecture** — Les références, priorités et composants reprennent les pièces 01, 04, 05 et 06. Les dialogues développent leur sens. Les essais proposés ci-dessous précisent les critères trop courts. Ce sont des scénarios pédagogiques à vérifier, sans présumer de leur exécution.

#### US-01 · Créer et retrouver une identité

*BF-01 · Must · Composant prévu dans la matrice — Identités*

**Erik** — Je veux devenir un lecteur régulier. Comment savoir que l’application a bien gardé cette intention ?

**ChatGPT** — Choisis une formulation simple, enregistre-la puis quitte la fiche. En revenant à la liste, tu dois pouvoir la retrouver et la relire.

> **T-01 · Exemple de contrôle à préparer** — Créer « Lecteur régulier », quitter la fiche et la rouvrir.  
> **Point de vigilance** — Une identité visible seulement avant de recharger la page donnerait une impression trompeuse de conservation.

#### US-02 · Associer un objectif à une identité

*BF-02 · Must · Composant prévu dans la matrice — Objectifs*

**Erik** — Est-ce que je dois recopier « lecteur régulier » à côté du titre de chaque livre ?

**ChatGPT** — On enregistre une relation. Tu peux modifier le nom de l’identité sans devoir chercher tous les endroits où tu l’avais recopié.

> **T-02 · Exemple de contrôle à préparer** — Relier « Terminer un roman » à l’identité, fermer puis rouvrir le dossier.  
> **Point de vigilance** — Deux titres affichés côte à côte ne prouvent pas que leur lien a été conservé.

#### US-03 · Créer une habitude liée à un objectif

*BF-03 · Must · Composant prévu dans la matrice — Habitudes*

**Erik** — Mon objectif est de finir le roman. Pourquoi faut-il encore créer une habitude ?

**ChatGPT** — Finir le roman décrit le résultat. Lire après le dîner décrit ce que tu pourras faire plusieurs fois. L’application doit savoir à quel résultat cette activité contribue.

> **T-03 · Exemple de contrôle à préparer** — Créer « Lire le soir » depuis le bon objectif et retrouver le lien en revenant sur celui-ci.  
> **Point de vigilance** — Une habitude sans rattachement ne permettrait pas de retrouver son objectif depuis la branche prévue.

#### US-04 · Définir un premier geste court

*BF-04 · Must · Composant prévu dans la matrice — Étapes*

**Erik** — Si l’objectif est ambitieux, pourquoi mesurer une action aussi petite ?

**ChatGPT** — Parce qu’un soir difficile, le début peut être la seule partie réalisable. Le texte du 6 décembre évoque deux minutes. Le travail ultérieur précise qu’il s’agit d’un maximum pour une habitude à construire.

> **T-04 · Exemple de contrôle à préparer** — Comparer une première étape d’une, de deux et de trois minutes après clarification de la règle.  
> **Point de vigilance** — Accepter exactement deux minutes ne suffit pas à montrer qu’une action plus courte est permise.

#### US-05 · Choisir des jours et une fréquence

*BF-05 · Must · Composant prévu dans la matrice — Planification*

**Erik** — Est-ce que je dois créer une nouvelle lecture pour chaque lundi du mois ?

**ChatGPT** — Tu peux garder une seule habitude et indiquer qu’elle revient le lundi. Le logiciel pourra en tirer plusieurs séances prévues. Chacune aura ensuite son propre résultat.

> **T-05 · Exemple de contrôle à préparer** — Sélectionner lundi et jeudi, enregistrer puis comparer le planning obtenu aux jours choisis.  
> **Point de vigilance** — Une séance ajoutée le mardi sans demande indique que le rythme a été mal interprété.

#### US-06 · Activer et désactiver un rappel

*BF-06 · Should · Composant prévu dans la matrice — Notifications*

**Erik** — Est-ce que demander un rappel m’oblige à garder une alarme tous les jours ?

**ChatGPT** — La personne doit pouvoir revenir sur sa préférence. On vérifie séparément le réglage, la possibilité technique d’envoyer et la réception réelle sur un appareil.

> **T-06 · Exemple de contrôle à préparer** — Activer le réglage, vérifier sa conservation, le désactiver et rouvrir la fiche.  
> **Point de vigilance** — Le bouton affiché ne permet pas d’annoncer qu’une notification a été reçue.

#### US-07 · Déclarer une action datée

*BF-07 · Must · Composant prévu dans la matrice — Réalisations*

**Erik** — Je lis lundi soir et je remplis la fiche mardi. Est-ce que le système saura encore quand j’ai lu ?

**ChatGPT** — Le critère demande une date, une heure et un statut. Cet exemple révèle le besoin de préciser ce que chaque date représente et ce qu’on accepte comme déclaration tardive.

> **T-07 · Exemple de contrôle à préparer** — Comparer l’heure déclarée de lecture et les informations retrouvées après enregistrement.  
> **Point de vigilance** — La date de frappe seule déplacerait la lecture au mauvais jour.

#### US-08 · Consulter les actions par date

*BF-08 · Must · Composant prévu dans la matrice — Calendrier*

**Erik** — Si je reviens dans un mois, pourrai-je distinguer le lundi où j’ai commencé du jeudi où j’ai terminé ?

**ChatGPT** — L’historique doit être consultable par date. Un total mensuel ne suffit pas à reconstituer la succession des séances.

> **T-08 · Exemple de contrôle à préparer** — Enregistrer deux résultats distincts et retrouver chacun à la date concernée.  
> **Point de vigilance** — Une date sans déclaration ne doit pas recevoir un résultat inventé.

#### US-09 · Consulter un solde et un niveau

*BF-09 · Must · Composant prévu dans la matrice — Moteur XP*

**Erik** — Si je vois 40 points, comment savoir si c’est le bon nombre ?

**ChatGPT** — On doit pouvoir repartir des gains et pertes réellement inscrits. Le niveau dépend ensuite du solde et du barème applicable.

> **T-09 · Exemple de contrôle à préparer** — Recalculer un gain, une perte et le seuil du niveau à partir de données connues.  
> **Point de vigilance** — Un même enregistrement rejoué deux fois ne doit pas gonfler le solde.

#### US-10 · Comprendre les liens dans l’arbre

*BF-10 · Should · Composant prévu dans la matrice — Progression*

**Erik** — Pourquoi une habitude apparaît-elle deux fois quand je regarde mes objectifs ?

**ChatGPT** — La même lecture peut être utile dans deux branches. Il faut montrer cette relation sans laisser croire qu’il y a eu deux séances.

> **T-10 · Exemple de contrôle à préparer** — Relier « Lire » à deux objectifs, parcourir les deux chemins puis vérifier la référence de l’habitude.  
> **Point de vigilance** — Les deux vues d’une habitude partagée ne représentent pas deux objets indépendants.

#### US-11 · Archiver puis restaurer

*BF-11 · Should · Composant prévu dans la matrice — Cycle de vie*

**Erik** — Je pars en vacances. Vais-je retrouver mes anciennes lectures quand je reviens ?

**ChatGPT** — La première exigence est de conserver l’historique. La question des pénalités pendant cette période demande une décision supplémentaire et a évolué.

> **T-11 · Exemple de contrôle à préparer** — Déclarer une lecture, archiver l’habitude, la restaurer puis retrouver l’ancienne date.  
> **Point de vigilance** — Un historique conservé ne prouve pas automatiquement que le solde est resté inchangé.

#### US-12 · Consulter et saisir sans Internet

*BF-12 · Should · Composant prévu dans la matrice — Persistance locale*

**Erik** — Qu’est-ce que je suis censé montrer si mon ordinateur et mon serveur sont dans la même pièce ?

**ChatGPT** — Distingue l’installation locale qui n’a pas besoin d’un service distant et la cible mobile qui doit conserver une saisie même lorsque le serveur est inaccessible.

> **T-12 · Exemple de contrôle à préparer** — Pour la cible mobile, couper l’accès au serveur, consulter le programme et garder une saisie sur l’appareil.  
> **Point de vigilance** — Une page déjà affichée ne prouve pas que le téléphone peut conserver une nouvelle réponse.

#### US-13 · Transmettre sans créer de doublon

*BF-13 · Should · Composant prévu dans la matrice — Synchronisation*

**Erik** — Je crois que mon message n’est pas parti et je le renvoie. Comment éviter deux récompenses ?

**ChatGPT** — Une même opération doit conserver sa référence quand elle est envoyée de nouveau. On peut ensuite reconnaître ce qui a déjà été pris en compte.

> **T-13 · Exemple de contrôle à préparer** — Transmettre deux fois la même opération puis compter les réalisations et les mouvements de points.  
> **Point de vigilance** — Le traitement d’une répétition sur le serveur ne démontre pas que le navigateur sait gérer une panne complète.

#### US-14 · Suivre un comportement à réduire

*BF-14 · Must · Composant prévu dans la matrice — Habitudes*

**Erik** — Si je me suis abstenu d’utiliser mon téléphone, suis-je censé cocher « terminé » ?

**ChatGPT** — Le critère minimal de décembre demande que le type « réduction » existe. Pour guider la personne, il faut aussi préciser la différence entre évitement, amélioration partielle et absence de réponse.

> **T-14 · Exemple de contrôle à préparer** — Choisir une réduction et vérifier que le mode proposé permet un bilan adapté.  
> **Point de vigilance** — Le seul affichage du type ne permet pas de conclure que toutes les situations de réduction sont gérées.

### 20 — Les huit qualités qu’on ne voit pas sur un bouton

**Erik** — Si l’utilisateur peut cliquer sur toutes les fonctions prévues, qu’est-ce qu’il reste à décrire ?

**ChatGPT** — Imagine que chaque bouton fonctionne, mais qu’un double clic crée deux récompenses, que les lettres soient illisibles et qu’un autre utilisateur voie ton historique. L’application offrirait les fonctions prévues tout en posant des problèmes essentiels. Les exigences non fonctionnelles décrivent ces qualités attendues.

| Besoin | Question d’Erik | Contrôle envisagé avec ChatGPT |
|---|---|---|
| BNF-01 · Confidentialité | Une autre personne peut-elle lire mes habitudes ? | Essayer d’ouvrir un élément appartenant à un autre profil. Vérifier aussi ce qui reste visible sur une machine partagée. |
| BNF-02 · Intégrité des XP | Peut-on garder les points en perdant la séance ? | Interrompre une opération en environnement d’essai et vérifier que les deux informations restent cohérentes. |
| BNF-03 · Simplicité | Une personne comprend-elle comment commencer ? | Lui proposer de créer une première lecture sans lui montrer les boutons et observer ses hésitations. |
| BNF-04 · Synchronisation fiable | Un nouvel envoi peut-il doubler mon gain ? | Répéter une confirmation avec la même référence et compter les effets. |
| BNF-05 · Accessibilité | Peut-on réaliser l’action sans distinguer le rouge du vert ? | Vérifier les libellés, la navigation au clavier, le contraste et la présence d’une indication textuelle du résultat. |
| BNF-06 · Maintenabilité | Si la pénalité change, combien d’endroits faut-il corriger ? | Localiser la règle et vérifier que les différents parcours utilisent la même décision. |
| BNF-07 · Évolutivité | Pourrais-je ajouter une application mobile sans tout recommencer ? | Repérer les règles qui ne dépendent pas de la manière dont un bouton est dessiné. |
| BNF-08 · Historique | Après un changement, puis-je expliquer mon ancien score ? | Retrouver l’événement d’origine, la version du barème et la correction éventuelle. |

**Erik** — Il y a donc des choses que je peux observer sans savoir lire du code, et d’autres pour lesquelles j’aurai besoin qu’on me montre un test ou une partie du programme.

**ChatGPT** — Oui. C’est important pour les qualités difficiles à voir, comme la fiabilité des données. À ce stade, le dossier décrit le contrôle attendu. Une case cochée dans un document d’analyse ne suffit pas pour conclure que l’accessibilité ou la confidentialité ont été vérifiées.

### 21 — Jusqu’où peut-on remonter dans la matrice ?

**Erik** — Si j’ouvre la ligne BF-04, je dois retrouver quelle question du formulaire ?

**ChatGPT** — La matrice associe Q3-B à la difficulté perçue de l’action, puis BF-04 à un premier geste court. Elle permet d’expliquer pourquoi on a pensé à simplifier le départ. La durée de deux minutes vient de l’approche choisie, pas du comptage des réponses.

| Thème de la pièce 06 | Besoins reliés | Ce que cette relation laisse encore à décider |
|---|---|---|
| Q1-A/B · Démarrage et réduction | BF-03, BF-14 | Comment présenter les deux types et quel résultat saisir. |
| Q3-A/C · Temps et routine | BF-05, BF-06 | Fréquence, heures, préférences et conditions d’envoi. |
| Q3-B · Difficulté ressentie | BF-04 | Durée maximale et statut des étapes suivantes. |
| Q4/5 · Progrès et récompense | BF-08, BF-09 | Forme du retour, nombre de points et éventuelles pénalités. |
| Q6 à Q10 · Identité et projection | BF-01, BF-02, BF-10 | Nombre de liens, vocabulaire et représentation des relations. |

**Erik** — Est-ce que tous les besoins ont une question correspondante ?

**ChatGPT** — Les cinq lignes contiennent deux, deux, un, deux et trois références distinctes. Cela fait dix. Les quatre besoins restants concernent la déclaration datée, l’archivage, le fonctionnement hors ligne et la synchronisation. Ce sont des décisions de produit et d’architecture. On n’a pas besoin d’inventer une question pour leur donner une origine dans l’enquête.

**Erik** — Je comprends. Si je compte les cinq questions sur l’identité comme cinq fonctionnalités, je risque de me tromper. Il faut compter les numéros BF distincts.

**ChatGPT** — C’est précisément l’intérêt de cette relecture. Une correspondance peut relier plusieurs questions à une seule fonction, ou une seule difficulté à plusieurs solutions.

<a id="choix"></a>

## V · Où intervient l’intelligence artificielle ?

#### Avant de transmettre mes besoins, comment sais-je qu’ils sont assez précis ?

**Erik** — Je voudrais faire relire mon dossier à quelqu’un qui n’a jamais participé à nos discussions. Je lui donne la phrase « l’utilisateur doit pouvoir suivre ses progrès ». Que risque-t-il de comprendre ?

**ChatGPT** — L’un peut préparer une courbe mensuelle, l’autre un pourcentage de jours réussis, un troisième une liste de points. Ils auront suivi la phrase, mais tu ne pourras pas expliquer pourquoi l’un des trois résultats répond mieux à ton intention. Construisons un exemple qui oblige à préciser les décisions.

**Erik** — Je prévois quatre lectures. J’en termine deux, j’en commence une et je ne réponds pas pour la dernière. Est-ce que mon score de réussite est 50 % ou 75 % ?

**ChatGPT** — Les deux ont un sens si tu nommes exactement ce que tu mesures. Deux séances complètes sur quatre prévues donnent 50 %. Trois séances avec au moins un début confirmé sur quatre prévues donnent 75 %. Trois journées comportent une information de réalisation. Si tu calculais deux séances complètes parmi ces trois, tu obtiendrais environ 66,7 %. Ces indicateurs répondent à trois questions. Aucun ne peut être présenté simplement comme « la vérité sur la régularité ».

**Erik** — Le quatrième jour est sans réponse. Je ne peux pas dire que la personne n’a pas lu. Est-ce que je peux malgré tout le garder dans le total de quatre ?

**ChatGPT** — Oui pour une question portant sur la couverture des séances planifiées. Tu sais que quatre occasions étaient prévues. Écris alors « deux séances confirmées comme complètes sur quatre prévues ». La phrase décrit le dossier disponible. Elle ne prétend pas connaître le geste réel du quatrième jour.

**Erik** — Je peux faire la même chose dans mon cahier des charges. Écrire la phrase à afficher, les données qui permettent de la calculer et une situation où elle pourrait être mal comprise.

**ChatGPT** — C’est utile quand tu demandes à une IA de générer un tableau de bord. Ajoute la définition du numérateur, du dénominateur, de la période et du traitement des réponses inconnues. Puis donne les quatre journées de ton exemple et demande au lecteur d’expliquer ce qu’il s’attend à voir. Ces trois indicateurs sont des exercices de spécification, pas des widgets supplémentaires annoncés dans le prototype.

### 22 — Si ChatGPT m’a aidé, ai-je construit une application d’IA ?

*Repères · Déclaration 07, registre 13 et rapport 17.*

**Erik** — Quand je dis « conception de l’IA », je pense au travail qu’on a fait ensemble. Est-ce que le moteur XP est lui-même une intelligence artificielle ?

**ChatGPT** — Reprenons ce qu’on sait. Tu définis la difficulté d’une étape. Ensuite une formule donne un nombre de points. Si la difficulté vaut trois, la proposition initiale donne trente points. Le programme utilise-t-il obligatoirement un modèle entraîné pour faire cette multiplication ?

**Erik** — Non, je peux faire le calcul avec un crayon.

**ChatGPT** — C’est un système de règles explicites. Le projet utilise une IA générative pour aider à organiser les idées, discuter les choix et préparer les documents. Le dossier 17 décrit un logiciel de suivi. Il ne spécifie ni entraînement de modèle, ni prédiction individuelle, ni appel obligatoire à ChatGPT pour valider une habitude.

**Erik** — Donc si on me demande ce que l’IA a fait pendant la conception, je dois parler de son aide pour les questions, les tableaux, les diagrammes et les décisions techniques.

**ChatGPT** — Et de ce que tu as fait des réponses. Par exemple, séparer deux questions ambiguës, retenir une architecture, demander une comparaison, accepter une recommandation ou garder une proposition en attente. L’intérêt d’une trace est de montrer où s’est exercé ton jugement.

### 23 — Qu’ai-je réellement choisi ?

**Citation d’Erik · délégation des choix courants, formulation originale**

> Oui, prends le decisition que tu considère pertinents sauf où tu trouvais de dilemas

**Erik** — J’avais demandé de continuer sans me poser une question à chaque petit détail. Est-ce que cela veut dire que j’ai validé personnellement tous les nombres du fichier Excel ?

**ChatGPT** — La déclaration 07 indique une délégation des choix courants. Elle repère aussi six décisions finales. Pour un choix précis, il faut regarder s’il existe un message de validation ou seulement une proposition dans le document.

**Citation d’Erik · validation des six choix**

> Je valide les décisions suivantes : 1. Calcul des gains XP : C — Étapes et difficulté; 2. Pénalités XP : B — 50 %; 3. Courbe de progression : B — Quadratique; 4. Nombre de niveaux : C — Non plafonné; 5. Interface graphique : B — CustomTkinter; 6. Base de données du prototype : C — PostgreSQL. . Finalise les deux phases et consolide tous les livrables.

**Erik** — J’avais bien choisi les gains par difficulté. Pourquoi faut-il encore préciser que dix points multipliés par la difficulté constituent une proposition ?

**ChatGPT** — Parce qu’on peut respecter ton principe avec plusieurs valeurs. Un gain de deux fois la difficulté et un gain de dix fois la difficulté dépendent tous les deux de l’effort. Le message valide le principe. La feuille « Paramètres » et la spécification signalent les valeurs proposées.

| Statut | Exemple dans les documents | Formulation que je peux défendre |
|---|---|---|
| Décision explicite | PostgreSQL, pénalité de 50 %, courbe quadratique | « J’ai retenu cette option parmi les choix discutés. » |
| Choix de conception documenté | Architecture modulaire, historique des mouvements | « Le document de conception retient cette organisation. » |
| Proposition à vérifier | Valeurs 10 à 50, coefficients de niveau et connecteur initial | « Nous avons utilisé ces hypothèses pour rendre le calcul concret. » |
| Décision encore incomplète | Quand et comment agréger les étapes facultatives | « Il restait à préciser le cas où une seule partie de la séance était accomplie. » |
| Évolution ultérieure | Pages web et nouvelles règles de points | « Le prototype a ensuite évolué et j’indique ce qui a changé. » |

**Erik** — Si je veux rendre la trace plus complète, est-ce que je peux réécrire tous les échanges au mot près ?

**ChatGPT** — Seules les formulations conservées peuvent être citées ainsi. Pour le reste, la reconstitution rend le chemin compréhensible et indique les sources. C’est pourquoi les passages de ce document sont signalés comme un dialogue pédagogique et les deux citations sont identifiées à part.

<a id="conception"></a>

## VI · Dessiner ce qui se passe quand je valide une lecture

#### Comment je garde la trace d’une recommandation de ChatGPT

**Erik** — Quand je reviens sur une longue conversation, j’ai du mal à distinguer ce que j’avais déjà en tête d’une recommandation que j’ai trouvée convaincante en la lisant. Comment garder une trace qui permette de le comprendre plus tard ?

**ChatGPT** — Prends une décision et remplis quatre cases. Dans la première, écris la difficulté. Dans la deuxième, indique les possibilités proposées. Dans la troisième, recopie une décision explicite si elle existe. Dans la dernière, précise ce que le logiciel démontre. Si une case est absente, tu peux l’écrire. Voici trois exemples rétrospectifs.

| Difficulté initiale | Possibilités discutées | Décision identifiable | Vérification ou limite |
|---|---|---|---|
| Reconnaître le début d’une séance | Tout valider ensemble, ou traiter les étapes et leur difficulté. | Erik retient le principe des étapes et de la difficulté. | V07 distingue le premier geste, la séance complète et la correction. |
| Déterminer comment une personne essaiera le prototype | Fenêtre Python, puis exploration d’une interface web locale. | CustomTkinter figure dans la validation initiale. La session technique choisit ensuite FastAPI et Jinja2. | V22 passe par les formulaires HTML. Il ne valide pas les anciens écrans de bureau. |
| Éviter de compter deux fois une réponse | Réutilisation de la référence d’opération et conservation de sa confirmation. | Le registre et la spécification documentent la règle. Aucun vote individuel supplémentaire n’est supposé. | V08, V20 et V26 interrogent le même risque à trois niveaux. |

**Erik** — Si je présente cette table à l’oral, comment parler du rôle de l’IA sans attribuer à ChatGPT la décision finale à ma place ?

**ChatGPT** — Utilise un verbe qui correspond à la preuve. « J’ai demandé une comparaison » décrit ta demande. « ChatGPT a proposé » décrit une possibilité. « J’ai retenu » suppose un choix identifiable. « Le contrôleur applique » se vérifie dans le code. « Le test a réussi » suppose une exécution. « Les utilisateurs préfèrent » demanderait une étude sur des personnes. Les six phrases ne se remplacent pas les unes les autres.

**Erik** — J’aurais pu écrire « l’IA a décidé qu’une étape valait dix points ». Maintenant, je dirais qu’elle m’a aidé à proposer un barème, que j’ai choisi le principe et que la mise en œuvre utilise une version particulière du calcul.

**ChatGPT** — Voilà. Pour chaque changement, garde aussi la question qui explique le changement. Le fait qu’une étape facultative puisse coûter davantage que le premier geste est beaucoup plus informatif que la seule mention « mise à jour du barème ».

### 24 — C4 niveau 1, jusqu’où va mon application ?

*Repères · Vues C4 des pièces 08, 09 et 10. Les schémas ci-dessous reprennent leur contenu sous une forme pédagogique. Les descriptions en texte permettent aussi une lecture dans un éditeur Markdown sans rendu Mermaid.*

**Erik** — Le professeur demande C4 niveaux 1 et 2, et moi j’ai trois documents. Est-ce que le chiffre quatre veut dire que je dois obligatoirement en préparer quatre ?

**ChatGPT** — C4 propose plusieurs niveaux de détail. Commence par le contexte. Qui utilise Habitudes ? À quoi cela lui sert-il ? Quel autre système intervient dans le périmètre envisagé ? Le premier dessin doit pouvoir être compris par quelqu’un qui ignore le nom du langage de programmation.

**Erik** — Je dessine une personne et un rectangle Habitudes. La personne définit et suit ses habitudes. Où placer l’alarme du téléphone ?

**ChatGPT** — Dans la cible mobile, le système de notifications de l’appareil est un service extérieur à Habitudes. On peut le faire apparaître en signalant que la relation est prévue. La démonstration individuelle ne prouve pas l’envoi.

```mermaid
flowchart TD
    U["Personne qui suit ses habitudes"] -->|"Définit ses objectifs et déclare ses actions"| H["Habitudes"]
    H -->|"Affiche les séances et la progression"| U
    H -.->|"Demande prévue pour la cible mobile"| N["Notifications du téléphone"]
    N -.->|"Rappel envisagé"| U
```

**Erik** — Où est ChatGPT ? Je pensais le mettre à côté du téléphone.

**ChatGPT** — Dans le récit de conception, ChatGPT est un outil qui t’a aidé à préparer le dessin. Dans le parcours décrit ici, l’utilisateur peut déclarer une lecture sans envoyer son contenu à ChatGPT. Le placer sur ce trajet ferait croire que l’application a besoin de lui pour fonctionner.

<a id="d06"></a>

#### D06 · J’avais mis ChatGPT dans le trajet de toutes les lectures

*Exercice de dessin · Pièces 07, 08 et 17*

**Erik** — Dans mon dessin d’entraînement, j’ai relié l’utilisateur à Habitudes, Habitudes à ChatGPT et ChatGPT à la base. Je me suis dit que l’IA avait tellement participé au projet qu’elle devait bien apparaître dans son fonctionnement.

**ChatGPT** — Pose ton doigt sur la flèche entre Habitudes et ChatGPT. Quelle information passe par cette flèche au moment où tu confirmes le premier geste ?

**Erik** — Je voulais écrire « calculer les points ». Mais je viens de faire ce calcul à la main. Si la difficulté est déjà connue, il suffit d’appliquer la règle choisie.

**ChatGPT** — As-tu trouvé dans le code ou dans le rapport un envoi de la lecture à un modèle chargé d’attribuer ce nombre ?

**Erik** — Non. J’ai confondu l’outil qui m’a aidé à écrire la règle avec le programme qui l’applique.

**ChatGPT** — Reprends une deuxième flèche. Tu as placé le professeur à côté de l’utilisateur. Quelle information particulière peut-il lire dans l’application grâce à son statut de professeur ?

**Erik** — Rien de prévu. Il peut l’essayer, mais il n’a pas de tableau de bord spécial pour consulter les habitudes des étudiants.

**ChatGPT** — C’est le même contrôle. Une personne importante pour la remise n’est pas automatiquement un rôle du produit. Si le professeur fait la démonstration, il joue ici le rôle de l’utilisateur ordinaire.

**Erik** — Je vais garder deux feuilles. Sur celle du projet, je dessine qui a conçu, conseillé, développé et évalué. Sur celle du logiciel, je dessine qui demande quoi pendant son utilisation.

**Vérification sur une seule action** — Retirer provisoirement chaque flèche et demander ce qui cesse de fonctionner. Retirer le lien avec le stockage empêche de retrouver la séance après redémarrage. Retirer ChatGPT du parcours d’exécution ne change pas la formule déjà programmée. La déclaration d’utilisation de l’IA reste indispensable au récit de conception.

[Retour au parcours des corrections](#incidents)

### 25 — C4 niveau 2, où sont conservées les informations ?

**Erik** — Au niveau 1, tout est dans un rectangle. Qu’est-ce que j’ajoute au niveau 2 ?

**ChatGPT** — Tu ouvres le rectangle pour montrer les grandes parties qui s’exécutent ou conservent les données. Le mot « conteneur » dans C4 désigne ici ce genre d’unité. Il n’implique pas que Docker ait déjà été choisi.

**Erik** — J’avais choisi une fenêtre avec des boutons, écrite en Python. Quand je ferme la fenêtre, comment faire pour retrouver mon livre demain ?

**ChatGPT** — Il faut que le programme puisse confier les informations à un stockage durable. Pour le prototype initial, la pièce 09 prévoit PostgreSQL sur l’ordinateur. L’application Python se sert d’un connecteur pour lui parler. Psycopg 3 a été proposé pour ce rôle.

**Lecture du 6 décembre · Deux parcours distincts**

```mermaid
flowchart TD
    U["Utilisateur"] -->|"Prototype individuel"| B["Application Python avec CustomTkinter"]
    B -->|"Connecteur Psycopg 3 proposé"| P["PostgreSQL local"]
    U -.->|"Produit mobile envisagé"| M["Application iOS"]
    M -->|"Conserve une copie sur le téléphone"| S["SQLite embarqué"]
    M -.->|"Échange par HTTPS à la reconnexion"| A["API proposée avec FastAPI"]
    A -.->|"Conserve les données du service"| D["PostgreSQL distant"]
```

**Erik** — Je croyais que j’avais refusé SQLite. Pourquoi est-il encore dans mon diagramme ?

**ChatGPT** — Parce qu’il y a deux décisions. Pour la base du prototype sur ordinateur, tu as retenu PostgreSQL. Pour une future copie embarquée dans un téléphone, le document propose SQLite. Une solution peut être écartée pour un rôle et pertinente pour un autre.

**Erik** — Si j’utilise l’application sur mon Mac avec PostgreSQL local et que je coupe Internet, je peux donc dire que la synchronisation fonctionne ?

**ChatGPT** — Une installation qui communique sur le même ordinateur peut continuer à fonctionner sans Internet. La synchronisation demande autre chose. Il faut créer une modification alors que l’autre système est inaccessible, la conserver puis la transmettre sans doublon lorsque la liaison revient. Le premier essai ne démontre pas le second.

### 26 — C4 niveau 3, qui a le droit de décider ?

**Erik** — J’ai compris où se trouve ma lecture, mais je ne vois toujours pas qui décide si elle mérite des points.

**ChatGPT** — Au niveau 3, on regarde à l’intérieur de l’application Python du projet initial. Si tu appuies sur « Valider », l’interface recueille ton choix. Le service des réalisations retrouve la séance. Le moteur XP calcule la conséquence. La partie qui communique avec la base conserve le résultat. Enfin, la progression est relue pour l’affichage.

| Partie de la pièce 10 | Question à laquelle elle doit répondre | Erreur si on lui donne trop de responsabilités |
|---|---|---|
| Interface | Qu’a choisi la personne ? | Le calendrier et le formulaire pourraient calculer deux gains différents. |
| Identités, objectifs et habitudes | À quoi cette séance est-elle rattachée ? | Une action partagée pourrait être recopiée plusieurs fois. |
| Planification et réalisations | Quelle séance est visée et que sait-on de son état ? | On pourrait déclarer une action pour la mauvaise date. |
| Moteur XP | Quelle variation correspond aux règles ? | Un même appui pourrait produire plusieurs récompenses. |
| Progression | Quel solde et quel niveau afficher ? | L’addition naïve de plusieurs vues pourrait gonfler le total. |
| Dépôt de données | Quelles informations lire ou conserver ensemble ? | Après une erreur, la séance et ses points pourraient se contredire. |

**Erik** — Quand tu écris « service », est-ce que je dois payer un abonnement pour chaque service ?

**ChatGPT** — Dans ce dessin, un service peut être une partie du même programme Python. Le rapport 17 parle de monolithe modulaire. Un seul programme rassemble plusieurs parties organisées selon leur rôle. On peut séparer les responsabilités sans installer six applications indépendantes.

**Erik** — Est-ce que je pourrais expliquer les trois dessins avec une seule phrase chacun ?

**ChatGPT** — Essaie.

**Erik** — Niveau 1, je montre pour qui est l’application et ce qui l’entoure. Niveau 2, je montre où le programme fonctionne et où il garde les informations. Niveau 3, je montre ce qui se passe à l’intérieur quand j’enregistre une action.

**ChatGPT** — Garde ces trois phrases. Si le professeur demande seulement les deux premiers niveaux, le troisième reste une aide pour expliquer les règles.

### 27 — Le modèle de données, ou comment éviter de recopier la même lecture

*Repères · Modèle 11 et dictionnaire 12.*

**Erik** — Je commencerais avec un fichier Excel. Une ligne par activité et des colonnes pour le nom, l’objectif, le jour et les points. Qu’est-ce qui pourrait poser problème ?

**ChatGPT** — Essaie avec une seule lecture qui sert deux objectifs. Tu as lu le même paragraphe pour avancer dans ton roman et pour travailler ton français. Combien de lignes écris-tu ?

**Erik** — J’en écris deux pour montrer les deux objectifs. Si je fais ensuite la somme des points, ma lecture rapporte le double.

**ChatGPT** — On va séparer l’objet et les relations qui lui donnent du sens. Appelons la lecture H1. On crée deux objectifs O1 et O2. Ensuite on écrit deux associations entre l’habitude et les objectifs. La séance du lundi n’est enregistrée qu’une fois.

| Fiche fictive | Contenu | Nombre d’objets distincts |
|---|---|---:|
| Identités I1 et I2 | Lecteur régulier et francophone autonome | 2 |
| Objectifs O1 et O2 | Terminer le roman et enrichir mon vocabulaire | 2 |
| Habitude H1 | Lire après le dîner | 1 |
| Liens O1–H1 et O2–H1 | Deux objectifs utilisent cette lecture | 2 |
| Occurrence OC1 | Lecture prévue lundi à 20 h | 1 |
| Réalisation R1 | Premier geste confirmé à 20 h 12 | 1 |

**Erik** — H1, O1, OC1… c’est moi qui dois inventer ces codes dans l’application ?

**ChatGPT** — Non. Ce sont des codes courts pour l’exercice. Dans la conception, les identifiants peuvent être générés sous forme d’UUID, de longues références conçues pour distinguer les objets. Tu peux modifier le titre sans perdre les liens, car ils reposent sur une référence stable.

**Erik** — Et le « N » dans le dessin, c’est le nombre de personnes interrogées ?

**ChatGPT** — Dans une analyse statistique, N peut désigner l’effectif. Dans le dessin des données, il signifie « plusieurs ». Un utilisateur peut avoir plusieurs identités. Une identité peut avoir plusieurs objectifs et un objectif peut servir plusieurs identités. Dans le second cas, on parle d’une relation plusieurs à plusieurs.

**Vue pédagogique du modèle logique** — Les lignes intermédiaires matérialisent les associations du document 11. Le dessin ne fixe pas toutes les conditions d’activation. Les minimums facultatifs illustrent notamment les fiches en cours de construction.

```mermaid
erDiagram
    UTILISATEUR ||--o{ IDENTITE : "possède"
    IDENTITE ||--o{ IDENTITE_OBJECTIF : "participe"
    OBJECTIF ||--o{ IDENTITE_OBJECTIF : "soutient"
    OBJECTIF ||--o{ OBJECTIF_HABITUDE : "mobilise"
    HABITUDE ||--o{ OBJECTIF_HABITUDE : "contribue"
    HABITUDE ||--o{ ETAPE : "décrit"
    HABITUDE ||--o{ OCCURRENCE : "prévoit"
    OCCURRENCE ||--o{ REALISATION : "reçoit"
    REALISATION ||--o{ EVENEMENT_XP : "explique"
```

**Erik** — Pourquoi les étapes et les occurrences ne sont-elles pas exactement la même chose ?

**ChatGPT** — « Ouvrir le livre » est une étape que tu peux répéter. « Lundi soir » est une occasion de la faire. Pour trois soirs et deux étapes, tu peux avoir trois séances prévues et jusqu’à six réponses distinctes si tu réponds une fois pour chaque étape de chaque séance. La planification décrit le rythme. L’occurrence donne une date. La réalisation décrit la réponse.

<a id="d07"></a>

#### D07 · Une mauvaise correction qui effaçait encore plus d’informations

*Exercice sur papier · Pièces 11 et 12*

**Erik** — J’ai compris qu’en recopiant une lecture pour deux objectifs, je risque de compter dix points deux fois. J’ai donc préparé une correction. Quand deux lignes ont le même nom et le même jour, je supprime la deuxième.

**ChatGPT** — Essayons-la avant de l’approuver. Voici trois lignes fictives. Cache d’abord les deux premières colonnes et décide lesquelles représentent la même lecture.

| Séance | Objectif | Titre | Date | Heure | Gain de la séance |
|---|---|---|---|---|---:|
| OC-31 | O-1 | Lire | Lundi | 08 h | 10 |
| OC-31 | O-2 | Lire | Lundi | 08 h | 10 |
| OC-32 | O-1 | Lire | Lundi | 20 h | 10 |

**Erik** — Avec mon critère du nom et du jour, les trois lignes deviennent une seule lecture. Mais la personne a lu deux fois. Je viens de supprimer le soir en voulant retirer le doublon du matin.

**ChatGPT** — Alors que proposes-tu ?

**Erik** — Je rajoute l’heure. Les deux lignes de 8 h fusionnent et celle de 20 h reste séparée.

**ChatGPT** — Dans cet exemple précis, le total devient correct. Maintenant, imagine deux livres différents, deux séances enregistrées à la même minute ou une correction de l’heure de la première lecture. Quelle information te permettrait de retrouver la séance malgré ces changements ?

**Erik** — La référence OC-31. Les deux premières lignes montrent la même séance parce qu’elles ont la même référence. Elles ne sont pas inutiles pour autant. L’une indique sa relation avec O-1 et l’autre avec O-2.

**ChatGPT** — Voilà. Pour savoir combien d’occasions distinctes sont représentées, compte OC-31 et OC-32. Pour savoir à quels objectifs elles contribuent, conserve toutes les associations. Pour savoir combien de points ont été réellement attribués, reviens au registre des mouvements. Une séance peut recevoir plusieurs écritures si elle est corrigée plus tard.

**Erik** — Donc compter des séances différentes ne suffit pas encore pour totaliser les points. Si la personne revient sur sa réponse, je dois retrouver le crédit et la correction.

**ChatGPT** — Fais le contrôle final sur une feuille. Inscris +10 pour OC-31, +10 pour OC-32, puis −10 pour une correction qui retire la confirmation d’OC-32. Il reste deux références de séance, trois mouvements et un solde de dix. À la question « combien ? », il faut d’abord préciser ce que tu comptes.

[Retour au parcours des corrections](#incidents)

### 28 — Lire le dictionnaire sans avoir appris SQL

**Erik** — Je tombe sur `id UUID PK`. J’ai l’impression de lire trois abréviations à la suite et aucune ne me dit ce que je dois faire.

**ChatGPT** — Déplions-les. `id` est le nom du champ. UUID indique le type de référence proposé. PK signifie *primary key*, la clé qui permet de retrouver une fiche de manière unique. Une FK, *foreign key*, est une référence à la fiche d’une autre table.

**Erik** — Donc, dans l’identité, il y a une référence qui dit à quel profil elle appartient. Et dans l’association entre identité et objectif, il faut deux références.

**ChatGPT** — Oui. Le couple peut former une clé composée. Si I1 est déjà reliée à O1, le même couple ne doit pas être ajouté une seconde fois. En revanche I2 peut, elle aussi, être reliée à O1.

**Les quatorze entrées de la pièce 12.** Les champs sont ceux du modèle logique initial. Les identifiants de l’exercice sont fictifs.

| Entrée | Principaux champs | Question | Exemple |
| --- | --- | --- | --- |
| `utilisateur` | id | À qui appartient le dossier ? | U1 désigne le profil de démonstration. |
| `identite` | id, utilisateur_id, nom, statut | Qui veux-je devenir ? | I1 correspond au lecteur régulier du profil U1. |
| `objectif` | id, utilisateur_id, titre, statut | Quel résultat est visé ? | O1 désigne le roman à terminer. |
| `habitude` | id, utilisateur_id, titre, type, statut | Quelle activité se répète ? | H1 correspond à la lecture du soir. |
| `identite_objectif` | identite_id, objectif_id | Pour quelle identité cet objectif compte-t-il ? | Le couple I1 et O1 forme une association unique. |
| `objectif_habitude` | objectif_id, habitude_id | Quelle activité aide à atteindre ce but ? | Les paires O1–H1 et O2–H1 partagent H1. |
| `etape` | id, habitude_id, ordre, durée, difficulté, facultative | Par quoi commencer ? | La première étape consiste à ouvrir le livre. |
| `planification` | id, habitude_id, jours, heure, version | Quel rythme s’applique ? | La première version prévoit lundi et jeudi à 20 h. |
| `occurrence` | id, habitude_id, échéance, version_planification | Quel rendez-vous est concerné ? | OC1 correspond au lundi de cette semaine. |
| `realisation` | id, occurrence_id, etape_id, statut, horodatage | Qu’ai-je déclaré et quand ? | R1 conserve le résultat du premier geste de lundi. |
| `evenement_xp` | id, realisation_id, variation, clé unique, version | D’où vient le mouvement de points ? | Un gain de dix est relié à R1. |
| `bareme_xp` | id, type_entite, version, coefficient, actif | Quelle règle explique le niveau ? | Pour cette version, une habitude utilise le coefficient 50. |
| `rotation_xp` | habitude_id, position | À qui attribuer le prochain reste ? | La position de partage de H1 est mémorisée. |
| `synchronisation` | operation_id, statut, horodatage | Le message a-t-il déjà été reçu ? | L’opération A17 est reconnue à son retour. |

**Erik** — Le document 12 mentionne qu’une réalisation a un identifiant d’étape. Pour le téléphone, si je déclare seulement un résultat quotidien, à quelle étape dois-je le rattacher ?

**ChatGPT** — Tu viens de trouver une limite de la première représentation. Le dictionnaire seul ne précise pas comment rendre cette référence facultative ou décrire un bilan quotidien distinct. Il faut clarifier le modèle de réduction avant de transformer mécaniquement chaque ligne du tableau en instruction SQL.

**Erik** — Et l’association entre un objectif et une habitude dit qu’ils sont reliés. Mais comment savoir qu’ils n’étaient pas encore reliés la semaine dernière ?

**ChatGPT** — La paire d’identifiants seule ne suffit pas à dater une relation. Si tu veux préserver le sens des crédits passés, il faut aussi garder l’évolution des liens ou leur contexte au moment de la réalisation. Les échanges techniques suivants ont précisé ce problème.

**Relecture du prototype livré** — Le fichier `docs/schema.sql` crée une table physique `habit_profile_records`, avec une clé `profile_id` et une colonne `records` de type JSONB. Les données d’un profil sont conservées ensemble dans un document structuré de PostgreSQL. Les quatorze entrées initiales décrivent ce qu’il fallait représenter. Elles ne constituent pas une liste des tables effectivement créées par la version web.

<a id="adr"></a>

## VII · Comment avons-nous choisi entre plusieurs solutions ?

<a id="papier"></a>

#### Construire le modèle à la main avec des fiches de papier

**Erik** — Les flèches entre les rectangles me restent difficiles à lire. Est-ce que je pourrais préparer les données avec des petits papiers pour voir ce que je devrais déplacer quand je change d’avis ?

**ChatGPT** — Oui. Prépare deux fiches bleues I1 et I2 pour les identités, trois vertes O1, O2 et O3 pour les objectifs et deux blanches H1 et H2 pour les habitudes. Utilise des bandes de papier pour les liens. Inscris le numéro aux deux extrémités de chaque bande. Le tableau est le plan de départ de cet exercice fictif.

| Fiche | Texte | Bandes posées au départ |
|---|---|---|
| I1 | Lecteur régulier | I1–O1 et I1–O2 |
| I2 | Francophone autonome | I2–O2 et I2–O3 |
| O1 | Terminer un roman | O1–H1 |
| O2 | Acquérir du vocabulaire | O2–H1 et O2–H2 |
| O3 | Mieux comprendre les conversations | O3–H2 |
| H1 | Lire après le dîner | Une seule fiche malgré les deux chemins par les objectifs. |
| H2 | Écouter un extrait puis en noter un mot | Une seule fiche même si elle est utile à O2 et O3. |

**Erik** — Je vois trois chemins qui me conduisent vers H1. I1 passe par O1 et O2. I2 passe par O2. Je pensais donc qu’il y avait trois lectures.

**ChatGPT** — Retourne la fiche H1 et écris une seule séance de lundi. Tu viens de séparer trois notions. Il y a trois chemins, deux identités distinctes et une seule séance. Si cette séance vaut dix, les deux identités éligibles peuvent recevoir cinq chacune, même si I1 a deux chemins vers H1.

**Erik** — Je vais retirer la bande O1–H1. Est-ce que la lecture disparaît pour I1 ?

**ChatGPT** — Cherche une autre route. I1 est toujours reliée à O2 et O2 à H1. La lecture reste accessible. C’est pourquoi vérifier uniquement l’objectif modifié ne suffit pas pour produire un aperçu d’archivage fiable.

**Erik** — Et si je retire ensuite O2–H1 ?

**ChatGPT** — H1 n’aurait plus aucun objectif. Le prototype protège le dernier rattachement lors d’un retrait de lien. Dans cet exercice, laisse la bande en place et ajoute d’abord une autre destination si tu veux vraiment déplacer la fiche. L’archivage direct est une autre opération avec sa propre confirmation.

**Erik** — Si j’efface le texte « Acquérir du vocabulaire » et que j’écris « Retenir dix mots par semaine », les bandes restent-elles valables ?

**ChatGPT** — Si c’est le même objectif dont tu précises le titre, sa référence O2 peut rester constante. Si tu remplaces en réalité l’apprentissage du vocabulaire par un autre projet sans rapport, demande-toi si relire les anciennes séances sous le nouveau titre aurait encore du sens. La possibilité informatique de renommer ne résout pas la question de l’interprétation historique.

#### La différence entre une règle de structure et une règle de temps

**Erik** — Maintenant que les bandes sont posées, est-ce que je peux expliquer ce qu’il s’est passé en novembre ?

**ChatGPT** — Seulement si tu sais quelles bandes existaient en novembre. Marque une date sur chaque bande. Pour celles qui sont retirées, garde une date de fin. Ton dessin devient capable de répondre à « qui était concerné à ce moment-là ? ». C’est un modèle pédagogique de la notion de période d’attribution.

| Date fictive | Changement | Qui peut recevoir le crédit d’une lecture réalisée ce jour-là ? |
|---|---|---|
| 2 novembre | H1 appartient à O1 sous I1 seulement. | I1 si l’ensemble du chemin est actif. |
| 6 novembre | I2 obtient un chemin actif vers H1. | I1 et I2 à partir de la prise d’effet du lien. |
| 8 novembre | Une lecture du 4, sauvegardée à temps, arrive tardivement. | On examine la configuration du 4, quand seul le premier chemin existait. |
| 10 novembre | I1 est suspendue et I2 reste active. | Pour une nouvelle lecture, le second chemin actif doit être examiné. |

**Erik** — Je regardais toujours la date à laquelle le message arrive. Il faut donc retrouver le moment de l’action, puis vérifier les informations qui étaient vraies à ce moment-là.

**ChatGPT** — Oui. Le cas V17 le démontre avec une différence d’une heure. Les quatre dates du tableau servent à apprendre à raisonner. Elles ne sont pas les dates d’une session réelle.

### 29 — Ce qu’on attend d’une décision d’architecture

*Repères · Registre 13, traces 07 et rapport 17.*

**Erik** — Je pourrais simplement écrire « PostgreSQL » dans mon rapport. Pourquoi existe-t-il encore un document ADR ?

**ChatGPT** — Imagine que tu reprennes le projet dans six mois. Tu vois PostgreSQL, et tu te demandes pourquoi tu ne peux pas simplement garder un fichier sur l’appareil. Un ADR, *Architecture Decision Record*, garde le contexte, la décision et sa conséquence. Cela permet de rediscuter le choix quand les conditions changent.

**Erik** — Comment faire quand le document dit seulement une phrase ?

**ChatGPT** — Nous allons prendre chaque ligne et la relire comme une question de débutant. Pour les six validations, nous avons ton message. Pour les autres, on s’appuie sur le registre. Les explications qui suivent développent les conséquences à titre pédagogique. Elles ne reconstruisent pas un vote ou une comparaison historique qui manquerait dans les pièces.

#### ADR-001 · Architecture modulaire

**Erik** — Pourquoi ne pas tout mettre dans le bouton « Valider », puisque c’est là que je clique ?

**ChatGPT** — Tu pourrais aussi déclarer une lecture depuis le calendrier. Si les deux boutons possèdent leur propre calcul, une correction risque de modifier un seul des deux. En isolant les règles, les deux parcours peuvent solliciter la même opération.

> **Choix documenté** — Vérifier une même séance depuis deux entrées et comparer les effets. La séparation facilite les essais mais demande des responsabilités bien définies.

#### ADR-002 · Python

**Erik** — Est-ce que choisir Python dit déjà à quoi ressemblera l’application ?

**ChatGPT** — Python est le langage retenu pour réaliser le prototype pédagogique. Il peut aussi bien vérifier une durée que préparer une page. L’apparence dépend de l’outil d’interface. Cette distinction permet de garder le langage quand la présentation change.

> **Choix documenté** — Repérer une règle que l’on peut expliquer avant d’avoir dessiné la fenêtre.

#### ADR-003 · PostgreSQL

**Erik** — Pourquoi installer un logiciel qui garde les données si je sais déjà faire un tableau ?

**ChatGPT** — Un tableau explique bien l’idée. Une base peut aussi contrôler les références, refuser une association en double et conserver ensemble plusieurs changements. PostgreSQL est le choix explicite pour le prototype. SQLite et MySQL figuraient parmi les possibilités écartées à ce niveau.

> **Validation explicite** — Il faut préparer un serveur de base de données. Le coût d’installation doit être pris en compte dans la démonstration.

#### ADR-004 · Priorité au fonctionnement hors ligne sur mobile

**Erik** — Quand le train entre dans un tunnel, est-ce que je dois attendre d’être arrivé pour dire que j’ai lu ?

**ChatGPT** — La cible mobile prévoit que le téléphone garde la réponse, puis la transmette plus tard. Il faut donner un état à cette réponse pour différencier une saisie locale d’une confirmation du serveur.

> **Choix documenté** — Prévoir une coupure, la reprise et un échec de transmission. Cette orientation ne constitue pas une preuve de fonctionnement sur mobile.

#### ADR-005 · Registre des XP

**Erik** — Pourquoi ne conserver que dix, puis remplacer dix par vingt quand je lis de nouveau ?

**ChatGPT** — Si demain tu trouves quinze, tu ne sauras pas pourquoi. En gardant les mouvements, tu peux retrouver les deux gains et la perte. Un solde est un résultat. Le registre conserve ce qui l’explique.

> **Choix documenté** — Recalculer le total à partir de mouvements distincts et conserver une correction identifiable.

#### ADR-006 · Répartition entière et rotation

**Erik** — Pourquoi choisir à tour de rôle qui reçoit le point restant ?

**ChatGPT** — Lors d’un partage égal entre trois identités, une division peut laisser un point. Une règle de rotation évite d’avantager systématiquement la même identité dans une série comparable. L’ancien registre appelle cette décision « plus forts restes ».

> **Choix documenté** — La somme distribuée doit être égale au total du mouvement. Pour une égalité, vérifier aussi plusieurs tours successifs.

#### ADR-007 · Barèmes versionnés

**Erik** — Si les valeurs changent dans le futur, comment expliquer le niveau que j’avais hier ?

**ChatGPT** — Conserve la version du réglage qui a servi. Les anciennes écritures restent lisibles. Un nouveau coefficient peut modifier les seuils sans qu’il soit nécessaire d’inventer de nouvelles réalisations.

> **Choix documenté** — Distinguer recalcul d’affichage et modification d’un événement historique.

#### ADR-008 · iOS puis Android

**Erik** — Pourquoi ne pas commencer les deux téléphones en même temps ?

**ChatGPT** — Commencer par une cible réduit le nombre de configurations à étudier dès le départ. Ce choix porte sur l’ordre de lancement du produit envisagé. Le prototype académique reste une autre étape.

> **Choix documenté** — Éviter de présenter la stratégie de lancement comme une publication déjà effectuée.

#### ADR-009 · Gains par étapes et difficulté

**Erik** — Si je me contente de mettre mes chaussures, est-ce que ça compte déjà pour quelque chose ?

**ChatGPT** — Tu as voulu reconnaître les étapes au lieu d’exiger une séance entière. La difficulté permet de différencier leur poids. La manière de valoriser le premier geste par rapport aux étapes supplémentaires a évolué ensuite.

> **Validation explicite** — Principe validé. Les montants précis sont des propositions séparées.

#### ADR-010 · Pénalité de 50 %

**Erik** — Pourquoi ne pas perdre tout ce que l’étape aurait rapporté ?

**ChatGPT** — Les alternatives documentées incluaient 25 % et 100 %. Tu as retenu la moitié. Le taux indique la proportion à appliquer à la récompense de référence. Il reste à fixer quelles circonstances autorisent une perte.

> **Validation explicite** — Taux validé. Comparer un solde suffisant et un solde inférieur à la perte prévue.

#### ADR-011 · Courbe quadratique

**Erik** — Pourquoi ne pas passer au niveau suivant tous les cinquante points ?

**ChatGPT** — Des intervalles constants auraient le même coût à chaque passage. La décision quadratique augmente l’écart entre les seuils. Une progression exponentielle a également été envisagée. Le choix reste à évaluer avec des pratiques réalistes.

> **Validation explicite** — Forme validée. Les coefficients sont des réglages proposés et distincts selon les entités.

#### ADR-012 · Niveaux sans plafond

**Erik** — Que faire lorsqu’une personne atteint la dernière ligne du tableur ?

**ChatGPT** — La ligne sert d’exemple. Une formule générale permet d’obtenir le seuil suivant. Le logiciel n’a pas à considérer la centième ligne comme la fin de la progression.

> **Validation explicite** — Absence de plafond fonctionnel validée. Vérifier un seuil au-delà des exemples fournis.

#### ADR-013 · CustomTkinter

**Erik** — Pourquoi avoir parlé d’une fenêtre de bureau avant de parler de pages web ?

**ChatGPT** — Le premier cadrage demandait un programme local en Python avec des boutons. CustomTkinter a été retenu parmi des options comprenant Tkinter et PySide6. L’exploration technique du 8 décembre a conduit à une interface dans le navigateur.

> **Validation explicite** — Choix explicite du 6 décembre, remplacé dans la version web. Conserver les deux dates.

#### ADR-014 · Psycopg 3

**Erik** — Python ne sait-il pas déjà ce qu’il faut mettre dans PostgreSQL ?

**ChatGPT** — Les règles en Python doivent pouvoir transmettre des demandes au logiciel de base de données et lire ses réponses. Le connecteur fournit cette communication. La pièce 13 donne à cette option le statut de proposition.

> **Proposition** — Vérifier d’abord la connexion, puis une vraie écriture et sa relecture. Le premier contrôle ne remplace pas le second.

#### ADR-015 · Archivage

**Erik** — Est-ce que je veux arrêter une activité pour un temps ou effacer tout ce que j’ai fait ?

**ChatGPT** — L’archivage permet de retrouver son histoire. Il a fallu ensuite clarifier la différence entre garder le solde existant et continuer à calculer des pertes. Les pièces 14 et 16 décrivent une règle initiale que le développement a modifiée.

> **Choix documenté** — Préparer deux contrôles différents, retrouver une ancienne lecture et comparer le solde avant et après une période inactive.

<a id="d08"></a>

#### D08 · Le jour où une décision explicite et une simple proposition ont changé de place

*Rectification documentaire · Pièces 07, 13 et 15*

**Erik** — Je voudrais préparer une page avec « mes décisions ». J’ai écrit « j’ai choisi les coefficients 50, 100, 200 et 300 ». Le tableau est dans mon dossier et on s’est servi de ces nombres plusieurs fois. Est-ce qu’il manque quelque chose ?

**ChatGPT** — Retrouve dans ton message de validation la ligne qui contient le coefficient de l’identité.

**Erik** — Je trouve « Quadratique » et « Non plafonné ». Je trouve aussi 50 %, mais c’est le taux de pénalité. Aucun de ces passages ne dit que le premier seuil de l’identité doit être fixé à deux cents.

**ChatGPT** — Regardons maintenant la feuille Paramètres. Le statut des quatre coefficients est « Proposé ». Le taux de pénalité est « Validé ». Même le nombre cinquante a deux significations dans cette histoire. L’un est un nombre de points dans une colonne. L’autre est un pourcentage appliqué à une récompense de référence.

**Erik** — J’ai probablement confondu le fait d’utiliser une valeur pendant un exercice et celui d’avoir tranché une discussion à son sujet.

**ChatGPT** — Tu peux préciser ce que tu as réellement fait. Tu as retenu la forme de la courbe. Pour pouvoir expliquer le passage d’un niveau au suivant, le projet a utilisé des coefficients qui rendent le calcul possible. Le développement peut employer une valeur proposée sans qu’elle ait été calibrée auprès du public.

**Erik** — Je vais écrire trois phrases indépendantes pour ne plus avoir à tout reprendre si un seul nombre change.

| Phrase de travail | Ce qui permet de la soutenir |
|---|---|
| « J’ai retenu une progression quadratique sans plafond. » | Message de validation reproduit dans la section 23. |
| « Le classeur illustre la courbe avec un coefficient de 200 pour l’identité. » | Feuille Paramètres et formules de la feuille Seuils. |
| « La pertinence de cette vitesse de progression reste à évaluer. » | Limites indiquées dans la spécification du moteur XP. |

**ChatGPT** — Cette correction est aussi une précaution pour les traces d’IA. Une recommandation développée sur plusieurs pages peut avoir l’air plus définitive qu’une décision exprimée en une ligne. Pour en connaître le statut, retourne à ce qui a été demandé, proposé, validé ou effectivement appliqué.

[Retour au parcours des corrections](#incidents)

### 30 — Comment éviter de choisir après avoir vu le résultat ?

**Erik** — À présent qu’on sait que le prototype est passé au web, je serais tenté de dire que le choix de CustomTkinter était une erreur dès le début.

**ChatGPT** — Pour l’évaluer honnêtement, reviens aux conditions initiales. L’application devait être locale, pédagogique et utilisée sur un ordinateur préparé. Une fenêtre Python répondait à cette contrainte. Quand il a fallu parcourir les écrans dans un navigateur et garder des règles communes à plusieurs interfaces, les critères ont évolué.

**Erik** — Je pourrais préparer une grille avec les mêmes questions pour chaque proposition.

| Question de comparaison | Bureau Python envisagé le 6 décembre | Web local retenu ensuite |
|---|---|---|
| Où se trouve l’interface ? | Une fenêtre de l’application. | Une page dans le navigateur. |
| Que faut-il faire démarrer ? | L’application de bureau et sa base locale. | Le serveur de l’application et la base. |
| Où devrait-on calculer les XP ? | Dans la partie métier de l’application. | Dans les contrôleurs partagés par les parcours web. |
| Qu’est-ce qui reste à faire pour iOS ? | Préparer une interface mobile et organiser les échanges de données. | Préparer un client mobile et le stockage hors ligne, même si certaines routes sont réutilisables. |
| Que peut-on vérifier sans utilisateur externe ? | La cohérence d’une saisie sur le poste préparé. | Les parcours locaux, les réponses HTTP et les règles métier. |

**ChatGPT** — Cette comparaison explique aussi pourquoi on peut garder certains choix pendant qu’un autre change. Le langage Python et PostgreSQL restent utiles dans les deux colonnes.

<a id="xp"></a>

## VIII · Concevoir la progression sans savoir programmer

### 31 — Lire les trois feuilles du classeur XP

*Repères · Spécification 14, classeur 15 et rapport 17. Tous les calculs de cette partie portent sur la proposition du 6 décembre, sauf mention explicite de la version web.*

**Erik** — Je viens de voir cent niveaux dans Excel. J’avais pourtant demandé qu’il n’y ait pas de niveau maximum. Est-ce que ma décision a été oubliée ?

**ChatGPT** — Ouvre d’abord les trois onglets. « Paramètres » contient les valeurs qui servent aux calculs. « Seuils » affiche cent exemples de niveaux. « Gains » met en regard cinq difficultés et leurs pénalités. Une feuille peut s’arrêter à cent lignes d’exemples tout en utilisant une formule qui peut continuer.

**Erik** — Comment reconnaître ce que j’ai validé dans la feuille « Paramètres » ?

**ChatGPT** — Les lignes de l’habitude, de l’objectif, de l’identité et de l’utilisateur indiquent « Proposé ». La dernière ligne porte la mention « Validé » pour la pénalité de 0,5. En pourcentage, cela fait 50 %. On va reprendre les valeurs sans leur donner un statut qu’elles n’ont pas.

### 32 — Un pourcentage de quoi ?

**Erik** — Si j’ai 80 points et que je manque une séance, est-ce que je tombe à 40 puisque j’ai choisi une pénalité de 50 % ?

**ChatGPT** — Il te manque une information. De quel nombre prend-on la moitié ? Dans la pièce 14, la base est le gain prévu de l’étape manquée. Pour une difficulté de trois, le gain proposé est dix multiplié par trois, soit trente. La moitié de trente fait quinze. Avec quatre-vingts points au départ, il t’en reste soixante-cinq.

| Difficulté | Gain proposé | Perte théorique si applicable | Étape partielle |
| --- | --- | --- | --- |
| 1 | 10 | -5 | 0 |
| 2 | 20 | -10 | 0 |
| 3 | 30 | -15 | 0 |
| 4 | 40 | -20 | 0 |
| 5 | 50 | -25 | 0 |

**Erik** — Quand tu écris moins quinze, est-ce que le programme peut aussi me faire descendre en dessous de zéro ?

**ChatGPT** — La proposition fixe un minimum de zéro. Si tu n’as que huit points, on peut réellement en retirer huit. La différence de sept ne devient pas une dette. C’est important si on doit ensuite corriger la déclaration.

**Erik** — Et si je réalise seulement une partie de l’étape ?

**ChatGPT** — Dans cette première proposition, une étape partielle a une variation nulle. Cela ne répond pas encore à la question de la séance entière. Imagine une première étape complète et une deuxième étape partielle. Faut-il parler de succès, de séance partielle ou de minimum atteint ? La spécification dit explicitement que l’agrégation des statuts doit encore être précisée.

### 33 — L’exemple qui révèle un problème dans le premier barème

**Erik** — J’avais choisi un premier geste très facile pour donner envie de commencer. Essayons une lecture avec une première étape de difficulté un et une deuxième, facultative, de difficulté trois.

**ChatGPT** — D’accord. Le premier geste vaut dix. L’étape supplémentaire vaut trente. Si tu termines les deux, le gain proposé est de quarante. Que se passe-t-il si tu ouvres le livre et que tu indiques explicitement ne pas avoir fait la suite ?

**Erik** — Dans la première règle, l’étape facultative non réalisée me coûte quinze. Je gagne dix et je perds quinze. Je viens de commencer, mais mon bilan serait négatif.

**ChatGPT** — Prenons un solde initial de vingt pour que le minimum à zéro ne modifie pas le calcul. Tu passes de vingt à trente puis de trente à quinze. Tu finis cinq points plus bas qu’avant d’avoir commencé. Le mot « facultative » devient difficile à défendre si l’option non réalisée entraîne une perte.

| Même scénario de lecture | Proposition du 6 décembre | Version technique ultérieure |
|---|---:|---:|
| Solde de départ | 20 | 20 |
| Première étape confirmée | +10 | +10 |
| Étape facultative de difficulté 3 explicitement non réalisée | −15 | 0 |
| Solde à la fin de cet exemple | 15 | 30 |

**Erik** — Je comprends mieux pourquoi nous avons eu besoin de reprendre les règles avant le développement. Ce n’est pas juste une question de changer un nombre dans le tableur. Ça change ce que ressent quelqu’un qui a fait un effort.

**ChatGPT** — La comparaison révèle une tension de conception. Pour savoir ce que ressentent effectivement les personnes, il faudrait leur faire essayer les deux situations. La version développée donne dix au premier geste, un à cinq par étape facultative complète et aucune pénalité pour une option inachevée. Elle distingue aussi les échecs consécutifs. Ces précisions appartiennent à la suite du projet.

### 34 — Les points qui se voient à plusieurs endroits

**Erik** — Je fais une seule lecture qui vaut dix points. Elle correspond à deux objectifs et à trois identités. Si j’ouvre toutes les pages et que j’additionne les nombres, est-ce que je retrouve forcément dix ?

**ChatGPT** — Pense à une dépense de dix euros que tu peux retrouver dans la catégorie « livres » et dans la liste « dépenses du lundi ». Tu n’as pas payé deux fois. Ici, le registre contient un mouvement de dix points. Chaque objectif associé peut montrer les dix points auxquels il a contribué. Les identités éligibles se partagent la valeur conformément à la règle de répartition.

**Erik** — Si les deux objectifs montrent dix chacun, je dois éviter d’additionner les deux écrans pour calculer le total de l’utilisateur.

**ChatGPT** — Exact. On appelle projection une façon de regarder les informations d’origine. Pour vérifier le total, reviens à la liste des événements uniques. Pour comprendre pourquoi une lecture est pertinente pour un objectif, regarde la relation entre les deux.

<a id="d09"></a>

#### D09 · Une correction juste sur une séance, injuste sur plusieurs semaines

*Exercice de conception · ADR-006 et contrôle V12*

**Erik** — J’ai une solution simple pour le point qu’on ne peut pas partager en trois. Je le donne toujours à l’identité qui apparaît la première dans la liste. La somme fait bien dix. Qu’est-ce qui pourrait encore rater ?

**ChatGPT** — Explique pourquoi tu as choisi la première.

**Erik** — Parce qu’il faut bien choisir quelqu’un. Si je change l’ordre au hasard, je ne saurai pas expliquer pourquoi la personne voit quatre d’un côté et trois de l’autre.

**ChatGPT** — Conservons ton choix sur six séances identiques. Pour chacune, donne quatre à la première identité et trois à chacune des autres. Calcule les totaux.

**Erik** — A obtient vingt-quatre. B et C ont dix-huit. Au total, soixante. J’ai conservé tous les points et j’ai créé six points d’écart entre des identités qui ont participé exactement de la même façon.

**ChatGPT** — Tu avais vérifié l’invariant de somme, c’est-à-dire la propriété qui doit rester vraie à chaque séance. Il nous faut une deuxième propriété pour examiner l’équité à travers le temps. Pour un groupe fixe de trois identités et six mouvements identiques, quel total veux-tu obtenir ?

**Erik** — Vingt pour chacune. Je peux donner le point supplémentaire à A, puis à B, puis à C, et recommencer. J’ai besoin de connaître la personne qui l’a reçu la dernière fois.

**ChatGPT** — Teste encore une situation. Ferme l’application après chaque séance. Si la position de départ est remise à zéro lors de chaque ouverture, tu retrouves le défaut initial. Le calcul du partage et la conservation de la position sont deux décisions liées.

| Méthode sur six séances fictives | A | B | C | Total | Plus grand écart |
|---|---:|---:|---:|---:|---:|
| Même bénéficiaire à chaque fois | 24 | 18 | 18 | 60 | 6 |
| Rotation conservée, groupe fixe | 20 | 20 | 20 | 60 | 0 |

**Erik** — Je comprends pourquoi le test V12 ne regarde pas uniquement le solde de l’utilisateur. Même quand ce solde est parfait, l’attribution peut être mauvaise.

**ChatGPT** — L’atelier expérimental de la quatrième étape reprend cette intuition sur deux séances dans une copie du code. On pourra y voir une répartition incorrecte de six, six et huit alors que le total vaut toujours vingt.

[Retour au parcours des corrections](#incidents)

### 35 — Comment partager dix points en trois sans décimales ?

**Erik** — J’ai essayé de diviser dix par trois. Ma calculatrice affiche beaucoup de trois après la virgule. Le document exige des nombres entiers.

**ChatGPT** — Donne trois points à chaque identité. Combien en as-tu distribués ?

**Erik** — Neuf. Il m’en reste un. Je peux donner quatre à la première, trois à la deuxième et trois à la troisième.

**ChatGPT** — Si tu recommences demain de la même façon, qui sera avantagé ? La rotation sert à faire passer ce point supplémentaire à l’identité suivante lorsque les mêmes identités restent admises.

| Séance fictive | Identité A | Identité B | Identité C | Total du mouvement |
|---|---:|---:|---:|---:|
| Lundi | 4 | 3 | 3 | 10 |
| Mardi | 3 | 4 | 3 | 10 |
| Mercredi | 3 | 3 | 4 | 10 |
| Total après trois séances | 10 | 10 | 10 | 30 |

**Erik** — Pourquoi conserver la position de la rotation quand on ferme l’application ?

**ChatGPT** — Si le programme oublie à qui il vient de donner le point supplémentaire, il peut recommencer chaque jour par A. La ligne `rotation_xp` du dictionnaire garde la mémoire nécessaire. Si aucune identité n’est active, la spécification prévoit de geler l’allocation et de la réexaminer à la restauration. On ne peut évidemment pas diviser par zéro.

**Erik** — Et si la même identité est reliée à mon habitude par deux chemins ?

**ChatGPT** — Il faut travailler sur les identités distinctes admises à la répartition. Deux chemins ne créent pas deux personnes ni deux identités. Les cas de changement de liens méritent un test spécifique pour éviter qu’un événement ancien soit compté une seconde fois.

### 36 — Pourquoi le niveau 1 commence-t-il à zéro ?

**Erik** — Je n’ai jamais utilisé une courbe quadratique pour décrire une habitude. Est-ce que tu peux commencer avec le niveau le plus simple ?

**ChatGPT** — Le classeur utilise la formule `seuil = k × (n − 1)²`. La lettre n désigne le niveau que tu veux atteindre et k règle la vitesse de progression. Prends l’habitude, pour laquelle k vaut cinquante dans l’exemple. Pour le niveau un, calcule d’abord un moins un.

**Erik** — Ça fait zéro. Zéro multiplié par zéro donne zéro. Puis cinquante fois zéro donne zéro. Je commence au premier niveau même si je n’ai encore rien fait.

**ChatGPT** — Pour le niveau deux, tu obtiens cinquante fois un fois un. Pour le niveau trois, cinquante fois deux fois deux, soit deux cents. La différence entre ces seuils vaut cent cinquante.

| Niveau | Habitude | Objectif | Identité | Utilisateur |
| --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 0 | 0 |
| 2 | 50 | 100 | 200 | 300 |
| 3 | 200 | 400 | 800 | 1200 |
| 4 | 450 | 900 | 1800 | 2700 |
| 5 | 800 | 1600 | 3200 | 4800 |
| 10 | 4050 | 8100 | 16200 | 24300 |
| 100 | 490050 | 980100 | 1960200 | 2940300 |

**Erik** — Si j’ai cent quatre-vingt-dix-neuf points, il me manque un point pour le niveau trois. Est-ce qu’on arrondit à deux cents ?

**ChatGPT** — Non. Un seuil doit être atteint. Tu restes au niveau deux. La formule inverse, `1 + partie entière de la racine carrée de (XP / k)`, permet de retrouver le niveau à partir du solde. Tu peux aussi chercher la dernière ligne dont le seuil ne dépasse pas ton solde.

**Erik** — Je préfère commencer avec le tableau. À 200, je suis au niveau trois pour l’habitude. Est-ce pareil pour l’identité ?

**ChatGPT** — Le coefficient proposé pour l’identité est deux cents. À deux cents points dans son propre solde, elle vient seulement d’atteindre son niveau deux. Il faut comparer chaque entité à sa colonne. On ne peut pas reconstruire le niveau d’une identité à partir du seul solde d’une habitude.

**Erik** — Je voudrais comprendre la formule dans la cellule pour pouvoir l’expliquer sans apprendre les symboles par cœur.

**ChatGPT** — Dans la feuille « Seuils », la cellule B4 correspond au niveau trois de l’habitude. Le classeur utilise `='Paramètres'!$B$2*($A4-1)^2`. La référence à la feuille « Paramètres » va chercher cinquante. Les signes dollar maintiennent cette référence lorsqu’on recopie la formule. Dans `$A4`, la colonne A reste fixe et la ligne peut évoluer. Le symbole `^2` demande de multiplier le résultat par lui-même.

**Erik** — Et pour vérifier que cent n’est pas un plafond ?

**ChatGPT** — Calcule le niveau 101 sur papier. Pour l’habitude, le calcul devient 50 × 100 × 100, soit 500 000 XP. C’est une extrapolation de la formule, pas une ligne présente dans le fichier. Elle montre que le calcul ne s’arrête pas à la dernière ligne d’exemple.

### 37 — Que faire si les paramètres changent ?

**Erik** — Imaginons qu’on juge la progression trop lente. Si on change le nombre cinquante, est-ce que je dois réécrire toutes les anciennes lectures ?

**ChatGPT** — Sépare l’histoire des points du mode de lecture des niveaux. Une personne peut avoir accumulé 200 XP. Si le coefficient vaut 50, le seuil du niveau trois est 200. Si, dans une expérience fictive, on le remplace par 100, le troisième niveau passe à 400. La même personne aurait alors un autre niveau sans que son historique d’actions change.

**Erik** — Donc il faudrait savoir quelle version a produit l’ancien affichage. Sinon la personne croira qu’on lui a retiré des points.

**ChatGPT** — Oui. Le principe des barèmes versionnés consiste à identifier les règles utilisées et à rendre les changements explicables. La pièce 14 évoque aussi la possibilité d’un retour à une version précédente. Elle ne démontre ni l’existence d’une console d’administration complète ni la qualité psychologique de chaque réglage.

**Erik** — Quel serait mon premier essai si je voulais vérifier le calcul sans faire une vraie étude ?

**ChatGPT** — Prépare des cas très simples. Zéro, juste avant le seuil, exactement au seuil, puis juste après. Ajoute une perte supérieure au solde et trois répartitions de dix points. Tu pourras vérifier l’arithmétique. Pour calibrer les valeurs à long terme, il faudrait ensuite définir des scénarios de pratique et observer la progression sur plusieurs semaines. La pièce 14 signale que cette simulation de calibration n’a pas été effectuée à cette étape.

<a id="suite"></a>

## IX · Raconter ce que le logiciel doit faire dans l’ordre

#### Ce que le barème encourage et ce qu’il ne mesure pas

**Erik** — Si une personne ouvre son livre tous les soirs et une autre lit cinquante pages le dimanche, laquelle devrait être au niveau le plus élevé ?

**ChatGPT** — Avant de répondre, nommons l’unité de mesure. Le système de points reconnaît des actes déclarés selon une configuration. Le nombre de pages, la compréhension du texte et la stabilité d’une routine sont trois informations différentes. Ta question suppose que le niveau doit les résumer toutes à la fois.

**Erik** — Je pourrais comparer deux semaines fictives pour voir à quoi le réglage est sensible. Prenons quatre séances programmées et un supplément de difficulté quatre.

**ChatGPT** — Utilisons ici la règle web. Le premier geste vaut dix, le supplément complet ajoute quatre. Pour éviter de mêler plusieurs causes, on suppose que toutes les séances indiquées comme réalisées sont admissibles et que les autres journées de l’exemple ne déclenchent aucune perte.

| Série pédagogique | Premiers gestes confirmés | Suppléments complets admissibles | Gain avant toute pénalité |
|---|---:|---:|---:|
| A · Commencer quatre fois | 4 | 0 | 40 |
| B · Aller plus loin trois fois | 3 | 3 | 42 |
| C · Faire deux séances complètes | 2 | 2 | 28 |
| D · Commencer quatre fois et aller plus loin une fois | 4 | 1 | 44 |

**Erik** — B dépasse A de deux points, alors qu’A a commencé plus souvent. Donc même si j’ai donné un poids important au premier geste, je ne peux pas appeler le classement « nombre de jours réguliers ».

**ChatGPT** — C’est une observation utile. Elle découle de l’arithmétique. Elle ne nous dit pas qu’une personne va modifier son comportement à cause de cette différence. Si ton objectif est d’expliquer la régularité, garde un indicateur de dates distinct du score.

**Erik** — Que se passe-t-il si je donne cinq points à toutes les étapes que je crée moi-même ?

**ChatGPT** — Tu soulèves la question de la comparabilité. Un score individuel peut aider à suivre un parcours dont les règles sont connues. Comparer les utilisateurs entre eux supposerait que les difficultés, le nombre d’étapes et les occasions de pratiquer soient comparables. L’idée d’un classement social soulève donc un problème de mesure supplémentaire, en plus du partage des données.

**Erik** — J’aimerais préparer une question de recherche pour la suite, sans l’écrire comme une conclusion.

**ChatGPT** — Tu pourrais demander si l’affichage séparé des débuts de séance et du score aide une personne à comprendre pourquoi son niveau a changé. Prépare deux captures fictives avec les mêmes actions. Sur la première, affiche le total. Sur la seconde, ajoute l’historique des mouvements. Demande à la personne d’expliquer une correction de quatre points. Observe sa réponse avant de lui montrer le calcul. Ce serait un essai de compréhension, distinct d’une étude sur l’adoption durable de l’habitude.

### 38 — À quoi sert un diagramme de séquence ?

*Repères · Pièces 16 et 17. Les échanges ci-dessous explicitent les parcours prévus le 6 décembre. Les noms des messages sont pédagogiques.*

**Erik** — J’ai déjà dessiné les parties de mon application et les liens entre les données. Pourquoi le professeur pourrait-il encore me demander ce qui se passe quand je clique ?

**ChatGPT** — Parce qu’un dessin des parties ne te dit pas dans quel ordre elles agissent. Imagine que le logiciel affiche une réussite avant que la base confirme qu’elle l’a conservée. Si une panne arrive entre les deux, que verra la personne demain ?

**Erik** — Elle se souviendra d’avoir vu une réussite mais ne retrouvera aucune séance. Il faut donc distinguer le moment où elle clique et celui où on peut réellement lui dire que c’est enregistré.

**ChatGPT** — C’est exactement ce que l’ordre des échanges peut faire apparaître. Lis les lignes suivantes de haut en bas. Chaque colonne représente une personne ou une partie du logiciel.

```mermaid
sequenceDiagram
    actor E as Erik
    participant I as Interface
    participant S as Service métier
    participant P as PostgreSQL
    E->>I: Confirmer le premier geste
    I->>S: Envoyer la séance, le statut et la référence
    S->>P: Rechercher une confirmation antérieure
    P-->>S: Indiquer le résultat de la recherche
    alt Même opération déjà confirmée
        S-->>I: Renvoyer le résultat conservé
    else Nouvelle opération
        S->>S: Vérifier la séance et calculer la variation
        S->>P: Conserver ensemble la réponse et ses effets
        P-->>S: Confirmer la transaction
        S-->>I: Fournir la progression mise à jour
    end
    I-->>E: Présenter la confirmation
```

**Erik** — Si deux messages identiques arrivent presque ensemble, ils pourraient chacun demander « est-ce déjà là ? » et recevoir deux fois « non ». Est-ce que le dessin suffit pour empêcher cela ?

**ChatGPT** — Bonne objection. Le dessin explique l’intention. Le mécanisme de conservation doit aussi empêcher deux validations incompatibles. Les pièces 12 et 14 évoquent l’unicité des clés, les transactions et le verrouillage. Il faut ensuite tester le comportement dans une situation de concurrence. Une flèche sur le papier ne garantit pas la protection.

### 39 — Une confirmation qui se perd dans le train

**Erik** — Reprenons l’exemple du téléphone. J’ai compris qu’il devait garder ma saisie. À quel moment le problème des doublons arrive-t-il ?

**ChatGPT** — Le cas délicat arrive quand le serveur a bien enregistré la lecture mais que sa réponse se perd. Ton téléphone ne sait pas si l’envoi a échoué avant ou après l’enregistrement.

| Heure fictive | Ce que sait le téléphone | Ce que sait le serveur |
|---|---|---|
| 18 h 00 | La lecture est saisie sous la référence A17. | Aucune information reçue. |
| 18 h 02 | Le message est parti. La confirmation est attendue. | La lecture A17 et son gain ont été enregistrés. |
| 18 h 03 | La réponse n’est pas arrivée. | La première confirmation existe toujours. |
| 18 h 10 | Le téléphone renvoie A17 avec le même contenu. | La référence existe. Il retrouve la première réponse. |
| 18 h 11 | La confirmation arrive. L’attente prend fin. | Une seule opération a produit un effet. |

**Erik** — Si mon téléphone envoie une nouvelle référence à 18 h 10, est-ce qu’il devient plus difficile de reconnaître la répétition ?

**ChatGPT** — Oui. Il faut conserver la référence initiale pour répéter la même opération. C’est le sens de l’idempotence dans cet exemple. La confirmation peut être demandée à nouveau sans ajouter une deuxième récompense pour le même message.

**Erik** — Si à 18 h 15 j’ajoute que j’ai lu une deuxième page, je garde la référence ?

**ChatGPT** — Tu modifies le contenu. C’est une nouvelle décision concernant la même séance. Il faut distinguer la séance et les opérations qui la modifient. Une séance peut recevoir plusieurs changements, alors qu’une opération répétée conserve son identité.

**Relecture** — La cible mobile de la pièce 16 suppose une conservation locale et une retransmission. Le prototype web suivant vérifie le traitement côté serveur d’une répétition. La file d’attente autonome du navigateur demeure à développer.

### 40 — L’archivage, ou pourquoi il faut comparer plusieurs documents

**Erik** — J’ouvre le registre 13 et je lis qu’il faut préserver l’historique et le solde. Dans la pièce 16, les pénalités continuent jusqu’à zéro. Qu’est-ce que je dois répondre si on me demande ce qui se passe pendant les vacances ?

**ChatGPT** — Commence par annoncer la version que tu expliques. Dans les premières pièces, archiver conserve la trace et le solde disponible à cet instant. Les documents 14 et 16 permettent ensuite de continuer à débiter les anciennes échéances. Le mot « préserver » ne suffit donc pas à garantir un gel du solde pendant toute la période.

**Erik** — Essayons avec vingt points le jour du départ, puis trois échéances qui entraîneraient chacune cinq points de perte dans l’ancienne hypothèse.

| Moment | Ancienne hypothèse de débit de 5 à chaque échéance | Règle ultérieure pour une habitude entièrement archivée |
|---|---:|---:|
| Départ | 20 | 20 |
| Première échéance fictive | 15 | 20 |
| Deuxième | 10 | 20 |
| Troisième | 5 | 20 |

**ChatGPT** — Ce calcul illustre deux règles possibles. La version développée ensuite arrête les pénalités quand l’habitude est entièrement archivée. On vérifie séparément le cas où elle reste accessible par un autre objectif actif.

**Erik** — Donc si je mets seulement « progression en français » en pause, ma lecture peut continuer parce qu’elle appartient aussi à « terminer un roman ».

**ChatGPT** — Exact. Il faut regarder si la lecture elle-même reste active. C’est pourquoi l’aperçu des conséquences est utile avant de confirmer l’archivage. Dans l’ancienne exploration, on avait aussi envisagé de masquer un objectif uniquement depuis une identité. Cette idée historique n’autorise pas à supposer que toutes les opérations de la version suivante ont la même portée.

<a id="d10"></a>

#### D10 · Le sens du mot « archiver » a changé entre deux versions

*Divergence documentée · ADR-015, pièces 14 et 16, puis prototype*

**Erik** — Imaginons que je parte au Mexique pendant trois semaines. J’archive ma routine sportive en pensant la retrouver au retour. Si le nombre de points descend pendant mon absence, j’aurai l’impression d’avoir été sanctionné pour avoir demandé une pause.

**ChatGPT** — Relis exactement ce que promet le premier document. Il indique que l’historique et le solde sont préservés. Cela peut vouloir dire deux choses. Garder la valeur au moment de l’archivage, puis continuer à calculer des mouvements. Ou figer cette valeur jusqu’à la restauration. Les deux versions gardent une trace de ce qui existait avant.

**Erik** — Le mot « préserver » ne suffit donc pas. Je devrais écrire ce qui doit se passer pendant l’intervalle entre les deux clics.

**ChatGPT** — Oui. Décris quatre instants. Juste avant l’archivage, juste après, après plusieurs échéances, puis après la restauration. Si tu ne vérifies que les deux premiers, les deux interprétations peuvent sembler équivalentes.

**Erik** — Et si je contrôle seulement le solde au retour, une perte puis une compensation pourraient s’annuler.

**ChatGPT** — C’est pourquoi il faut aussi regarder le nombre de mouvements. Dans V16, le profil conserve dix points et une seule écriture après le délai contrôlé. On peut expliquer le maintien du solde sans supposer qu’une série invisible de pertes et de remboursements a eu lieu.

**Erik** — J’ai encore envie de raccourcir la règle en écrivant « les archives ne coûtent rien ». Est-ce précis ?

**ChatGPT** — Ajoute la condition essentielle. La règle ultérieure concerne une habitude entièrement archivée. Si tu retires seulement une identité et qu’une autre donne encore accès à la lecture, le calendrier peut continuer. Avant de conclure, il faut savoir si l’habitude elle-même a cessé d’être active.

**Formulation de contrôle pour la version développée** — Après l’archivage complet d’une habitude, l’écoulement des nouvelles échéances pendant cette période ne doit pas produire de pénalité de régularité. Conserver séparément les corrections autorisées d’actions antérieures et les effets d’une branche qui reste active. La première formulation de la pièce 16 reste visible dans l’historique des décisions.

[Retour au parcours des corrections](#incidents)

### 41 — Qu’est-ce que « conception terminée » voulait dire le 6 décembre ?

**Erik** — À la fin du rapport, je lis « Aucun test exécuté ». Pourtant, on parle de tests dans la matrice. Je ne veux pas donner deux informations contradictoires.

**ChatGPT** — Au 6 décembre, le dossier contient des scénarios à réaliser. Le rapport 17 le dit clairement. Les résultats d’exécution viennent du travail technique ultérieur. On peut parfaitement avoir défini les conditions de réussite avant d’avoir écrit le programme qui va les satisfaire.

**Erik** — Qu’est-ce que je devais transmettre à la personne chargée de développer ?

**ChatGPT** — Il fallait donner un point de départ suffisamment précis pour construire les écrans, puis indiquer les endroits où une réponse restait nécessaire avant de programmer une règle définitive.

| Sujet à transmettre | État au 6 décembre | Question à reprendre ensuite |
|---|---|---|
| Identité, objectifs et habitudes | Parcours et relations établis. | Quand une identité devient-elle active ? |
| Premier geste | Règle des deux minutes. | Deux minutes fixes ou durée maximale ? |
| Réduction | Type de comportement prévu. | Comment déclarer un résultat partiel et plusieurs occasions le même jour ? |
| Calendrier | Date, heure et statut à conserver. | Comment traiter un retard, un changement d’heure et une correction ? |
| XP | Six choix explicites et barème proposé. | Quand pénaliser et comment traiter une étape facultative ? |
| Liens multiples | Partage et conservation du total. | Que faire des gains passés quand les liens changent ? |
| Archives | Historique à préserver. | Faut-il maintenir ou suspendre les anciennes pénalités ? |
| Hors ligne | Cible mobile et séquence de synchronisation. | Quelles fonctions doivent rester accessibles quand le serveur disparaît ? |
| Stockage | PostgreSQL, modèle logique et contraintes. | Quelle représentation physique utiliser dans le prototype ? |
| Qualité | Essais à prévoir. | Quels résultats peut-on reproduire et quelles limites demeurent ? |

**Erik** — Ça veut dire que les 76 questions de la section 54 viennent en partie de ce genre de détails.

**ChatGPT** — Oui. Une grande partie de la conception consiste à repérer les situations où deux personnes pourraient lire la même phrase et programmer deux comportements différents. La suite du travail a regroupé les questions dans six domaines et des sujets transversaux.

<a id="versions"></a>

### 42 — Les changements que je dois connaître avant de présenter la version finale

**Relecture du 18 décembre · Comparaison avec les échanges techniques et les documents du prototype.**

| Sujet | Conception initiale | Version décrite après développement |
|---|---|---|
| Interface | Fenêtre Python avec CustomTkinter. | FastAPI et pages Jinja2, HTML, CSS et JavaScript. |
| Base de données | PostgreSQL local et modèle logique relationnel. | PostgreSQL conservé, données structurées en JSONB par profil. |
| Premier geste | Première étape de deux minutes dans les critères. | Durée maximale de deux minutes pour la construction. |
| Gains | Proposition de 10 × difficulté pour chaque étape. | Premier geste à 10 XP, supplément de 1 à 5 par étape facultative complète. |
| Étape facultative manquée | Pénalité envisagée dans la reconstruction du 6 décembre. | Pas de pénalité pour une option inachevée. |
| Réduction | Type prévu, calcul encore incomplet. | Bilan quotidien, gain complet de 10 ou partiel de 5 selon le résultat. |
| Pénalité | Taux retenu de 50 %, déclenchement à préciser. | Traitement à partir du deuxième échec consécutif admissible, sans dette. |
| Habitude entièrement archivée | Anciennes pénalités envisagées jusqu’à zéro. | Arrêt des pénalités pendant l’inactivité complète. |
| Rappels | Choix activable et désactivable. | Préférence enregistrée, diffusion effective à développer. |
| Hors ligne | Consultation et déclaration visées sur téléphone. | Répétition contrôlée côté serveur, file autonome du navigateur à développer. |
| Tests | Critères et essais futurs. | Le dossier ultérieur consigne 18 contrôles métier, 7 HTTP et 2 PostgreSQL. La section 56.1 rapporte une nouvelle exécution locale des 27 tests. |

**Erik** — Est-ce que je dois corriger tous les anciens documents pour qu’ils disent exactement la même chose que la dernière version ?

**ChatGPT** — Garde les anciennes décisions comme des étapes datées. Pour expliquer comment lancer et utiliser ce qui est remis, appuie-toi sur le README et les documents de la version web. Pour expliquer pourquoi tu étais parti sur une autre solution, utilise les pièces du 6 décembre. Le tableau permet de passer de l’une à l’autre sans effacer l’histoire.

<a id="sources"></a>

## X · Ce que je peux maintenant présenter

### 43 — Une répétition de soutenance avec mes propres mots

**Erik** — Je voudrais essayer de présenter les deux premières étapes sans lire mes notes. Pose-moi les questions qu’une personne pourrait me poser si elle ouvrait le dossier pour la première fois.

**ChatGPT** — Pourquoi cette application et pas simplement un agenda ?

**Erik** — Un agenda peut très bien me dire que je devais lire lundi. Dans mon projet, je veux aussi pouvoir retrouver pourquoi j’ai choisi cette lecture, quel premier geste était suffisant pour commencer et ce que j’ai effectivement déclaré. L’idée est de relier ce que je veux devenir à ce que je peux faire un soir difficile.

**ChatGPT** — Qu’as-tu appris grâce au questionnaire ?

**Erik** — J’ai appris à séparer plusieurs difficultés dans la manière de poser mes questions. Par exemple, manquer de temps, trouver une action trop difficile et ne pas réussir à lui donner une place régulière sont trois choses différentes. Avec le classeur dont je dispose ici, je peux montrer comment vérifier les calculs sur des données simulées. Je ne peux pas présenter ces chiffres comme une preuve de préférence des utilisateurs.

**ChatGPT** — D’où viennent les deux minutes ?

**Erik** — C’est une idée de départ inspirée de *Atomic Habits*. Pour l’application, il a fallu en faire une règle précise. Si la durée maximale est de deux minutes, une étape d’une minute doit être acceptée. Ce sont deux niveaux de travail différents, l’idée et sa traduction en comportement vérifiable.

**ChatGPT** — Pourquoi utiliser plusieurs objectifs pour une seule habitude ?

**Erik** — Une seule séance peut m’aider à finir un livre et à progresser en français. La montrer dans deux branches ne signifie pas que j’ai lu deux fois. C’est pour cette raison que j’ai besoin de distinguer la séance et les liens qui lui donnent du sens.

**ChatGPT** — Quel choix as-tu fait et quelle valeur a été proposée par l’IA ?

**Erik** — J’ai choisi le principe d’une récompense qui tient compte des étapes et de la difficulté. Dix fois la difficulté était une première proposition de calcul. En examinant le cas d’une option manquée, on voit qu’elle pouvait contredire l’idée de commencer facilement. La version technique a ensuite modifié cette règle.

**ChatGPT** — Quelle question poserais-tu à une personne qui essaie l’application ?

**Erik** — Je lui demanderais de préparer une lecture pour deux soirs, de confirmer uniquement le premier geste puis de me dire ce qu’elle comprend en regardant son calendrier. J’essaierais de ne pas lui indiquer où cliquer. Si elle reste bloquée, je noterais à quel moment. Cette séance permettrait d’examiner l’utilisation de l’interface. Elle ne montrerait pas encore si l’habitude se maintient pendant plusieurs mois.

**ChatGPT** — Et qu’est-ce que ChatGPT a apporté à ton travail ?

**Erik** — Je m’en suis servi pour organiser les questions, comparer les choix et traduire des situations ordinaires en règles compréhensibles. L’exemple le plus utile pour moi est celui d’une personne qui a commencé sans finir. Il oblige à distinguer le résultat du geste, les points, le calendrier et la manière dont on garde l’information. Pour l’expliquer, je peux repartir de mon exemple au lieu de réciter une définition technique.

### 44 — Retrouver la pièce qui permet de justifier chaque réponse

Les noms du tableau correspondent aux fichiers transmis pour cette relecture. La colonne de droite donne une question de vérification à poser en ouvrant la pièce.

| Pièce transmise | Sections et question de repérage |
| --- | --- |
| `01_Rapport_analyse_besoins(1).pdf` | 01 à 06 · Quel problème, quel public et quelles limites ? |
| `02_Questionnaire_et_resultats(1).xlsx` | 07 à 14 · Quelles colonnes et quelles réponses sont disponibles ? |
| `03_Analyse_statistique(1).pdf` | 12 à 15 · Quel dénominateur a servi aux pourcentages ? |
| `04_User_Stories(1).pdf` | 16 à 19 · Que souhaite faire la personne et comment le vérifier ? |
| `05_Backlog_MoSCoW(1).pdf` | 18 à 19 · Quelles priorités concernent le prototype ? |
| `06_Matrice_tracabilite(1).pdf` | 16 à 21 · Quel besoin relie chaque histoire à un essai ? |
| `07_Traces_IA(1).pdf` | 22 à 23 · Quelles décisions sont explicitement confirmées ? |
| `08_C4_Niveau_1(1).pdf` | 24 · Qui interagit avec le système ? |
| `09_C4_Niveau_2(1).pdf` | 25 · Que conserve chaque version et où ? |
| `10_C4_Niveau_3(1).pdf` | 26 · Qui calcule la conséquence d’une déclaration ? |
| `11_Modele_de_donnees(1).pdf` | 27 · Comment une seule lecture sert-elle deux objectifs ? |
| `12_Dictionnaire_de_donnees(1).pdf` | 28 · Comment relire les champs et les références ? |
| `13_Registre_ADR(1).pdf` | 29 à 30 · Pourquoi ce choix et quel est son statut ? |
| `14_Specification_moteur_XP(1).pdf` | 31 à 37 · Quelles règles et quelles ambiguïtés ? |
| `15_Baremes_XP(1).xlsx` | 31 à 37 · Comment refaire les calculs des trois onglets ? |
| `16_Diagrammes_de_sequence(1).pdf` | 38 à 40 · Dans quel ordre appliquer les opérations ? |
| `17_Rapport_conception_logicielle(1).pdf` | 41 à 42 · Que restait-il à vérifier le 6 décembre ? |

### 45 — Ce que je garde de cette première étape

**Erik** — Je reviens à ma case vide. Au début, je pensais devoir choisir entre une coche verte et une croix rouge. Maintenant, je sais que je dois d’abord demander si la séance était prévue, si la personne a répondu et quelle partie elle a réalisée.

**ChatGPT** — Et si je te demande ensuite combien elle mérite de points ?

**Erik** — Je dois encore connaître la règle applicable, le moment où elle s’applique et ce qui a déjà été enregistré. Une réponse manquante, un résultat partiel et une pénalité calculée ne sont pas la même information. Si je mélange ces trois choses, je peux produire un calendrier qui raconte une histoire fausse, même si le calcul est mathématiquement correct.

**ChatGPT** — Pour voir si tes choix tiennent dans l’application, reprenons la même semaine de lecture. Tu as défini les informations à garder. Il faut maintenant décider ce que la personne verra à l’écran et ce que le logiciel fera lorsqu’elle appuiera sur « Valider ».

**Erik** — Je voudrais pouvoir suivre une seule réponse depuis la case que je coche jusqu’au nombre de points qui s’affiche. Si le résultat ne correspond pas à ce que j’avais prévu, j’aimerais savoir où chercher l’explication.

**ChatGPT** — Alors gardons deux exemples sous les yeux. Le mardi, tu n’as rien indiqué. Le mercredi, tu as explicitement répondu que tu n’avais pas commencé. Partons de ces deux journées pour examiner le prototype.

---

[Retour au sommaire](#sommaire)

<a id="besoin"></a>

## XI · Du cahier des charges aux écrans · 8 et 9 décembre

### 46 — Que faut-il vraiment pouvoir montrer ?

*Conversation 1, lignes 23 à 652.*

#### Du cahier à la page de saisie

**Erik** — Sur le papier, j’aurais simplement dessiné une colonne pour chaque jour et coché les jours où j’ai lu. Je vois maintenant que les deux cases vides du mardi et du mercredi ne suffiront pas. Comment faire apparaître la différence sans compliquer la page ?

**ChatGPT** — Il faut que le programme distingue une réponse négative de l’absence de réponse. Avant de choisir les boutons ou les couleurs, écrivons les quatre journées en toutes lettres. Nous pourrons ensuite comparer ce tableau aux écrans, au calendrier et aux mouvements de points.

**Erik** — J’aimerais aussi être capable de dire ce que j’ai fait moi-même. Je ne veux pas apprendre par cœur une liste de technologies et donner l’impression que je sais toutes les utiliser.

**ChatGPT** — Pour chaque étape, garde trois questions en tête. Qu’as-tu demandé comme comportement ? Qu’est-ce que les échanges techniques indiquent que ton collègue et Codex ont construit ? Que peux-tu vérifier toi-même en utilisant le prototype ? Tu peux expliquer ces trois choses avec des degrés de certitude différents.

#### Une première fiche sur papier

| Jour | Ce que j’avais prévu | Ce que j’ai déclaré | Ce que je peux en conclure |
|---|---|---|---|
| Lundi | Ouvrir le livre puis lire trois pages | J’ai ouvert le livre | Le premier geste est confirmé. Les trois pages restent sans confirmation. |
| Mardi | Même consigne | Aucune réponse | Je ne sais pas ce qui a été fait. |
| Mercredi | Même consigne | Je n’ai pas commencé | J’ai une réponse négative explicite. |
| Jeudi | Même consigne | J’ai terminé les deux étapes | Je peux reconnaître la séance complète. |

**Erik** — Le lundi, pourquoi ne pas écrire directement que je n’ai pas lu les trois pages ?

**ChatGPT** — Parce que tu ne l’as pas dit. Tu as seulement confirmé le premier geste. Le tableau distingue ce qui est connu de ce que l’on serait tenté de supposer. Il va nous servir à relire l’application.

#### Ce que le prototype doit montrer

**Erik** — Je voudrais qu’on reprenne les documents du projet dans l’ordre. Si j’ouvre Habitudes pour la première fois, qu’est-ce que je dois pouvoir faire ?

**ChatGPT** — Dis-moi d’abord qui tu aimerais devenir. On va partir d’un exemple et regarder ce que chaque écran doit apporter.

**Erik** — J’aimerais devenir quelqu’un qui lit régulièrement. Pourquoi ne pas écrire directement « lire tous les jours » ?

**ChatGPT** — Tu pourrais. Mais si l’application te demande seulement « As-tu lu aujourd’hui ? », comment vas-tu répondre le soir où tu as ouvert le livre et lu une seule page ?

**Erik** — Je dirais que j’ai commencé. J’aimerais que ça compte, même si je n’ai pas lu autant que prévu.

**ChatGPT** — Voilà pourquoi les documents distinguent quatre choses. Ton identité, c’est « je suis un lecteur régulier ». Ton objectif pourrait être de terminer un livre ce mois-ci. Ton habitude serait de lire après le dîner. Ton premier geste serait d’ouvrir le livre et d’en lire quelques lignes. Chaque élément répond à une question différente.

**Erik** — Et demain, comment est-ce que je retrouve ce que j’ai fait aujourd’hui ?

**ChatGPT** — Il faut distinguer l’habitude, que tu définis une fois, de sa réalisation prévue pour une date précise. On appelle cette dernière une occurrence. Si tu lis lundi et mercredi, tu as une habitude et deux occasions de la pratiquer. C’est ce que le calendrier doit te permettre de retrouver.

**Erik** — Si ma lecture m’aide aussi à progresser en français, est-ce que je dois créer deux habitudes ?

**ChatGPT** — Une seule suffit. On peut la relier aux deux objectifs. Il faudra surtout éviter que le total général double quand la même séance apparaît dans deux branches.

**Erik** — Qu’est-ce qu’on peut laisser pour plus tard ?

**ChatGPT** — La première démonstration doit permettre de créer une branche, de planifier une action, de la déclarer et de retrouver son effet dans l’historique et la progression. Les rappels, l’arbre et les archives enrichissent ce parcours. Les comptes sociaux, les rencontres locales et les médailles peuvent attendre. Pour le mobile, les documents prévoient iOS puis Android, avec une utilisation hors connexion à terme.

**Erik** — Qu’est-ce qui reste ambigu dans les documents ?

**ChatGPT** — Trois questions touchent directement au calcul des points. Que signifie réussir quand tu veux réduire un comportement ? Que vaut une étape partielle ? Que devient un gain ancien quand tu modifies aujourd’hui les liens entre tes objectifs ? Il faut les résoudre avant de figer les règles.

### 47 — Garder CustomTkinter ou passer au web ?

*Conversation 1, lignes 654 à 949.*

**Erik** — Dans ma première conception, j’avais choisi CustomTkinter, Python et PostgreSQL. Qu’est-ce qui a motivé le passage au web ? Est-ce que le premier choix était irréaliste ?

**ChatGPT** — Il convenait à une démonstration sur un ordinateur préparé. La question qui a fait évoluer le choix, c’est celle de la personne qui va essayer l’application. Sur quel appareil va-t-elle l’ouvrir et que doit-elle installer ?

**Erik** — J’aimerais pouvoir lui montrer le parcours dans un navigateur. Est-ce qu’on peut garder le travail sur Python et PostgreSQL ?

**ChatGPT** — Oui. FastAPI reçoit les demandes, le code Python applique les règles, PostgreSQL conserve les résultats et Jinja2 prépare les pages HTML. Un peu de JavaScript suffit pour certaines interactions. Dans cette configuration, on peut tester les écrans sans développer immédiatement une application mobile.

**Erik** — Donc je peux envoyer mon adresse locale au professeur pour qu’il ouvre l’application depuis chez lui ?

**ChatGPT** — Non. Une adresse comme `127.0.0.1` désigne la machine de la personne qui l’ouvre. Pour une démonstration à distance, il faudrait héberger le service ou fournir de quoi le démarrer sur son ordinateur. C’est là que la question de l’installation va revenir.

**Erik** — Et si je veux passer à iOS plus tard ?

**ChatGPT** — Le calcul des points et la validation des actions pourront rester côté serveur si l’application mobile utilise l’API. Il faudra encore concevoir les écrans mobiles, enregistrer les actions sans réseau et gérer leur transmission à la reconnexion.

#### Quand je dis « l’application », de quoi est-ce que je parle ?

**Erik** — Je croyais que Python était l’application. Maintenant il y a HTML, CSS, JavaScript et PostgreSQL. Est-ce que ce sont cinq applications que je dois ouvrir ?

**ChatGPT** — Ouvre mentalement la page de lecture. Tu vois un titre, une case à cocher et un bouton. HTML décrit ces éléments. CSS permet de régler leur apparence, par exemple la taille des lettres ou l’espace entre les lignes. JavaScript peut réagir à certaines actions dans la page. Ces trois éléments concernent ce que ton navigateur affiche et manipule.

**Erik** — Et Python, où est-il dans tout ça ? Je n’ai jamais vu une fenêtre « Python » s’ouvrir quand je visite un site.

**ChatGPT** — Ici, Python travaille dans le programme qui répond au navigateur. Ce programme joue le rôle de serveur. Tu peux l’imaginer comme une personne qui reçoit une fiche, vérifie les réponses puis prépare une réponse pour toi. PostgreSQL est le logiciel chargé de conserver les données structurées dont ce programme a besoin.

**Erik** — Je pensais qu’un serveur était forcément une grosse machine dans un autre pays.

**ChatGPT** — Le mot peut désigner la machine ou le programme qui rend le service. Pour cette démonstration, un même ordinateur peut faire tourner le navigateur et le programme qui lui répond. Fermer l’onglet et arrêter ce programme sont donc deux actions différentes.

**Erik** — Je voudrais le reformuler. La partie que j’utilise est le *frontend*. La partie qui vérifie ce que je demande et qui communique avec la base, c’est le *backend*. Et les deux peuvent être sur mon Mac ?

**ChatGPT** — Oui. Pour vérifier que la distinction est claire, que se passerait-il si on changeait uniquement la couleur du bouton ?

**Erik** — Je verrais une différence, mais je n’aurais aucune raison de gagner plus de points.

**ChatGPT** — Et si on changeait le premier geste de dix à cinq points ?

**Erik** — On pourrait garder exactement le même bouton et obtenir un autre résultat. Je commence à voir pourquoi il fallait séparer l’affichage du calcul.

#### Un premier choix dont je dois pouvoir raconter l’histoire

**Erik** — Si le professeur lit « CustomTkinter » dans un ancien document et « FastAPI » dans le projet final, il risque de penser qu’on s’est trompés. Je dois supprimer la première version ?

**ChatGPT** — Garde la chronologie. CustomTkinter devait servir à construire les fenêtres d’une application de bureau. Avec le passage au web, c’est le navigateur qui affiche les pages. FastAPI reçoit les demandes et Jinja2 prépare le contenu de ces pages. On a conservé Python et PostgreSQL. Ce sont plusieurs responsabilités qui ont été redistribuées.

**Erik** — Donc je peux dire que la première proposition répondait au besoin de faire une démonstration sur mon ordinateur et que la suite du travail a privilégié un parcours dans le navigateur. Je dois aussi préciser qu’il faut encore démarrer le service.

**ChatGPT** — C’est exactement le compromis à expliquer. Le document qui garde la raison d’un choix d’architecture s’appelle ici un ADR. Dans le dossier remis, tu peux retrouver ce changement dans la décision WEB-01 de `docs/Architecture.md`.

<a id="d11"></a>

#### D11 · La fenêtre prévue et la page réellement démontrée

*Évolution documentée · ADR-013, conversations 1 et 3*

**Erik** — Sur une diapositive, je voudrais écrire « CustomTkinter a été remplacé par FastAPI ». Je crois que cela explique le changement en une seule ligne.

**ChatGPT** — Essaie de me montrer, dans cette phrase, quel outil prépare la case à cocher que la personne voit. Et quel outil reçoit les informations quand elle valide ?

**Erik** — J’ai mis le nom du nouveau langage à la place du nom de la fenêtre. Attends, FastAPI n’est même pas un langage. Python est encore là.

**ChatGPT** — Tu as trouvé la première difficulté. On ne compare pas deux éléments de même nature. Le premier choix associait une bibliothèque de fenêtres au code Python exécuté sur le poste. La version web distribue ce travail entre un navigateur, des modèles HTML, un programme serveur et des règles Python. Il faut nommer les responsabilités qui ont changé.

**Erik** — Je vais essayer sans vocabulaire technique. Avant, je voulais ouvrir une fenêtre directement sur mon ordinateur. Ensuite, le projet a été organisé pour que je puisse ouvrir les pages dans mon navigateur. Le programme qui reçoit mes réponses peut encore fonctionner sur le même ordinateur.

**ChatGPT** — Ajoute maintenant les noms au bon endroit.

| Question simple | Conception de bureau | Prototype web |
|---|---|---|
| Où la personne agit-elle ? | Fenêtre construite avec CustomTkinter. | Page HTML affichée par le navigateur. |
| Qui prépare ce qui est visible ? | Les composants graphiques du programme Python. | Les modèles Jinja2 et les données de la page, avec la présentation CSS. |
| Comment la saisie parvient-elle aux règles ? | Un événement de l’interface appelle le programme. | Le formulaire rejoint une route FastAPI qui prépare une demande au contrôleur. |
| Où retrouver le résultat ? | Dans la base PostgreSQL prévue pour le prototype. | Dans PostgreSQL, sous la représentation adoptée par le dépôt de données. |

**Erik** — Je comprends aussi pourquoi le professeur peut me demander ce que j’ai réutilisé. Il n’est pas nécessaire d’affirmer que les anciennes fenêtres ont été transformées automatiquement en pages.

**ChatGPT** — C’est une distinction importante. Le besoin, des décisions de calcul et des relations entre données pouvaient se transmettre. Pour prouver une réutilisation ligne par ligne d’une ancienne interface de bureau, il faudrait disposer de son code et comparer les versions. Le dossier permet surtout d’expliquer l’évolution du choix.

[Retour au parcours des corrections](#incidents)

### 48 — Comment Jinja2 fabrique-t-il une page ?

*Conversation 1, lignes 951 à 975.*

**Erik** — J’ai vu les mots « Jinja2 » et « Django Templates » dans les échanges. Je ne connais ni l’un ni l’autre. Pourquoi est-ce qu’on les compare ?

**ChatGPT** — Oui. Imagine que le serveur connaisse les trois habitudes prévues aujourd’hui. Tu écris une seule fois la manière d’afficher une habitude. Le moteur de modèles répète ce fragment pour chaque élément de la liste.

```html
{% for habitude in habitudes %}
  <li>{{ habitude.nom }}</li>
{% endfor %}
```

**Erik** — Si j’ajoute une quatrième habitude, je ne modifie donc pas le HTML à la main ?

**ChatGPT** — Exactement. C’est un exemple pédagogique. Le serveur fournit une liste différente et le même modèle produit quatre lignes. En revanche, le modèle n’a pas à décider si tu as droit à dix points. Le contrôleur doit déjà avoir pris cette décision.

#### Lire trois lignes de code comme une consigne écrite

**Erik** — Attends, je suis perdu dès la première ligne. Pourquoi il y a des accolades partout ? Est-ce que je suis censé écrire le nom de mon livre à l’intérieur ?

**ChatGPT** — Tu n’as rien à remplir dans ce morceau de code pour utiliser Habitudes. C’est la personne qui prépare la page qui l’écrit. Pour le comprendre, imagine que la liste du jour contienne seulement « Lire » et « Marcher ».

**Erik** — Pourquoi je vois « habitude » deux fois, avec et sans s ?

**ChatGPT** — Dans notre exemple, `habitudes` désigne la liste complète. `habitude` désigne l’élément qu’on regarde en ce moment. Lis la première ligne comme « pour chaque élément de la liste, refais ce qui est écrit en dessous ».

**Erik** — Et le point entre « habitude » et « nom » ?

**ChatGPT** — Il dit quelle information prendre sur cet élément. Une habitude peut avoir un nom, une fréquence et plusieurs étapes. Ici on veut son nom. Les doubles accolades indiquent où insérer le texte obtenu. Les balises `<li>` et `</li>` délimitent une ligne de liste.

**Erik** — Si j’essaie de le faire à la main, je prends d’abord « Lire », je l’écris, puis je prends « Marcher » et je l’écris en dessous. Après je m’arrête parce qu’il ne reste rien.

**ChatGPT** — C’est la bonne lecture. L’instruction `endfor` marque la fin du morceau à répéter. Ton navigateur reçoit ensuite les lignes déjà préparées. Pour ce petit exemple, le résultat visible serait le suivant.

- Lire
- Marcher

**Erik** — Si ma liste est vide, est-ce que le navigateur va expliquer que je dois commencer par créer une habitude ?

**ChatGPT** — Pas avec ces trois lignes seules. Elles ne produisent alors aucune ligne. Pour guider la personne, il faudrait prévoir un message comme « Rien de prévu aujourd’hui » et éventuellement un moyen de créer une habitude. C’est une idée d’interface que l’exemple nous permet de découvrir.

**Erik** — C’est justement le genre de détail auquel je n’aurais pas pensé. Devant une page blanche, je croirais que j’ai cassé quelque chose.

### 49 — Dessiner le parcours avant de brancher la base

*Conversation 3, lignes 1311 à 2016, puis conversation 2, lignes 980 à 1301. Les heures de Mexico placent la rédaction à 23 h 20 et la traduction à 23 h 26.*

**Erik** — Avant d’entrer dans les détails du serveur, j’aimerais suivre une personne depuis sa première visite. Comment sait-on si une User Story se traduit vraiment par une action possible ?

**ChatGPT** — Prends la création d’une habitude. Sur quelle page la personne arrive-t-elle ? Quel objectif voit-elle ? Que doit-elle saisir ? Où se retrouve-t-elle après avoir enregistré ? Si l’on ne sait pas répondre à la dernière question, il manque une partie du parcours.

**Erik** — Faisons le trajet pour la lecture.

**ChatGPT** — Tu ouvres tes identités, tu choisis celle de lecteur, puis l’objectif « terminer un livre ». Dans le formulaire, tu définis le premier geste et les jours de lecture. Une fois la séance prévue, tu dois pouvoir la retrouver dans la vue du jour, l’ouvrir, enregistrer ce que tu as fait puis consulter le calendrier.

**Erik** — Et si je préfère corriger ce que j’ai saisi hier ?

**ChatGPT** — Il faut aussi un trajet qui commence par l’historique. C’est pour cela qu’on examine les chemins entre les pages, en plus de leur contenu. La spécification produite couvre douze écrans et relie les quatorze User Stories à des parcours vérifiables.

#### Comment passer d’une idée à une vérification ?

**Erik** — Je vois souvent « User Story » et « backlog » dans les consignes du cours. J’ai eu l’impression de rédiger deux fois la même liste.

**ChatGPT** — Imagine que tu dises « je veux pouvoir reprendre ma lecture après une semaine difficile ». La phrase décrit une intention. Une User Story va préciser qui a ce besoin, ce qu’il veut faire et pourquoi. Le backlog aide ensuite à décider ce que l’on va réaliser en premier, avec quelles dépendances et comment savoir que le travail est acceptable.

**Erik** — Donne-moi une seule histoire. Je vais essayer d’en déduire ce que je dois vérifier.

**ChatGPT** — Prenons US-04. Tu veux commencer avec une action qui prend au maximum deux minutes pour diminuer l’effort nécessaire au démarrage. Qu’essaierais-tu dans le formulaire ?

**Erik** — Je proposerais une action d’une minute. Si elle est acceptée, ça marche.

**ChatGPT** — Que se passerait-il si le formulaire acceptait n’importe quelle durée, y compris quarante minutes ?

**Erik** — Mon essai d’une minute passerait aussi. Il faut donc que j’essaie une durée qui devrait être refusée. Et je devrais essayer deux minutes exactement, parce qu’on a dit « au maximum ».

| Durée proposée | Résultat attendu de cette règle | Ce que le cas permet de distinguer |
|---|---|---|
| Une minute | Acceptée | Le premier geste peut être plus court. |
| Deux minutes | Acceptée | La valeur limite est autorisée. |
| Trois minutes | Refusée pour le premier geste | Une action trop longue doit être découpée. |

**ChatGPT** — Ces trois lignes sont des exemples à essayer avec le reste du formulaire correctement rempli. Elles décrivent ce que l’on attend. Pour annoncer que les trois essais ont réussi, il faudrait encore garder une trace des résultats observés.

**Erik** — Je comprends mieux le mot « acceptation ». C’est le moment où je précise ce que je dois voir pour considérer que ma demande a été respectée.

**ChatGPT** — Oui. Et tu viens d’identifier un test de limite sans avoir à écrire un programme.

### 50 — Que fallait-il conserver pendant la traduction ?

*Conversation 2, lignes 980 à 1301.*

**Erik** — Je vois que les premiers documents sont en français et que la spécification de l’interface est en anglais. Qu’est-ce qui a changé entre les deux versions ?

**ChatGPT** — La première rédaction suivait la langue des besoins. Une demande ultérieure a fixé l’anglais pour les documents techniques. Codex a traduit `04_Specification_frontend.md` en conservant les chemins des pages et les cibles des références.

**Erik** — Pourquoi contrôler les liens après une traduction ?

**ChatGPT** — Si le texte d’un bouton change, la destination doit toujours exister. Le contrôle consigné après traduction retrouve les douze écrans et les quatorze critères d’acceptation. Le choix de langue n’a pas supprimé de parcours.

#### Retrouver les mots dans l’application

**Erik** — J’ai préparé l’explication en français, mais quand je regarde l’écran je cherche « Enregistrer » et je ne le vois pas. Tu peux me donner les mots dont j’aurai vraiment besoin ?

**ChatGPT** — Suivons la démonstration prévue dans le README. Je te donne le texte à repérer et l’action que tu cherches à faire.

| Texte à l’écran | Ce que je cherche à faire |
|---|---|
| My identities | Retrouver l’identité à partir de laquelle je construis mon exemple. |
| Build | Commencer une habitude que je veux pratiquer plus souvent. |
| Reduce | Déclarer le résultat d’un comportement que je souhaite réduire. |
| Today | Voir les séances qui me concernent aujourd’hui. |
| Log habit | Indiquer ce que j’ai effectivement réalisé. |
| Progress | Examiner les points et le niveau. |
| Calendar | Retrouver les actions à une date donnée. |

**Erik** — Je crois que je comprends pourquoi je bloquais. Je lisais « Log » comme dans « se connecter ».

**ChatGPT** — Dans *Log habit*, le verbe signifie consigner une action. *Log in* signifierait ouvrir une session. Un petit mot change le sens du bouton. Pour ton explication, tu peux dire simplement « ici, j’indique ce que j’ai fait ».

### 51 — Qui décide si une action est valable ?

*Conversation 3, lignes 2018 à 2382.*

**Erik** — On a douze écrans. Est-ce qu’il nous faut douze parties indépendantes côté serveur ?

**ChatGPT** — Regarde la vue du jour et le calendrier. Les deux ont besoin de savoir si la même séance a été effectuée. Si chacune applique sa propre règle, elles peuvent se contredire. La spécification regroupe donc les responsabilités en six domaines.

**Erik** — Tu peux me les expliquer avec le même livre ?

**ChatGPT** — La **structure** relie ta lecture à tes objectifs. L’**activité** planifie et enregistre la séance. La **progression** calcule les points. Les **rappels** conservent ton horaire. Le **cycle de vie** gère une éventuelle mise en archive. La **synchronisation** traite notamment le retour d’une demande déjà envoyée.

**Erik** — Je vois trois lettres, MVC. Si je clique sur la case de ma lecture, à quoi servent ces trois parties ?

**ChatGPT** — Le modèle décrit les données, par exemple la séance et ses étapes. La vue te permet de les consulter ou de les modifier. Le contrôleur vérifie ce que tu demandes et décide de l’effet sur le reste de l’application. Ce partage est décrit dans `05_Specification_backend.md`.

**Erik** — Dans le dossier, je vois deux façons d’envoyer ma lecture, par la page ou par ce qu’on appelle une API. Est-ce que le programme doit refaire le calcul deux fois ?

**ChatGPT** — Les routes HTML et les routes JSON de `/api/v1` peuvent appeler le même contrôleur directement. Une page et un client d’API peuvent donc présenter le résultat différemment tout en appliquant la même règle.

#### Refaire le trajet d’une seule réponse

**Erik** — Je ne voudrais pas répéter « modèle, vue, contrôleur » comme une définition de cours. Imaginons que je coche la case « J’ai ouvert mon livre ». À quel moment est-ce que la case devient dix points ?

**ChatGPT** — Commençons encore plus tôt. Tu coches la case sans envoyer le formulaire. Que peux-tu affirmer à cet instant ?

**Erik** — Je vois une coche. Je n’ai aucune certitude sur le reste.

**ChatGPT** — Exact. Quand tu confirmes, le navigateur envoie une demande. On appelle cela une requête. Elle doit permettre au serveur de retrouver la séance et l’étape concernées. La route est l’entrée du programme prévue pour recevoir cette sorte de demande.

**Erik** — Pourquoi lui préciser la séance ? Il voit bien la page que je regarde.

**ChatGPT** — Le serveur ne regarde pas ton écran. Si tu lui envoies seulement « oui », il ne sait pas si tu as lu ou marché, ni de quel jour il s’agit. La page conserve donc des références qui donnent un sens à la réponse.

**Erik** — J’aurais pu écrire « oui pour ma lecture du lundi ». Le programme fait la même chose avec ses références ?

**ChatGPT** — C’est l’idée. Ensuite, le contrôleur vérifie par exemple que l’étape appartient bien à ta séance et que tu peux encore enregistrer une réponse. Il utilise les données décrites par les modèles. Si la déclaration est recevable, le calcul de progression détermine ce qui doit changer.

**Erik** — Et qui s’occupe de garder le résultat pour demain ?

**ChatGPT** — Une partie du programme appelée dépôt de données s’occupe des échanges avec PostgreSQL. Une fois la modification conservée, le serveur peut renvoyer une réponse. La vue te présente alors le résultat sous une forme lisible.

**Erik** — Et si on conservait la lecture mais que le programme s’arrêtait juste avant de garder les points ?

**ChatGPT** — C’est précisément le risque qu’une transaction cherche à éviter. Imagine deux modifications qui doivent rester cohérentes. On demande à la base de les valider ensemble. Si l’opération échoue avant la validation, on évite de laisser un résultat à moitié enregistré.

**Erik** — Je connais un exemple en psychologie. Si je conserve une réponse et un score calculé à partir de cette réponse, je ne veux pas retrouver la nouvelle réponse avec le score précédent.

**ChatGPT** — Voilà. Cette comparaison explique aussi pourquoi le résultat affiché mérite d’être revérifié après avoir quitté puis rouvert la page.

#### Les trois documents que je confondais

**Erik** — Pour expliquer tout ça, j’ouvre le C4, le diagramme entité-association ou le fichier SQL ?

**ChatGPT** — Cela dépend de la question. Imagine que le professeur t’interrompe à trois moments différents.

| Si on me demande… | J’ouvre… | Ce que je montre |
|---|---|---|
| Qui utilise Habitudes et pour quelle activité ? | `docs/C4_1.svg` | La personne et le système pris dans son ensemble. |
| Quelles parties coopèrent quand je confirme ? | `docs/C4_2.svg` | Le navigateur, l’application et le stockage. |
| Comment une lecture peut-elle servir deux objectifs ? | `docs/Entites_associations.svg` | Les éléments du domaine et les relations entre eux. |
| Que crée réellement le programme dans PostgreSQL ? | `docs/schema.sql` | La définition du stockage employé par le prototype. |
| Comment un autre programme peut-il demander des données ? | `docs/openapi.json` | Les opérations et les formats décrits par le contrat de l’API. |

**Erik** — J’avais essayé de mémoriser le nom de chaque document. Maintenant je peux commencer par la question et choisir le dessin ou le fichier qui me sert à répondre.

<a id="pasapas"></a>

#### Lecture guidée du code · Une case cochée, deux chemins possibles

**Erik** — Je voudrais apprendre à lire juste assez de code pour vérifier une affirmation. Par exemple, quand tu dis que le formulaire et l’API emploient les mêmes règles, comment puis-je le constater moi-même ?

**ChatGPT** — Cherche deux entrées différentes et regarde où elles conduisent. La première s’utilise avec les pages HTML. La seconde reçoit une demande structurée d’un autre programme. Pour éviter de te perdre dans tous les fichiers, ouvre-les dans cet ordre. Les extraits sont tirés de la version examinée. Les numéros de ligne peuvent changer si le code est ensuite modifié.

##### Étape A · Avant de cocher la première case

*`app/activity/router.py` · lignes 70 à 73*

```python
def log_context(ctx, occurrence_id, origin):
    item = controller.get_occurrence(ctx, occurrence_id)
    return {"occurrence": view(ctx, item), "occurrence_id": occurrence_id,
            "origin": origin, "operation_id": uuid4()}
```

**Erik** — Je vois deux mots très proches, occurrence et opération. Je croyais que les deux indiquaient ce que je fais.

**ChatGPT** — Imagine que tu reçoives un formulaire papier avec le numéro de ton rendez-vous du lundi et une référence imprimée sur le formulaire lui-même. Le premier numéro dit de quelle séance tu parles. Le second permet de savoir si le même formulaire est arrivé deux fois. Ici `occurrence_id` désigne la séance et `uuid4()` prépare une nouvelle référence pour l’opération.

**Erik** — Que fait le mot `return` ?

**ChatGPT** — La fonction a réuni ce qu’il faut pour afficher le formulaire. Elle remet le résultat à la partie qui l’a appelée. Dans ce bloc, tu peux suivre le détail sélectionné, sa référence, l’origine de la navigation et la nouvelle référence de l’opération. Aucun calcul de points n’apparaît à ce stade.

##### Étape B · Quand je confirme depuis la page

*`app/activity/router.py` · lignes 89 à 101*

```python
@router.post("/occurrences/{occurrence_id}/consigner")
def submit_log(request: Request, occurrence_id: UUID, form: Form, ctx: Tx, origin: str = "today"):
    context = log_context(ctx, occurrence_id, origin)
    item = controller.get_occurrence(ctx, occurrence_id)
    payload = {"operation_id": form.get("operation_id")}
    if "outcome" in form and form["outcome"] != form.get("original_outcome"):
        payload["outcome"] = form["outcome"] or None
    payload["steps"] = {key.removeprefix("step_"): value or None for key, value in form.multi_items()
                        if key.startswith("step_") and value != form.get(f"original_{key}")}
    try:
        controller.log(ctx, occurrence_id, LogInput(**payload))
    except (ValidationError, DomainError) as exc:
        rejected(request, f"{TEMPLATES}/log.html", exc, form, **context)
```

**Erik** — Il y a trop de symboles pour que je comprenne toute la ligne qui commence par `payload`. Qu’est-ce que je dois suivre en premier ?

**ChatGPT** — Cherche les mots que tu reconnais. La référence de l’opération est reprise depuis le formulaire. Le résultat quotidien est transmis s’il a changé. Pour les étapes, la fonction parcourt les champs dont le nom commence par `step_` et compare les valeurs avec ce qui était affiché au départ. Elle prépare ainsi une demande à partir des changements.

**Erik** — Si j’ouvre la page d’hier et que je corrige seulement la deuxième case, la première ne devrait donc pas être réécrite simplement parce qu’elle était affichée.

**ChatGPT** — C’est le but de cette comparaison. Une valeur laissée intacte et une valeur effacée volontairement ne signifient pas la même chose. Regarde ensuite `LogInput`. C’est le modèle qui décrit les données d’une demande de saisie. Puis repère `controller.log`. C’est l’appel à la partie qui décide de la suite.

**Erik** — Les mots `try` et `except`, est-ce que c’est une façon de dire « essaie quand même de sauvegarder même si c’est faux » ?

**ChatGPT** — Le programme essaie de traiter la demande. Si le format ou la règle métier provoque l’une des erreurs attendues, il passe au traitement de refus du formulaire. C’est important pour ne pas perdre ce que la personne a tapé. Le scénario V22 vérifie un refus avec réaffichage du contenu sur un formulaire d’identité.

##### Étape C · Quand un autre programme fait la demande

*`app/backend/router.py` · lignes 155 à 157*

```python
@router.post("/occurrences/{occurrence_id}/logs", response_model=OccurrenceDetails)
def log(occurrence_id: UUID, data: LogInput, ctx: Tx):
    return activity.log(ctx, occurrence_id, data)
```

**Erik** — Cette fois, la fonction tient presque en une ligne. Pourquoi ne pas recopier le calcul ici pour être sûr qu’il s’applique aussi à l’API ?

**ChatGPT** — Si on le recopie, il y a deux versions à maintenir. Ici, repère `activity.log`. Dans le fichier qui gère les formulaires, le même module est désigné par `controller`. Les noms courts changent selon le fichier. L’opération appelée est celle du module `activity_controller.py`. Les deux entrées transmettent un contexte, une séance et un objet de saisie.

**Erik** — L’API reçoit-elle aussi un bouton ou une image de ma case cochée ?

**ChatGPT** — Elle reçoit des données. Dans le contrat, le chemin comporte un espace réservé à la référence de séance. Le corps du message contient les détails à traiter. Voici un exemple fictif pour lire une demande. Les références ne correspondent à aucune fiche existante de ton installation.

```json
{
  "operation_id": "00000000-0000-4000-8000-000000000001",
  "steps": {
    "00000000-0000-4000-8000-000000000002": "completed"
  }
}
```

**Erik** — Les longues suites de chiffres m’aident à comprendre pourquoi on ne demande pas à l’utilisateur de tout recopier. La première dit quel message a été transmis. La deuxième identifie l’étape à confirmer. L’adresse de la demande contient encore la référence de la séance.

**ChatGPT** — Oui. Les références sont séparées pour que la même séance puisse recevoir un complément ou une correction. Le contenu exact de la réponse est décrit dans le modèle `OccurrenceDetails`. La lecture d’un exemple ne suffit pas pour garantir qu’un serveur acceptera les identifiants fictifs.

##### Étape D · La première chose que le contrôleur vérifie

*`app/backend/activity_controller.py` · lignes 279 à 286*

```python
def log(ctx: Context, occurrence_id: UUID, data: LogInput):
    previous = ctx.records.operations.get(data.operation_id)
    outcome_supplied = "outcome" in data.model_fields_set
    if previous:
        if (previous.occurrence_id != occurrence_id or previous.request != data
                or previous.outcome_supplied != outcome_supplied):
            raise conflict("This operation ID has already been used for different data", "operation_id")
        return previous.result
```

**Erik** — Je m’attendais à voir immédiatement une addition. Je vois d’abord `previous`. Pourquoi commencer par regarder le passé ?

**ChatGPT** — Parce qu’un message peut avoir été traité avant que la personne reçoive sa confirmation. Le programme cherche la première opération grâce à sa référence. S’il la trouve, il compare la séance, le contenu de la demande et la présence du résultat quotidien. Si les informations ne correspondent pas, il signale un conflit. Si elles correspondent, le résultat de la première demande est renvoyé.

**Erik** — Pourquoi vérifier qu’un résultat a été fourni si on compare déjà le contenu ?

**ChatGPT** — Imagine une fiche où tu n’as pas touché au bilan quotidien et une autre où tu l’as expressément effacé. Dans les deux cas, on peut se retrouver avec une valeur vide. Savoir si le champ a été envoyé aide à distinguer absence de changement et demande de retrait. Le test V08 examine la réutilisation d’une référence avec des données différentes. Toutes les combinaisons de champs vides ne sont pas garanties par ce seul scénario.

##### Étape E · Les heures que le serveur accepte

*`app/backend/activity_controller.py` · lignes 296 à 308*

```python
if data.saved_locally_at is not None and data.action_at is None:
    raise invalid("action_at", "A replay must include the original action time")
if action > ctx.now or action < occurrence.opens_at or action > occurrence.closes_at:
    raise invalid("action_at", "The action time falls outside the occurrence's recording window")
saved = data.saved_locally_at
if saved and not action <= saved <= min(occurrence.closes_at, ctx.now):
    raise invalid("saved_locally_at", "Save time must follow the action and be within the recording window")
if ctx.now > occurrence.closes_at and (not saved or ctx.now > occurrence.closes_at + EDIT_WINDOW):
    raise conflict("The recording window has closed")
if not saved and data.action_at is not None and action < ctx.now - EDIT_WINDOW:
    raise invalid("action_at", "Choose a past action within the last seven days")
if occurrence.cancelled_at and (not saved or action >= occurrence.cancelled_at):
    raise conflict("This cancelled occurrence needs review")
```

**Erik** — Je vais reprendre les trois moments avec mes propres mots. Je peux lire à 18 h, enregistrer à 18 h 10 et être à nouveau connecté à 20 h. Si je dis que le téléphone a enregistré à 17 h 55, quelque chose ne va pas.

**ChatGPT** — Tu as repéré l’incohérence. La sauvegarde ne peut pas précéder l’action déclarée. Le serveur compare également l’heure d’action à la période ouverte pour la séance et à son heure actuelle. Le traitement d’un message différé exige une heure d’action d’origine. Ce contrôle permet de refuser une demande incohérente. Il ne prouve pas que le geste a eu lieu dans la vie réelle.

**Erik** — Donc le mot « vérifié » doit être accompagné de ce qu’on a vérifié. Je peux parler de cohérence des dates, pas de preuve de lecture.

##### Étape F · Reconnaître la règle des deux minutes

*`app/backend/structure_controller.py` · lignes 135 à 144*

```python
def validate_steps(habit_type, behavior, steps: list[StepInput]) -> None:
    if habit_type == "reduce":
        if not behavior:
            raise invalid("behavior", "Describe the behavior to reduce")
        if steps:
            raise invalid("steps", "Reduction habits use a daily outcome")
        return
    if not steps or steps[0].duration_minutes is None or steps[0].duration_minutes > 2 or steps[0].optional:
        raise invalid("steps", "The required first action must last at most two minutes")

```

**Erik** — Le chiffre deux est visible, mais je ne sais pas comment lire `steps[0]`. Pourquoi zéro si on parle de la première étape ?

**ChatGPT** — En Python, la première position d’une liste porte le numéro zéro. La deuxième porte le numéro un. Lis la condition comme plusieurs raisons de refuser la configuration. Aucune étape, une durée non indiquée pour le premier geste, une durée au-dessus de deux minutes ou un premier geste défini comme facultatif.

**Erik** — Le premier morceau du code parle d’une réduction. Pourquoi retourne-t-il avant la comparaison des minutes ?

**ChatGPT** — Parce que le bilan de réduction repose sur le comportement désigné. Si on appliquait mécaniquement la même condition aux deux types, on exigerait un premier geste d’une personne qui cherche à éviter une action. Le code rend visible le choix de conception étudié à la section 05.

##### Étape G · Retrouver la différence entre un gain et une correction

*`app/backend/progression_controller.py` · lignes 139 à 164*

```python
def reward(ctx: Context, occurrence: Occurrence, operation_id: UUID, action_at):
    scale = ctx.records.scales[occurrence.scale_version]
    due = 0
    if occurrence.outcome == "avoided_completely":
        due = scale.first_step
    elif occurrence.outcome == "reduced_partially":
        due = scale.reduction_partial
    elif occurrence.habit_type == "build":
        steps = occurrence.configuration.steps
        first = occurrence.steps.get(steps[0].id)
        if first and first.status == "completed":
            due = scale.first_step + sum(
                scale.additional[step.difficulty - 1] for step in steps[1:]
                if step.id in occurrence.steps and occurrence.steps[step.id].status == "completed"
            )
    source = source_events(ctx, occurrence)
    recorded = occurrence.reward_basis
    if due and occurrence.xp_eligible:
        penalty = next((event for event in source if event.reason == "missed_occurrence"), None)
        if penalty and penalty.effective:
            record(ctx, occurrence, key=f"reversal:{occurrence.id}", amount=-penalty.effective,
                   reason="penalty_reversal", action_at=action_at, restore=penalty)
    if occurrence.xp_eligible:
        record(ctx, occurrence, key=f"log:{operation_id}", amount=due - recorded,
               reason="correction" if recorded else "reward", action_at=action_at)
        occurrence.reward_basis = due
```

**Erik** — Le mot `due` ressemble à « ce que la personne doit recevoir ». Pourquoi ne pas simplement ajouter ce montant quand on clique ?

**ChatGPT** — Si la personne a déjà reçu quatorze points et qu’elle corrige la séance pour revenir à dix, elle n’a pas gagné dix de plus. Le programme compare le montant qu’elle devrait avoir pour cette séance et celui déjà pris en compte. Dix moins quatorze donne moins quatre. C’est la différence qui est inscrite dans le registre.

| Situation fictive sur la même séance | Crédit déjà pris en compte | Crédit justifié après la demande | Ajustement à inscrire |
|---|---:|---:|---:|
| Premier geste réalisé | 0 | 10 | +10 |
| Ajout de l’étape de difficulté quatre | 10 | 14 | +4 |
| Retrait de cette étape après vérification | 14 | 10 | −4 |
| Nouvelle demande sans effet sur la récompense | 10 | 10 | 0, aucune écriture de valeur nulle |

**Erik** — Mais dans V07, je lis deux mouvements de quatorze et moins quatre. Mon tableau en contient trois. Est-ce une contradiction ?

**ChatGPT** — L’ordre change. Dans V07, l’option est renseignée avant le premier geste. Le gain en attente devient quatorze en une fois quand le premier geste est confirmé. Dans notre tableau, tu commences par le premier geste et tu ajoutes l’option ensuite. Deux chemins peuvent aboutir au même solde avec des historiques différents. C’est une raison de contrôler les mouvements en plus du résultat final.

##### Étape H · La ligne qui évite l’écrasement d’une modification

*`app/backend/repository.py` · lignes 29 à 51*

```python
@asynccontextmanager
async def transaction(self, profile: Profile) -> AsyncIterator[ProfileRecords]:
    defaults = ProfileRecords(profile=profile).model_dump(mode="json")
    async with await psycopg.AsyncConnection.connect() as connection:
        await connection.execute(
            "INSERT INTO habit_profile_records VALUES (%s, %s) ON CONFLICT DO NOTHING",
            (profile.id, Jsonb(defaults)),
        )
        cursor = await connection.execute(
            "SELECT records FROM habit_profile_records WHERE profile_id = %s FOR UPDATE",
            (profile.id,),
        )
        row = await cursor.fetchone()
        assert row is not None
        original = row[0]
        records = ProfileRecords.model_validate(original)
        yield records
        updated = records.model_dump(mode="json")
        if updated != original:
            await connection.execute(
                "UPDATE habit_profile_records SET records = %s WHERE profile_id = %s",
                (Jsonb(updated), profile.id),
            )
```

**Erik** — Je n’ai jamais écrit de SQL. Je reconnais les mots SELECT et UPDATE. Est-ce que le premier veut dire « cherche » et le deuxième « modifie » ?

**ChatGPT** — Oui. Ici la première instruction assure qu’une ligne existe pour le profil. Le programme lit ensuite le contenu de cette ligne avec `FOR UPDATE`. Pendant la transaction, une autre modification concurrente de cette ligne doit attendre. Le programme construit les objets utilisables en Python, laisse les règles métier agir, puis compare les nouvelles données aux anciennes avant de demander une écriture.

**Erik** — Quel serait l’accident si deux fenêtres utilisaient les mêmes données de départ sans s’attendre ?

**ChatGPT** — Imaginons que la première ajoute « Lecture » et que la deuxième ajoute « Marche » à un profil vide. Si chacune conserve uniquement sa propre copie du profil vide modifiée, la dernière pourrait remplacer le travail de la première. V27 vérifie que les deux créations sont présentes à la fin de son essai.

**Erik** — Et le problème inverse ? Si une personne a beaucoup d’historique, est-ce que remettre tout son profil dans un seul document peut devenir lent ?

**ChatGPT** — C’est une limite possible de ce choix. Le prototype privilégie la cohérence des écritures d’un profil. Pour savoir à partir de quelle taille la durée devient gênante, il faudrait mesurer différentes tailles de profils et différents rythmes d’écriture. Le test de deux créations ne donne pas cette mesure.

<a id="contrat"></a>

#### L’API sur une seule page de lecture

**Erik** — Je voudrais ouvrir `openapi.json` et reconnaître immédiatement ce qui sert au calendrier ou aux points. Est-ce que je dois apprendre toutes les adresses ?

**ChatGPT** — Commence par lire le verbe. GET demande une lecture, POST transmet une nouvelle action, PATCH modifie une partie d’une fiche, PUT fixe un état ou une liaison et DELETE retire ce que désigne la route. Regarde toujours l’objet situé à la fin du chemin. Retirer un lien d’archivage peut restaurer une fiche. Cela ne supprime pas automatiquement l’habitude.

| Chemin après `/api/v1` | Méthodes | Ce que je cherche à faire |
| --- | --- | --- |
| `/identities` | GET, POST | Lister les identités ou en créer une. |
| `/identities/{identity_id}` | GET, PATCH | Afficher une identité ou corriger sa description. |
| `/goals` | GET, POST | Rechercher les objectifs ou en ajouter un. |
| `/goals/{goal_id}` | GET, PATCH | Relire un objectif et modifier les attributs autorisés. |
| `/identities/{identity_id}/goals/{goal_id}` | PUT, DELETE | Ajouter ou retirer une association entre identité et objectif. |
| `/goals/{goal_id}/completion` | PUT | Déclarer un objectif atteint quand la condition est remplie. |
| `/habits` | GET, POST | Lister les habitudes ou préparer une nouvelle routine. |
| `/habits/{habit_id}` | GET, PATCH | Consulter ou modifier une habitude existante. |
| `/goals/{goal_id}/habits/{habit_id}` | PUT, DELETE | Associer une activité à un objectif ou retirer ce lien. |
| `/habits/{habit_id}/schedule` | GET | Examiner les prochaines séances. |
| `/habits/{habit_id}/occurrences/spontaneous` | POST | Demander une séance spontanée en vérifiant celles déjà prévues. |
| `/today` | GET | Charger les séances du jour et les précédentes encore modifiables. |
| `/calendar` | GET | Consulter les indicateurs du mois ou la journée choisie. |
| `/occurrences/{occurrence_id}` | GET | Relire une séance particulière. |
| `/occurrences/{occurrence_id}/logs` | POST | Déclarer ou corriger des étapes ou un bilan de réduction. |
| `/progress` | GET | Lire le solde et le niveau pour la portée choisie. |
| `/xp-events` | GET | Comprendre le détail des mouvements et leur date. |
| `/habits/{habit_id}/reminder` | GET, PUT | Lire ou régler la préférence de rappel. |
| `/relationship-tree` | GET | Explorer les liens entre les branches. |
| `/archives` | GET | Retrouver les éléments archivés. |
| `/{resource}/{entity_id}/archive-preview` | GET | Prévoir quelles activités seraient touchées par un archivage. |
| `/{resource}/{entity_id}/archive` | PUT, DELETE | Archiver ou lever l’archivage de l’élément. |
| `/{resource}/{entity_id}/activation` | PUT | Activer une branche admissible. |
| `/{resource}/{entity_id}/suspension` | PUT | Interrompre temporairement une activité. |

**ChatGPT** — Les chemins sont extraits du contrat OpenAPI remis. On a comparé son contenu, après lecture du JSON, au schéma que l’application de cette version produit elle-même. Ils coïncident dans l’environnement de cette vérification. Cela confirme la correspondance des descriptions. Il faudrait des scénarios distincts pour vérifier toutes les combinaisons de valeurs sur chaque route.

### 52 — Que prouve un prototype cliquable ?

*Conversation 3, lignes 2384 à 3288, du 8 au 9 décembre.*

**Erik** — J’aimerais déjà pouvoir cliquer, même si la base n’est pas encore prête. Est-ce utile de tester des données fictives ?

**ChatGPT** — Oui. Imagine que tu valides ta lecture et que tu te retrouves sur la page de création d’une identité. On peut repérer cette erreur de navigation avant d’écrire une seule ligne dans la base.

**Erik** — Qu’est-ce que Codex a réellement construit à cette étape ?

**ChatGPT** — Six routeurs et dix-huit modèles Jinja2. Les écrans permettent d’explorer la première configuration, la saisie quotidienne, le calendrier, les XP, les rappels, les archives et les états de synchronisation. Les formulaires te conduisent à la page suivante avec des données d’exemple.

**Erik** — Il y avait douze écrans. Pourquoi dix-huit modèles ?

**ChatGPT** — Un écran décrit une situation d’usage. Un fichier de modèle est une pièce de l’interface. Un formulaire partagé ou une disposition commune peut servir dans plusieurs situations. Les deux nombres ne mesurent donc pas la même chose.

**Erik** — Qu’a-t-on vérifié avant de continuer ?

**ChatGPT** — Le compte rendu mentionne 33 requêtes portant sur les pages et leurs ressources, 13 redirections de formulaire et une vérification de la saisie dans le navigateur. À ce moment-là, recharger l’application ne suffisait pas à retrouver une modification. La conservation des données restait à prouver.

#### Le jour où je crois avoir sauvegardé ma lecture

**Erik** — La première fois que je vois un bouton qui m’envoie sur une page de confirmation, mon réflexe est de penser que tout a été enregistré. Comment aurais-je pu me rendre compte de la différence ?

**ChatGPT** — Prépare une donnée que tu puisses reconnaître. Dans un environnement d’essai, appelle une habitude « Lecture du jeudi — exemple 27 ». C’est plus facile à reconnaître qu’un titre courant déjà présent dans les données de démonstration.

**Erik** — Ensuite, je reviens à la liste et je vérifie que le titre apparaît ?

**ChatGPT** — C’est un premier indice. Puis recharge la page. Ensuite, ouvre une autre vue qui utilise la même information. Enfin, si tu es dans une installation d’essai et que tu maîtrises le démarrage, vérifie ce qui reste après l’arrêt et la relance du service. Chaque vérification répond à une question un peu plus exigeante.

**Erik** — Et si le titre apparaît après le premier clic mais disparaît quand je reviens, est-ce que c’est forcément une erreur de base de données ?

**ChatGPT** — Non. Une maquette peut faire cela volontairement. Tu peux aussi avoir ouvert une autre installation, sélectionné une autre date ou activé un filtre. Commence par identifier ce que tu utilises.

**Erik** — Dans le dossier de remise, comment reconnaître la différence ?

**ChatGPT** — Le fichier `docs/Maquette.html` s’ouvre directement dans ton navigateur. Il illustre trois écrans avec des données fictives et a été reconstitué pour le rendu. Le premier prototype FastAPI utilisait lui aussi des exemples, mais avec de vraies routes web. La version développée ensuite relie les formulaires aux contrôleurs et à PostgreSQL. Ce sont trois objets différents, même s’ils racontent le même parcours.

<a id="metier"></a>

## XII · Les 76 questions métier · 9 et 13 décembre

<a id="d12"></a>

#### D12 · « No matching distribution » ne disait pas tout

*Incident documenté · Installation de FastAPI, transcription L2699–L2709 et L2865*

**Erik** — Quand je lis la dernière ligne en anglais, je comprends qu’aucune version de FastAPI ne convient. Ma première idée serait de retirer la limite de version dans le fichier des dépendances.

**ChatGPT** — Reviens quelques lignes plus haut. La commande tente de récupérer les composants nécessaires. Avant le message final, plusieurs avertissements indiquent que la connexion n’a pas pu être établie. Si je ne peux pas consulter la liste des versions, que signifie une liste de résultats vide ?

**Erik** — Elle ne me dit pas si la version existe. Je ne l’ai peut-être simplement pas obtenue.

**ChatGPT** — Exact. On voit aussi une remarque sur un répertoire de cache. Le cache sert à éviter de télécharger plusieurs fois les mêmes fichiers. Un problème de cache et un échec de connexion peuvent apparaître ensemble. Il faut éviter de choisir arbitrairement l’un d’eux comme cause unique.

**Extrait du 8 décembre**

```text
ERROR: Could not find a version that satisfies the requirement fastapi<1,>=0.115 (from versions: none)
ERROR: No matching distribution found for fastapi<1,>=0.115
```

**Erik** — Comment savoir si la plage demandée était réellement impossible ?

**ChatGPT** — À la ligne 2865, le journal indique l’installation réussie de FastAPI 0.166.0. Cette version respecte la contrainte affichée. Cela suffit pour écarter l’idée qu’il n’existait aucune version compatible avec cette plage dans cet environnement. Le journal ne permet pas de déduire à lui seul quelle intervention précise sur la connexion a rendu l’installation possible.

**Erik** — Je vais garder la première ligne d’erreur utile, la commande lancée et la ligne de réussite. Si je copie seulement les deux dernières lignes, la personne qui m’aide risque de me conseiller de modifier le mauvais fichier.

**Correction du diagnostic** — Vérifier l’accès aux dépendances et identifier l’environnement Python avant de changer une version. La réussite ultérieure atteste la récupération de FastAPI. Elle ne démontre ni l’ouverture d’une page ni le fonctionnement de la base.

[Retour au parcours des corrections](#incidents)

<a id="d13"></a>

#### D13 · Le serveur ne démarre pas, puis une page s’ouvre

*Incident documenté · Transcription L3060–L3158 et L3282–L3288*

**Erik** — Une ligne indique « Operation not permitted ». Si l’ouverture du serveur est refusée, comment se fait-il qu’un peu plus loin on parle déjà d’un calendrier visible dans le navigateur ?

**ChatGPT** — Deux événements peuvent être vrais à des moments différents. La tentative de démarrage signalée à la ligne 3060 échoue. Plus loin, le journal contient une ouverture de l’adresse locale et une vérification du parcours de saisie. Il faut conserver cette chronologie sans transformer l’ouverture ultérieure en explication automatique du premier échec.

**Erik** — J’étais tenté d’écrire que la mauvaise permission venait de mon Mac et que le problème avait été résolu en donnant tous les droits au programme.

**ChatGPT** — Le texte de l’erreur n’établit ni la machine exacte à incriminer ni un besoin de droits étendus. Dans une trace rigoureuse, écris ce que l’on peut suivre. La tentative de lancement n’a pas abouti. Une session accessible a ensuite permis d’examiner l’interface. La cause détaillée de ce refus n’est pas confirmée par les lignes citées.

**Erik** — Comment être utile à quelqu’un qui rencontrerait le même problème demain ?

**ChatGPT** — Demande-lui quel programme il lance, depuis quel dossier, quelle adresse le serveur annonce et si le navigateur arrive à joindre cette adresse. Ensuite, distingue trois observations.

| Observation | Conclusion limitée | Contrôle qui reste à faire |
|---|---|---|
| La commande de démarrage s’arrête avec une erreur. | Cette tentative n’a pas fourni le service attendu. | Lire le message et identifier le contexte exact de lancement. |
| Une page locale devient accessible. | Un service répond à l’adresse consultée. | Vérifier qu’il s’agit de la bonne version du projet. |
| Les formulaires conduisent à la page suivante. | La navigation testée fonctionne avec les données disponibles. | Vérifier si les modifications persistent après une nouvelle ouverture. |

**Erik** — Dans cette première démonstration, on avait des données d’exemple. Le fait de pouvoir cliquer était donc déjà utile, à condition de dire quelle partie on avait essayée.

**ChatGPT** — Oui. Le bilan de la session parle de 33 demandes portant sur les pages et ressources et de 13 redirections de formulaire. Ces nombres décrivent le parcours exploré. Ils ne s’ajoutent pas aux 27 méthodes de test de la version suivante.

[Retour au parcours des corrections](#incidents)

### 53 — Poser les questions que l’interface laisse ouvertes

*Conversation 4, lignes 3430 à 5511.*

**Erik** — Si tous les boutons sont là, pourquoi a-t-on encore besoin d’un questionnaire métier ?

**ChatGPT** — Parce qu’un bouton « Valider » ne précise pas ce qu’il faut faire si tu appuies deux fois dessus. Et un bouton « Archiver » ne dit pas ce qui arrive à une habitude qui dépend de deux objectifs. Ces choix déterminent le résultat que tu vas observer.

**Erik** — Comment les questions ont-elles été regroupées ?

**ChatGPT** — Dans un seul fichier, `preguntas_logica_de_negocio.md`. Il reprend les six domaines et ajoute les décisions communes sur l’accès au profil, la confidentialité et l’heure locale. Le document de réponses a ensuite été relu avec les spécifications.

#### Deux questionnaires, deux personnes à qui poser les questions

**Erik** — Je venais déjà de travailler sur un questionnaire avec des réponses allant de « Jamais » à « Toujours ». Quand j’ai vu 76 autres questions, j’ai cru qu’il fallait les envoyer à de nouveaux participants.

**ChatGPT** — Dans le questionnaire de besoins, tu veux apprendre quelque chose sur l’expérience d’une personne. Tu peux lui demander à quelle fréquence elle a du mal à garder une habitude. Dans le document métier, tu dois décider comment ton logiciel réagira dans une situation précise. C’est une responsabilité de conception.

**Erik** — Donc je peux demander à quelqu’un s’il trouve décourageant de perdre des points. En revanche, c’est à nous de décider ce qui se passe s’il reste trois points et que la pénalité prévue est de cinq.

**ChatGPT** — Exactement. Une réponse sur le découragement peut éclairer le choix du système. Elle ne donne pas à elle seule une formule de calcul. Et le fait qu’une formule fonctionne en Python ne démontre pas qu’elle aide réellement quelqu’un à lire davantage.

**Erik** — Si je veux défendre cette idée devant le professeur, je dois faire attention à ce que j’appelle une preuve.

**ChatGPT** — Oui. Dans le dossier de besoins, le classeur de 33 lignes comparé au jeu simulé contient les mêmes valeurs. Une collecte séparée via Google Forms a été signalée. Il faudrait en vérifier l’export avant de lui attribuer des chiffres. Pour expliquer la règle des deux minutes, tu peux présenter le principe qui t’a inspiré, le choix que tu as fait et la façon de le tester dans le logiciel.

### 54 — Les 76 réponses suffisent-elles pour développer ?

*Conversation 4, lignes 5513 à 6516.*

**Erik** — Si chaque question a reçu une réponse, peut-on considérer que tout est décidé ?

**ChatGPT** — Le 13 décembre, Codex retrouve les 76 réponses. Mais certaines changent une règle plus ancienne. Par exemple, « exactement deux minutes » et « deux minutes au maximum » donnent un résultat différent si tu proposes de lire trente secondes. La nouvelle formulation accepte cette durée pour commencer une habitude.

**Erik** — Prenons un autre cas. Il me reste trois points et je dois en perdre cinq. Quelle valeur faut-il retenir si mon téléphone transmet ensuite ma réussite ?

**ChatGPT** — Il faut savoir combien de points ont réellement été retirés. Tu en as perdu trois. Si on t’en rend cinq avant même de compter ta réussite, on vient de créer deux points. C’est un bon exemple de question qu’on peut transformer en test.

**Erik** — Reprenons les autres décisions une par une. Je veux pouvoir expliquer lesquelles ont été mises en œuvre et lesquelles restent des idées pour la suite.

**ChatGPT** — D’accord. Je vais rapprocher les réponses proposées des comportements documentés dans le prototype. Les cas que nous allons utiliser pour les expliquer ne correspondent pas tous à des tests exécutés.

#### Créer et relier les éléments

**Erik** — J’ai deux livres. Si j’écris « Lire » deux fois, comment l’application sait-elle si je me suis trompé ou si je veux vraiment deux habitudes ?

**ChatGPT** — Elle ne peut pas le deviner en lisant le nom. Chaque habitude a un numéro ou un code distinct, son identifiant. Si tu veux faire compter la même lecture pour deux objectifs, retrouve celle que tu as déjà créée et relie-la au second objectif.

> **Repère technique · Q01 · source, ligne 5786**  
> *Quels champs exiger et où contrôler les doublons ?*  
> Le nom suffit pour l’identité. Le titre d’objectif est contrôlé dans son identité. Le nom d’une habitude ne suffit pas à reconnaître un doublon. Une association utilise son identifiant. Deux habitudes « Lire » peuvent avoir des étapes distinctes. Réutiliser la même habitude passe par une liaison explicite, jamais par une fusion fondée sur son nom.

**Erik** — J’ai écrit « Je veux devenir lecteur ». Pourquoi est-ce que je n’ai encore rien à cocher aujourd’hui ?

**ChatGPT** — Tu as décrit qui tu aimerais devenir. Il manque encore quelque chose que tu puisses faire. Ajoute l’objectif de finir un livre, puis une habitude de lecture active. Tu pourras alors activer l’identité. Le choix du jour dépendra aussi de ton planning.

> **Repère technique · Q02 · source, ligne 5789**  
> *Qui déclenche l’activation ?*  
> La personne construit la branche puis demande son activation. Le contrôleur exige un objectif actif relié à une habitude active. Tentative sur une identité vide, puis nouvelle tentative après configuration. Ce contrôle évite un tableau de bord actif sans action possible.

**Erik** — Si je pars en vacances, est-ce que je dois effacer tout ce que je viens d’écrire pour recommencer à mon retour ?

**ChatGPT** — Tu veux interrompre une activité qui a déjà commencé. C’est différent d’une identité que tu es encore en train de préparer. On a donc distingué la préparation et la suspension. Cette distinction permet de garder une trace de ce qui existait avant ton départ.

> **Repère technique · Q03 · source, ligne 5792**  
> *Comment revenir sur une identité active ?*  
> La proposition autorisait le retour en construction. Le prototype distingue la construction initiale de la suspension. La branche suspendue ne participe plus aux nouvelles activités. L’interface ne propose pas de remettre arbitrairement une identité active dans son état initial. Vérifier les autres branches avant de rendre un geste indisponible.

**Erik** — Je lis la première page ce soir. Est-ce que le programme va croire que j’ai terminé le livre ?

**ChatGPT** — Il connaît le geste que tu as déclaré, pas le nombre de pages qu’il te reste. La première réussite te donne la possibilité de déclarer l’objectif atteint. C’est toi qui dis quand tu as véritablement terminé le livre.

> **Repère technique · Q04 · source, ligne 5795**  
> *Une première réussite suffit-elle à clore l’objectif ?*  
> Elle donne accès à la déclaration manuelle. L’application évite d’assimiler la première répétition au résultat final et de verser une prime déclarative. Lire une page ouvre la possibilité de déclarer l’objectif atteint. Le logiciel ne peut pas savoir si le livre entier a été lu.

**Erik** — Je me suis trompé en rangeant ma lecture sous « Loisirs ». Je voudrais la mettre dans « Français ». Dans quel ordre est-ce que je dois faire ça ?

**ChatGPT** — Commence par la relier à « Français ». Quand tu vois les deux liens, retire « Loisirs ». Imagine ce qui se passerait dans l’ordre inverse. Entre les deux opérations, ton habitude n’aurait plus aucun objectif pour la retrouver.

> **Repère technique · Q05 · source, ligne 5798**  
> *Peut-on retirer le dernier parent ?*  
> Les contrôleurs refusent la suppression du dernier lien. La personne ajoute d’abord le nouveau parent puis retire l’ancien. Les routes de dissociation doivent laisser au moins une identité par objectif et un objectif par habitude.

**Erik** — Mon ancienne habitude apparaît dans les archives. Je peux la reprendre dans un nouvel objectif ou je dois la recréer ?

**ChatGPT** — Commence par restaurer l’élément archivé. Tu peux ensuite modifier ses liens. Si tu en crées un second simplement parce que le premier est masqué, tu risques de partager ton historique entre deux fiches portant le même nom.

> **Repère technique · Q06 · source, ligne 5801**  
> *Quand rattacher un élément partagé ?*  
> Les éléments archivés doivent être restaurés avant modification. Une branche inactive et la disparition de l’objet sont deux opérations différentes. Lier deux fois le même identifiant ne doit pas créer deux entrées. Le sélecteur exclut les éléments déjà liés.

**Erik** — Au début je voulais lire davantage. Maintenant je veux passer moins de temps sur mon téléphone. Je peux remplacer le texte dans la même fiche ?

**ChatGPT** — Les anciennes réponses perdraient leur sens. « J’ai commencé » était une réussite pour la lecture. Pour le téléphone, on aimerait savoir si tu as réduit son usage sur la journée. Crée une autre habitude pour conserver les deux façons de répondre.

> **Repère technique · Q07 · source, ligne 5807**  
> *Peut-on convertir une construction en réduction ?*  
> Le type reste stable. Une nouvelle habitude porte le nouveau mode de déclaration. Les étapes d’une ancienne séance ne se convertissent pas automatiquement en résultat quotidien.

**Erik** — Tu me dis de commencer en deux minutes. Si ouvrir mon livre prend quinze secondes, est-ce qu’il faut que j’attende une minute quarante-cinq ?

**ChatGPT** — Tu peux t’arrêter dès que le geste est fait. Deux minutes représentent la durée maximale prévue pour rendre le démarrage accessible. Rien ne t’oblige à remplir le temps restant, ni à terminer toute ta séance pour reconnaître ce premier effort.

> **Repère technique · Q08 · source, ligne 5810**  
> *Le premier geste peut-il être remplacé ?*  
> Pour construire, il est obligatoire et dure au plus deux minutes. Une modification future conserve les étapes déjà utilisées. Une action d’une minute est valide. Une action de trois minutes ne peut pas devenir le premier geste.

**Erik** — Cette semaine je veux seulement ouvrir le livre. La semaine prochaine j’ajouterai « lire une page ». Est-ce que tous mes anciens jours vont devenir incomplets ?

**ChatGPT** — On conserve la liste des étapes qui s’appliquait le jour de chaque séance. Le lundi précédent doit pouvoir se relire avec l’ancienne consigne. Sinon, plus tu progresserais, plus ton passé paraîtrait mauvais.

> **Repère technique · Q09 · source, ligne 5813**  
> *Combien d’étapes et quelle mémoire des changements ?*  
> Les suivantes sont facultatives. La proposition ne fixe pas de plafond fonctionnel. La configuration datée conserve l’ordre et la difficulté applicables. Une correction sur lundi doit retrouver les étapes de lundi même si leur ordre change mardi.

**Erik** — Pour le téléphone, qu’est-ce que je coche si je l’ai quand même utilisé, mais beaucoup moins que d’habitude ?

**ChatGPT** — Tu peux indiquer une réduction partielle. Il faut pouvoir différencier une journée sans le comportement, une amélioration, une journée sans réduction et une journée où tu n’as rien dit. Ces informations ne racontent pas la même chose.

> **Repère technique · Q10 · source, ligne 5819**  
> *Comment réussir une réduction ?*  
> La personne distingue évitement complet, réduction partielle, comportement non évité et absence de déclaration. Une substitution reste facultative. Une substitution enregistrée séparément ne produit pas une deuxième récompense dans cette réduction.

**Erik** — Est-ce que je dois entrer chaque soir le nombre exact de minutes passées sur mon téléphone ?

**ChatGPT** — Dans cette version, tu apprécies toi-même le résultat de la journée. On gagne en simplicité, mais on perd en précision. Deux personnes peuvent comprendre « un peu moins » différemment. On ne pourra donc pas en déduire une diminution moyenne en minutes.

> **Repère technique · Q11 · source, ligne 5822**  
> *Quelles unités saisir ?*  
> Le prototype qualifie le résultat sur une journée. Il évite des seuils numériques propres à chaque comportement. Le contrôleur refuse deux horaires quotidiens pour cette forme de suivi. Une journée donne un résultat de réduction.

**Erik** — Si je ne touche pas du tout à mon téléphone, pourquoi devrais-je ouvrir l’application pour dire que je n’ai rien fait ?

**ChatGPT** — Parce que l’application n’observe pas ton comportement. Si tu ne dis rien, elle ignore si tu as réussi ou si tu as oublié de répondre. En psychologie, tu ferais la même différence entre une personne qui répond « jamais » et une case vide.

> **Repère technique · Q12 · source, ligne 5825**  
> *Comment distinguer zéro et absence de mesure ?*  
> Éviter complètement est une réponse positive explicite. Une valeur non renseignée laisse le comportement inconnu. L’historique distingue le résultat déclaré du statut expiré. Le calcul des absences de succès reste une convention distincte.

**Erik** — Et si je change simplement « Téléfone » en « Téléphone » ? Je ne vais quand même pas perdre mon historique pour une faute d’orthographe ?

**ChatGPT** — Cela dépend de la case corrigée. Le titre peut changer. Le champ qui décrit le comportement à réduire est plus strict. Permettre d’y corriger uniquement une coquille sans changer la mesure reste une question ouverte. Il faut donc vérifier quelle case contient la faute.

> **Repère technique · Q13 · source, ligne 5828**  
> *Quand appliquer un nouveau critère ?*  
> Un changement du comportement ciblé exige une nouvelle habitude. Une modification du titre reste possible. La demande de correction d’une simple coquille dans le comportement demeure ouverte dans la réponse technique finale.

#### Choisir une date et déclarer une action

**Erik** — Je lis le mardi et le jeudi. Certains jours, je lis aussi deux fois, le matin et le soir. Comment le représenter ?

**ChatGPT** — Choisis les jours où l’action revient, puis les heures si tu veux distinguer les séances. Deux heures créent deux occasions de lire. Pour un comportement à réduire, on conserve un bilan de la journée afin de ne pas récompenser deux fois le même résultat.

> **Repère technique · Q14 · source, ligne 5838**  
> *Quels rythmes couvrir ?*  
> Rythme quotidien, jours de semaine choisis ou absence de programmation. Plusieurs heures distinctes sont possibles pour la construction. Éviter la saisie de jours hors du mode hebdomadaire et d’heures sur une habitude sans programmation.

**Erik** — J’installe l’application à midi et j’avais choisi 8 h et 20 h. Est-ce que je commence déjà avec un retard ?

**ChatGPT** — À midi, tu ne pouvais plus agir à 8 h. La première occasion restante est celle de 20 h. Le programme peut aussi préparer les jours suivants. Il ne faut pas fabriquer un échec pour une période où ton habitude n’existait pas encore.

> **Repère technique · Q15 · source, ligne 5841**  
> *Que faire si la première heure est passée ?*  
> Ne pas transformer un créneau antérieur à l’activation en échec. Conserver les horaires restants et générer un horizon de sept jours. Une activation après le premier créneau doit encore permettre une occurrence plus tard dans la journée.

**Erik** — J’ai lu lundi matin. Si je déplace ensuite ma lecture au soir, comment retrouver l’heure à laquelle je devais lire lundi ?

**ChatGPT** — La séance commencée garde ses informations. Les prochaines séances peuvent être recalculées à partir de la date où le changement prend effet. C’est comme modifier les futurs rendez-vous d’une série en conservant ceux auxquels tu as déjà assisté.

> **Repère technique · Q16 · source, ligne 5844**  
> *À quelle date appliquer une modification ?*  
> Un changement de configuration prend effet à une date future. Les occurrences commencées conservent leurs données. Les occurrences futures concernées sont recalculées. Une modification de rythme ne doit pas transformer un succès antérieur en absence.

**Erik** — Hier j’ai regardé la séance de vendredi par curiosité. Est-ce que l’avoir ouverte suffit à dire que je l’ai commencée ?

**ChatGPT** — Consulter une consigne ne prouve pas qu’on l’a suivie. Tant que tu n’as rien enregistré pour cette séance, elle peut encore être remplacée lors d’un changement de planning. Une déclaration, elle, doit rester rattachée à ce que tu avais vu.

> **Repère technique · Q17 · source, ligne 5847**  
> *Une simple consultation bloque-t-elle une occurrence ?*  
> La consultation seule ne crée aucune réalisation. Une occurrence future sans activité peut être remplacée. Une saisie a besoin de son contexte initial. Le critère utile est l’existence d’activité. Aucun suivi du simple affichage n’est nécessaire.

**Erik** — Au changement d’heure, il peut être deux fois 2 h 30 dans la nuit. Est-ce qu’une même lecture va apparaître deux fois ?

**ChatGPT** — Le programme a besoin de choisir un seul instant pour ce rendez-vous. Quand l’heure se répète, il prend la première. Quand l’horloge avance et saute l’heure choisie, il cherche le premier instant valide qui suit. C’est une règle de calendrier, indépendante de l’envoi des rappels.

> **Repère technique · Q18 · source, ligne 5850**  
> *Que faire au changement d’heure ?*  
> La fonction local_instant utilise la première occurrence d’une heure répétée et cherche le prochain instant valide pour une heure inexistante. Le passage à l’heure d’été ne doit ni supprimer l’action ni créer une seconde récompense.

**Erik** — J’avais prévu de lire à 21 h, mais j’ai lu dans le train à 18 h. Dois-je attendre ce soir pour le dire ?

**ChatGPT** — Tu peux le déclarer le jour même avant l’heure prévue. La limite qui vient ensuite sert à encadrer les rattrapages. Il faut donc distinguer le moment que tu avais prévu, celui où tu as réellement lu et celui où tu prends le temps de le signaler.

> **Repère technique · Q19 · source, ligne 5856**  
> *Quand ouvrir et fermer la saisie ?*  
> La saisie peut précéder l’heure prévue dans la journée. La clôture est calculée depuis le créneau ou le début du jour suivant pour une date seule, avec sept jours de délai. Le code vérifie aussi l’ancienneté de l’action déclarée. Un instant futur reste interdit même si la fenêtre est ouverte.

**Erik** — Je suis interrompu pendant que je remplis la fiche. Si je n’ai répondu qu’à la première question, qu’est-ce qui est gardé ?

**ChatGPT** — Seules les informations effectivement transmises peuvent être conservées par le serveur. Une étape saisie peut être gardée séparément. Ne suppose pas qu’un texte tapé puis abandonné avant envoi est déjà sauvegardé. Une fiche vide ne suffit jamais à valider une réussite.

> **Repère technique · Q20 · source, ligne 5859**  
> *Un formulaire incomplet est-il utile ?*  
> Les étapes peuvent être consignées séparément. Une transmission vide ne vaut pas une réussite. L’identifiant technique d’une opération peut exister sans activité valorisée. Un brouillon persistant indépendant n’est pas requis.

**Erik** — J’ai ouvert le livre, mais je n’ai pas lu les trois pages en plus. Est-ce que j’ai réussi, oui ou non ?

**ChatGPT** — Tu as atteint le minimum que tu t’étais fixé. C’est une réussite minimale. Si tu réalises aussi toutes les étapes proposées, la séance est complète. Cette distinction permet de te répondre précisément sans effacer l’effort que tu as déjà fourni.

> **Repère technique · Q21 · source, ligne 5862**  
> *Comment nommer l’état général ?*  
> Toutes les étapes terminées donnent une réalisation complète. Le premier geste seul donne un succès minimal si d’autres étapes restent. Une saisie insuffisante reste en cours avant expiration. Si l’habitude n’a qu’une étape, la terminer donne directement une réalisation complète.

**Erik** — Pourquoi prévoir une réponse « Je ne l’ai pas fait » ? Je pourrais simplement ne rien cocher.

**ChatGPT** — Si tu le dis, on connaît ta réponse. Sans réponse, plusieurs explications restent possibles. Le logiciel peut finir par fermer la période de saisie. Cette fermeture décrit l’état du dossier et ne permet pas, à elle seule, de savoir comment ta journée s’est passée.

> **Repère technique · Q22 · source, ligne 5865**  
> *Comment distinguer un refus explicite d’une absence ?*  
> Le refus du premier geste est un état déclaré. Une fenêtre fermée sans succès suffisant produit une expiration selon les règles de statut. Présenter la date et le statut ensemble permet de différencier une absence d’information d’une déclaration volontaire.

**Erik** — J’ai lu sans l’avoir prévu. Je dois ajouter une séance ou cocher celle de ce soir ?

**ChatGPT** — Si une séance du jour attend encore une réponse, la saisie spontanée peut servir à la première séance disponible. L’autre garde sa place. Sans séance disponible, le système peut en créer une. Le but est que la même lecture ne soit pas enregistrée deux fois.

> **Repère technique · Q23 · source, ligne 5868**  
> *Que faire un jour imprévu ?*  
> Une saisie spontanée peut réutiliser le premier créneau du jour encore disponible. À défaut, elle crée une occurrence spontanée. Pour la réduction, le résultat du jour est réutilisé. Une visite imprévue au gymnase ne doit pas produire deux validations. Les spontanées ne créent pas d’engagement futur.

**Erik** — J’ai lu hier à 22 h et je le déclare ce matin. Quelle heure l’application va-t-elle retenir ?

**ChatGPT** — Elle a besoin des deux. Hier à 22 h répond à « Quand ai-je lu ? ». Ce matin répond à « Quand l’ai-je signalé ? ». Les distinguer permet de retrouver ta lecture à la bonne date et de vérifier que tu avais encore le droit de la déclarer.

> **Repère technique · Q24 · source, ligne 5871**  
> *Quelle heure fait foi ?*  
> L’heure d’action et l’heure de confirmation sont séparées. La personne peut déclarer une action passée dans les limites du délai et de l’activité du lien. Une saisie le jeudi pour une action du mardi conserve le mardi dans l’historique d’activité.

**Erik** — J’ai coché trois pages alors que je n’en ai lu qu’une. Si je corrige, est-ce que l’ancienne réponse disparaît complètement ?

**ChatGPT** — Pendant la période autorisée, tu peux corriger ta propre déclaration. Le programme garde une trace de l’ancienne valeur et du moment de la modification. Ainsi, si le nombre de points change après ta correction, on peut en retrouver la raison.

> **Repère technique · Q25 · source, ligne 5874**  
> *Qui rectifie une saisie ?*  
> Le profil concerné peut corriger dans la fenêtre initiale. La modification conserve les valeurs précédentes et les dates dans LogChange. La justification libre ne conditionne pas la correction. Les XP évoluent par différence entre l’ancien et le nouveau résultat.

**Erik** — J’ouvre deux fois la page par erreur. Sur l’une je coche la première étape et sur l’autre la deuxième. Est-ce que la dernière efface tout ?

**ChatGPT** — Le serveur traite les étapes indiquées dans chaque demande. Si les deux messages visent des étapes différentes, il peut les compléter séparément. Si tu changes deux fois la même réponse, l’ordre de traitement devient important. Deux décisions et un simple double clic sont deux situations différentes.

> **Repère technique · Q26 · source, ligne 5877**  
> *Que faire de deux modifications simultanées ?*  
> Les changements portent sur des étapes identifiées. Une opération déjà confirmée est reconnue. Deux opérations réellement différentes sont traitées dans l’ordre des transactions. Le verrou PostgreSQL évite l’écrasement de tout le profil. Le test de concurrence ne démontre pas une résolution interactive de tous les conflits.

**Erik** — La séance était prévue lundi. J’ai finalement lu mardi et je le signale mercredi. Où chercher pour comprendre ce qui s’est passé ?

**ChatGPT** — Commence par regarder ce que tu veux savoir. Le détail rappelle le rendez-vous du lundi. Pour compter les jours où tu as lu, c’est mardi qui importe. Mercredi correspond à la saisie. Un seul champ « date » ferait perdre deux de ces trois informations.

> **Repère technique · Q27 · source, ligne 5883**  
> *Quelle date montrer dans le calendrier ?*  
> Le détail conserve la date prévue. Les indicateurs utilisent les dates locales des actions, regroupées par occurrence. Une expiration sans action peut être signalée au jour prévu. La présence de la même occurrence dans deux contextes de lecture ne crée pas un deuxième événement XP.

**Erik** — Je regarde la page d’aujourd’hui et j’aperçois une ancienne séance. Est-ce une erreur ?

**ChatGPT** — Regarde si elle figure parmi les jours précédents encore modifiables. Tu peux avoir le droit de compléter une réponse ancienne sans que cela crée un nouvel objectif pour aujourd’hui. Pour revoir seulement une journée, passe par le calendrier.

> **Repère technique · Q28 · source, ligne 5886**  
> *Quelles actions proposer aujourd’hui ?*  
> Today présente les éléments du jour et une section d’occurrences antérieures encore modifiables. Le calendrier permet d’examiner un jour et de filtrer par habitude. Ne pas confondre un point d’activité avec la preuve d’une réussite complète. Ouvrir le détail précise les étapes.

**Erik** — J’ai changé le nom « Lire » en « Lire en français ». Pourquoi l’ancienne fiche porte-t-elle encore le premier nom ?

**ChatGPT** — La fiche conserve les consignes que tu avais au moment de la séance. Si le nouveau nom apparaissait partout, on pourrait croire que toutes tes anciennes lectures étaient en français. Préserver l’ancien libellé évite cette conclusion.

> **Repère technique · Q29 · source, ligne 5889**  
> *Que voit-on après un renommage ?*  
> La configuration de l’occurrence conserve les étapes, le titre et le fuseau de référence. Les liens utilisés pour les crédits sont conservés séparément. Le libellé actuel d’une branche peut évoluer. La vérification d’un ancien montant repose sur les identifiants et la version de configuration.

#### Calculer les gains, les pertes et les niveaux

*Les réponses Q30 à Q43 décrivent les règles de la version développée et les questions encore ouvertes. Pour comprendre pourquoi elles diffèrent du premier barème, voir [la comparaison des versions](#versions).*

**Erik** — Je vois « XP » un peu partout. Si je fais seulement la première étape, combien est-ce que je gagne concrètement ?

**ChatGPT** — XP signifie points d’expérience. Dans la version livrée, le premier geste vaut dix points. Une étape supplémentaire de difficulté trois, si elle est terminée, ajoute trois points. Tu obtiens donc dix ou treize selon ce que tu as réalisé. Le niveau est calculé ensuite.

> **Repère technique · Q30 · source, ligne 5897**  
> *Quel barème l’emporte ?*  
> Le prototype donne 10 au premier geste et 1 à 5 par étape facultative complète. Les coefficients successifs sont 50, 100, 200 et 300. La moitié est calculée par division entière. Le premier geste pèse davantage que chaque supplément. Au seuil de 50 XP, une habitude passe du niveau 1 au niveau 2.

**Erik** — J’ai bien envoyé une réponse, mais je ne vois aucun point supplémentaire. Est-ce que mon enregistrement a échoué ?

**ChatGPT** — Regarde d’abord l’historique de tes actions. Il dit ce que tu as déclaré. La liste des mouvements de points ne montre que les changements de solde. Une réponse peut donc être correctement conservée sans produire de ligne à zéro dans cette seconde liste.

> **Repère technique · Q31 · source, ligne 5900**  
> *Faut-il conserver un événement nul ?*  
> Le journal d’activité conserve les réponses. Le registre XP ignore les variations nulles et les clés déjà traitées. Une étape facultative cochée seule reste visible. Son gain attend la réussite du premier geste.

**Erik** — Je manque une séance pour la première fois. Est-ce que je perds tout de suite la moitié de mes points ?

**ChatGPT** — La première absence isolée ne produit pas cette perte. La version livrée examine les échecs consécutifs à partir du deuxième. La moitié évoquée concerne la récompense de référence de l’action, pas tout ce que tu as accumulé depuis le début du mois.

> **Repère technique · Q32 · source, ligne 5903**  
> *Quand appliquer la perte ?*  
> Le traitement des échéances intervient lors du rafraîchissement. Il parcourt les occurrences programmées dans l’ordre. À partir du deuxième échec de suite, il inscrit une perte plafonnée. La clé de perte est liée à l’occurrence. Un second rafraîchissement ne doit pas réinscrire la même perte.

**Erik** — Si je n’ai pas fait l’exercice supplémentaire, est-ce que je peux perdre les dix points déjà gagnés ?

**ChatGPT** — Une étape facultative que tu laisses de côté ne retire pas les points du premier geste. Si tu avais indiqué par erreur avoir terminé l’exercice, corriger cette déclaration peut enlever le supplément accordé. C’est une correction, ce qui explique la différence.

> **Repère technique · Q33 · source, ligne 5906**  
> *Une option manquée doit-elle coûter ?*  
> Une option inachevée ne retire aucun point. Retirer une validation accordée par erreur peut en revanche annuler son gain antérieur. Distinguer correction d’un crédit et pénalité pour absence permet d’expliquer une baisse après édition.

**Erik** — Il ne me reste que trois points et on doit m’en retirer cinq. Est-ce qu’à ma prochaine réussite je commencerai à moins deux ?

**ChatGPT** — Tu arrives à zéro. Les deux points qui n’ont pas pu être retirés ne deviennent pas une dette. C’est important pour la reprise. La prochaine récompense peut compter dès le premier point.

> **Repère technique · Q34 · source, ligne 5909**  
> *Comment empêcher un solde négatif ?*  
> Il existe une seule perte de régularité par occurrence admissible. Le montant est borné par les soldes de l’habitude et du profil. Si le solde vaut 3 et la perte théorique 5, le débit réel vaut 3. La différence ne sera pas prélevée ultérieurement.

**Erik** — Je réduis mon temps sur le téléphone, puis je vais lire à la place. Est-ce que ça fait deux récompenses dans ma fiche de réduction ?

**ChatGPT** — Cette fiche évalue le résultat de la journée. Une réduction partielle vaut cinq et l’évitement complet dix. La lecture de remplacement ne donne pas une seconde prime dans cette fiche. Une habitude de lecture distincte a ses propres conditions.

> **Repère technique · Q35 · source, ligne 5912**  
> *Comment valoriser une réduction ?*  
> Le résultat complet vaut 10, le résultat partiel 5. Les actions de substitution ne sont pas cumulées dans ce calcul. Passer de la réduction partielle à l’évitement complet doit ajouter 5, pour un total de 10.

**Erik** — J’avais choisi une étape facile lundi. Mardi, je décide de la rendre plus difficile. Si j’enregistre lundi avec retard, quel nombre s’applique ?

**ChatGPT** — On retrouve la consigne et les valeurs attachées à la séance du lundi. Sinon tu pourrais recevoir plus, ou moins, simplement parce que tu as pris le temps de remplir le formulaire un jour plus tard. Il faut aussi vérifier que la déclaration est encore autorisée.

> **Repère technique · Q36 · source, ligne 5915**  
> *Quelle version choisir lors d’une saisie tardive ?*  
> La configuration et la version du barème de l’occurrence guident le calcul. La première saisie tient compte de la fenêtre d’attribution correspondant à l’action. L’arrivée d’un message en retard n’est pas une raison pour lui attribuer les liens nouvellement créés.

**Erik** — Imaginons que ma lecture arrive en retard et soit acceptée. Si on m’avait déjà retiré trois points, on me rend trois ou cinq ?

**ChatGPT** — Trois, puisque c’est ce qui a réellement été pris. Puis on ajoute la récompense si elle est due. Avec trois au départ, zéro après la perte, trois après remboursement et dix de récompense, tu termines à treize. Une restitution de cinq aurait inventé deux points.

> **Repère technique · Q37 · source, ligne 5918**  
> *Comment annuler une perte plafonnée ?*  
> L’événement de compensation rétablit le montant réellement débité. Le calcul de récompense traite ensuite le succès reçu tardivement. Rendre 5 après une perte effective de 3 créerait deux points injustifiés. Les autres écritures historiques restent conservées.

**Erik** — Je décide en décembre que mes lectures m’aident aussi à préparer un examen. Est-ce que l’objectif « examen » récupère tous les points de novembre ?

**ChatGPT** — Il commence à participer lorsque le lien existe. Les anciennes lectures gardent le contexte dans lequel elles ont été enregistrées. Cela évite de réécrire toute l’histoire chaque fois que tu changes d’avis sur un objectif.

> **Repère technique · Q38 · source, ligne 5921**  
> *Faut-il redistribuer le passé après un nouveau lien ?*  
> Les liens disposent d’un historique et les crédits utilisent des fenêtres datées. La nouvelle branche n’hérite pas automatiquement des anciens points. Rejouer une ancienne saisie après ajout d’un nouvel objectif doit rendre la réponse initiale.

**Erik** — Mes deux objectifs dépendent de la même identité. Si je vois dix points sur chacun, pourquoi le total de mon profil ne monte-t-il que de dix ?

**ChatGPT** — Tu regardes une seule séance de deux points de vue différents. Les deux objectifs peuvent indiquer qu’elle leur a été utile. Ton profil compte l’effort une fois. Additionner les chiffres affichés sur toutes les branches reviendrait à compter deux fois le même moment de lecture.

> **Repère technique · Q39 · source, ligne 5924**  
> *Deux chemins vers la même identité comptent-ils deux fois ?*  
> Les objectifs présentent chacun leur indicateur. Les identités éligibles sont prises une seule fois. Le profil reçoit la variation globale une seule fois. Additionner les indicateurs des objectifs surestimerait la progression personnelle.

**Erik** — Dix points pour trois identités, ça ne tombe pas juste. Est-ce que la même identité reçoit toujours le point de plus ?

**ChatGPT** — On peut répartir dix en quatre, trois et trois. Au tour suivant, si les trois restent concernées, on peut donner trois, quatre et trois. Après trois séances, chacune a reçu dix et le total est bien de trente.

> **Repère technique · Q40 · source, ligne 5927**  
> *Comment attribuer un reste entier ?*  
> Le partage utilise quotient et reste. Le pointeur mémorise le dernier bénéficiaire. Les identifiants éligibles suivants reçoivent le surplus, avec retour au début si nécessaire. La version livrée garde cette position dans le profil. Le découpage antérieur par habitude n’est pas celui du modèle actuel.

**Erik** — Je viens d’atteindre le niveau deux. Si je corrige une erreur, est-ce que je peux repasser au niveau un ?

**ChatGPT** — Oui. Pour une habitude, cinquante points correspondent au début du niveau deux. Si une correction ramène ton solde à quarante-neuf, l’indicateur revient au premier niveau. Tu peux toujours consulter les actions que tu as réellement accomplies.

> **Repère technique · Q41 · source, ligne 5930**  
> *Un niveau peut-il diminuer ?*  
> Le niveau courant est dérivé du solde et du coefficient. Les événements conservent leur version. La restitution complète d’un écran historique à une date donnée reste à vérifier. Une correction de 50 à 49 XP fait redescendre une habitude au niveau 1. Elle ne supprime pas le journal des actions.

**Erik** — D’où vient le nombre cinquante ? Est-ce qu’un utilisateur peut choisir vingt à la place ?

**ChatGPT** — Cinquante est un réglage choisi pour la progression de l’habitude. Il ne mesure pas scientifiquement ton effort. Les données permettent de conserver différentes versions de ces réglages. La démonstration actuelle ne donne pas à chaque personne une page pour les publier.

> **Repère technique · Q42 · source, ligne 5933**  
> *Qui publie les coefficients ?*  
> La conception réservait cette fonction à un administrateur. Le modèle permet plusieurs versions et initialise la première. Le contrat livré n’expose pas de gestion complète de publication. Ne pas présenter une structure de données versionnée comme une console administrative utilisable.

**Erik** — Mon total a changé ce matin alors que je n’ai pas lu aujourd’hui. Comment est-ce que je peux l’expliquer ?

**ChatGPT** — Regarde le mouvement le plus récent, puis le jour de l’action concernée. Une lecture plus ancienne peut avoir été confirmée ce matin. Compare aussi la perte prévue et la perte effective. Tu pourras expliquer à la fois le jour du changement et son montant.

> **Repère technique · Q43 · source, ligne 5936**  
> *Quel ordre pour expliquer une variation ?*  
> Le journal technique est relu du plus récent au plus ancien. Les filtres de dates utilisent le jour local de l’action. Montant théorique, montant effectif et motif de plafonnement sont distincts. Le jour d’une action tardive et l’instant où son crédit est visible répondent à deux questions différentes.

#### Gérer les rappels

**Erik** — J’ai choisi 20 h dans la page de rappel. Est-ce que je peux dire au professeur que mon téléphone va sonner à 20 h ?

**ChatGPT** — Tu peux lui montrer que ton choix a été enregistré et qu’il est encore là quand tu reviens. Pour annoncer une sonnerie, il faudrait également montrer que le message arrive sur un appareil. La version livrée s’arrête à l’enregistrement de la préférence.

> **Repère technique · Q44 · source, ligne 5944**  
> *Quel canal utiliser ?*  
> La réponse privilégiait un avis dans l’application web ouverte. Le contrôleur indique le canal in_app et renvoie delivery_available à faux. On peut montrer la préférence sauvegardée. On ne peut pas promettre qu’une notification sera délivrée à l’heure choisie.

**Erik** — Sur mon téléphone, j’ai refusé les notifications. Pourquoi le bouton peut-il tout de même être activé dans l’application ?

**ChatGPT** — Le bouton indique ce que tu souhaites. Le téléphone décide séparément de ce qu’il autorise. Il faut en plus un programme capable d’envoyer le message. Trois conditions différentes interviennent, même si tu ne vois qu’un seul interrupteur.

> **Repère technique · Q45 · source, ligne 5947**  
> *Quel effet a la révocation d’un droit ?*  
> La préférence, l’activité réelle du lien et la capacité d’envoi sont séparées. La gestion des permissions du système reste une cible mobile. Un interrupteur activé ne suffit pas à démontrer que l’appareil accepte les notifications.

**Erik** — Pourquoi l’application propose-t-elle 20 h pour certaines habitudes et une autre heure pour les autres ?

**ChatGPT** — Pour une lecture fixée à 8 h, l’heure prévue fournit déjà une indication. Pour une réduction, on pense plutôt au bilan du soir. Une habitude prévue un jour donné sans heure précise peut aussi recevoir une proposition à 20 h. Encore faut-il avoir choisi un jour.

> **Repère technique · Q46 · source, ligne 5950**  
> *Quelle heure proposer ?*  
> Le contrôleur utilise le premier horaire pour une construction planifiée. Il propose 20 h pour une réduction ou une programmation sans heure. Un horaire précédemment enregistré peut être conservé après désactivation. Un rappel sans programmation est refusé.

**Erik** — Si je choisis minuit et quart, est-ce que le programme comprend que je parle encore de la soirée de la veille ?

**ChatGPT** — L’heure seule ne décrit pas cette intention. Minuit et quart appartient au nouveau jour du calendrier. Pour demander « quinze minutes après la fin de la veille », il faudrait introduire une règle supplémentaire reliant le rappel à une autre date.

> **Repère technique · Q47 · source, ligne 5953**  
> *Le rappel peut-il changer de jour ?*  
> Le cadrage limite le réglage ordinaire à une heure locale. Il n’introduit aucun décalage sur plusieurs journées. Un rappel à 00 h 15 ne doit pas être interprété comme une règle de report au lendemain. Le planificateur d’envoi reste à construire.

**Erik** — Je lis ce matin alors que le rappel était prévu ce soir. Est-ce qu’il va encore me demander de le faire ?

**ChatGPT** — Dans le fonctionnement souhaité, une réussite suffisante devrait rendre ce rappel inutile. Ce serait un bon scénario pour essayer le futur service d’envoi. Aujourd’hui, faute d’envoi réel, on ne peut pas encore observer l’annulation de la notification.

> **Repère technique · Q48 · source, ligne 5956**  
> *Que faire après un premier succès ?*  
> La recommandation est de retirer le rappel lorsqu’un résultat suffisant a été déclaré. Les étapes supplémentaires doivent rester facultatives. Ce comportement reste un critère d’acceptation d’un futur service de notification.

**Erik** — Je mets un objectif en pause, mais j’utilise la même lecture pour un autre. Faut-il éteindre le rappel pour les deux ?

**ChatGPT** — Il faut d’abord vérifier si la lecture reste prévue par un autre chemin. Si oui, la personne en a peut-être encore besoin. Conserver son choix d’heure permettrait de le réutiliser quand l’activité reprend sans lui demander de tout régler à nouveau.

> **Repère technique · Q49 · source, ligne 5640**  
> *Comment réagir à une pause ou à un changement de rythme ?*  
> La préférence reste distincte de l’état effectif. Un futur service recalculerait les avis à venir lors d’une modification. Si une deuxième branche maintient l’habitude active, archiver la première ne devrait pas interrompre tous ses rappels.

**Erik** — Je rallume mon téléphone à 23 h. Est-ce vraiment utile de me rappeler que je devais lire à 18 h ?

**ChatGPT** — La proposition était de laisser expirer un rappel trop ancien. Dans cet exemple, cinq heures sont passées. Un message demandant de commencer à 18 h serait peu utile. Ce choix devra être vérifié quand l’envoi fonctionnera.

> **Repère technique · Q50 · source, ligne 5643**  
> *Faut-il renvoyer un avis en retard ?*  
> La proposition écarte les relances automatiques du MVP et suggère de laisser expirer un avis retardé de plus d’une heure. Le choix d’un appareil principal est reporté. La prévention des doublons de saisie est opérationnelle. Elle ne constitue pas un mécanisme d’envoi de notifications.

#### Conserver l’historique quand une branche change

**Erik** — J’ai masqué les habitudes inactives. Comment savoir si ce qui manque a été supprimé ou si je l’ai simplement caché ?

**ChatGPT** — Commence par enlever le filtre de la vue, puis regarde les archives. Le filtre choisit ce que tu vois maintenant. L’archivage change la disponibilité d’un élément. Les deux peuvent produire une liste plus courte, avec des conséquences très différentes.

> **Repère technique · Q51 · source, ligne 5653**  
> *Quelles branches afficher ?*  
> Le point d’entrée de l’arbre accepte un filtre d’identité et une option d’inclusion des éléments inactifs. Une vue d’archives est également disponible. Vérifier la différence entre un élément masqué par filtre et un élément définitivement supprimé.

**Erik** — Je retrouve ma lecture dans un ancien objectif archivé. Est-ce que je peux la faire aujourd’hui si elle est aussi liée à un objectif actuel ?

**ChatGPT** — Retrouve-la à partir de l’objectif encore actif. Le même objet peut apparaître dans plusieurs contextes. L’ancien chemin sert à comprendre le passé, le chemin actif te permet de poursuivre l’habitude.

> **Repère technique · Q52 · source, ligne 5656**  
> *Que peut-on faire depuis une branche inactive ?*  
> Conserver la lecture du contexte. Réaliser les actions courantes par un chemin actif. Les représentations partagées utilisent le même identifiant. L’interface ne doit pas recréer une habitude pour la faire apparaître sur une autre branche.

**Erik** — Je n’ai jamais archivé « Lire ». Pourquoi cette habitude peut-elle quand même disparaître de ma journée ?

**ChatGPT** — Vérifie si son seul objectif a été archivé. Une fiche peut exister et n’être accessible par aucun objectif actif. C’est comme un rendez-vous qui n’apparaît plus dans ton planning parce que le cours auquel il appartient a été suspendu.

> **Repère technique · Q53 · source, ligne 5662**  
> *Quel événement rend une habitude inactive ?*  
> L’archivage direct suffit. La disparition du dernier chemin actif la rend aussi indisponible par effet indirect, même si son état propre n’a pas changé. Examiner à la fois le statut enregistré et les chemins retournés par le contexte.

**Erik** — Quand j’archive une identité, comment savoir à l’avance si je vais aussi perdre ma lecture du soir ?

**ChatGPT** — L’aperçu compare la liste des habitudes disponibles avant le changement avec celle qui resterait après. Cherche ta lecture dans les éléments touchés. Si un autre lien la maintient active, elle peut rester disponible malgré l’archivage de cette identité.

> **Repère technique · Q54 · source, ligne 5665**  
> *L’archivage doit-il se propager à tous les descendants ?*  
> La prévisualisation calcule la différence entre les habitudes actives avant et après le changement envisagé. Elle rétablit ensuite l’état temporairement modifié. Une habitude encore accessible par un autre objectif ne figure pas parmi les pertes effectives d’activité.

**Erik** — La lecture de demain est déjà dans mon calendrier. Que devient-elle si je l’archive aujourd’hui ?

**ChatGPT** — Une séance future sans travail enregistré peut être annulée quand l’habitude devient inactive. Les lectures que tu as déjà déclarées restent consultables. On peut donc nettoyer le futur sans effacer le passé.

> **Repère technique · Q55 · source, ligne 5668**  
> *Quand retirer une occurrence de Today ?*  
> Le changement de statut met à jour les fenêtres d’activité. Les occurrences à venir concernées sans activité sont annulées. Les actions antérieures restent consultables. Une occurrence déjà commencée et un créneau futur vide n’ont pas le même devenir.

**Erik** — Je pars un mois et je range mon habitude dans les archives. Est-ce que mon solde va baisser tous les jours pendant mon absence ?

**ChatGPT** — Lorsqu’elle est entièrement archivée, le programme ne continue pas à te pénaliser pour de nouvelles journées d’inactivité. Si l’habitude apparaît encore ailleurs, il faut vérifier qu’elle est réellement inactive partout avant de conclure.

> **Repère technique · Q56 · source, ligne 5671**  
> *Quelle programmation pénalise pendant l’archive ?*  
> Aucune dans la version actuelle. La proposition de poursuivre les débits avec l’ancien programme a été abandonnée. Comparer le solde avant archivage intégral et après plusieurs jours. Le test métier vérifie sa conservation.

**Erik** — Je viens de ranger le livre, puis je m’aperçois que j’ai fait une erreur dans la déclaration d’hier. Est-il trop tard ?

**ChatGPT** — L’archivage n’interdit pas toute correction du passé. Il faut que l’action ait eu lieu quand elle était autorisée et que le délai initial reste ouvert. Une correction de la veille est différente de la création d’une nouvelle séance après la mise en archive.

> **Repère technique · Q57 · source, ligne 5674**  
> *Peut-on encore corriger une réalisation ?*  
> La fenêtre initiale et le moment de l’action confirmée restent déterminants. Le contrôleur accepte une correction admissible sans accorder une nouvelle activité après archivage. La première suite de tests avait précisément rejeté ce cas. Le correctif distingue l’action confirmée de l’heure de correction.

**Erik** — J’ouvre la page de confirmation, je modifie mes objectifs dans une autre fenêtre, puis je reviens et je clique. Quelle liste va être archivée ?

**ChatGPT** — Le serveur refait le calcul. Si les conséquences ont changé, il faut te montrer la nouvelle situation avant de confirmer. Ton premier accord portait sur une liste précise. Il ne devrait pas autoriser par surprise la disparition d’une habitude supplémentaire.

> **Repère technique · Q58 · source, ligne 5677**  
> *Que faire si la prévisualisation devient périmée ?*  
> Le serveur recalcule les habitudes affectées. Si l’ensemble attendu fourni par le client a changé, la confirmation doit être renouvelée. Une nouvelle association entre les deux écrans peut sauver une habitude qui devait disparaître du tableau du jour.

**Erik** — Avant de mettre mes études en pause, j’avais déjà arrêté une habitude. Est-ce qu’elle revient automatiquement quand je reprends mes études ?

**ChatGPT** — Elle doit rester arrêtée si tu l’avais archivée séparément. La restauration peut rétablir les éléments qui dépendaient uniquement de la pause générale. Elle doit respecter les autres choix que tu avais faits avant.

> **Repère technique · Q59 · source, ligne 5680**  
> *Que réactive la restauration d’un parent ?*  
> Les branches rendues indisponibles par cette seule cause peuvent redevenir actives. Les états explicites des autres objets sont conservés. Une habitude archivée séparément ne doit pas repartir automatiquement lors du retour de l’identité.

**Erik** — Au retour de vacances, est-ce que je vais avoir trente jours de lecture en retard sur ma page ?

**ChatGPT** — Après une véritable période d’archivage, le programme reprend la planification à partir de la reprise. Tu n’as pas trente séances fictives à remplir. C’est une raison pratique pour distinguer une pause prévue d’une simple absence de connexion.

> **Repère technique · Q60 · source, ligne 5683**  
> *Comment reprendre la programmation ?*  
> La réactivation ouvre une nouvelle période utile. Les jours d’archive n’engendrent pas une dette de réalisations à rattraper. Vérifier le prochain créneau actif et l’absence de perte rétroactive. L’envoi des rappels reste différé.

**Erik** — Qu’est-ce qu’on garde exactement si je ne vois plus l’habitude dans la liste principale ?

**ChatGPT** — Il faut pouvoir retrouver les anciennes séances, les moments où l’habitude a changé d’état et les points attribués. Cela permet d’expliquer pourquoi une habitude qui n’est plus à faire aujourd’hui contribue encore à l’histoire de ton profil.

> **Repère technique · Q61 · source, ligne 5686**  
> *Quelles traces garde l’archive ?*  
> L’état d’archive, l’historique de cycle de vie, les changements de liens et les événements de progression sont conservés dans le profil. La présence de ces données dans le modèle ne garantit pas une vue de tous les motifs à l’écran.

#### Reprendre une saisie après une coupure

**Erik** — Je coupe le Wi-Fi de mon ordinateur et la page s’ouvre encore. Est-ce que j’ai démontré le mode hors connexion ?

**ChatGPT** — Si ton ordinateur fait tourner lui-même le serveur, ton navigateur peut encore lui parler. Pour montrer une vraie saisie autonome, il faudrait pouvoir enregistrer aussi quand le serveur est inaccessible, puis lui transmettre le résultat plus tard. Le navigateur livré n’accomplit pas encore ce parcours.

> **Repère technique · Q62 · source, ligne 5694**  
> *Quelles actions restent possibles sans réseau ?*  
> La cible mobile prévoyait les trente derniers jours et sept jours de planification. La version web exige son serveur. Un lancement sur la même machine ne garantit pas la saisie après fermeture du serveur. Le profil local et le stockage hors ligne dans un navigateur sont deux capacités distinctes.

**Erik** — Si mon téléphone me montre déjà dix points dans le train, comment savoir si le serveur les a aussi comptés ?

**ChatGPT** — Dans la version envisagée, il faudrait afficher un état comme « en attente » tant que le serveur n’a pas confirmé. Cela éviterait de faire passer une estimation pour un gain définitif. Cette distinction est une idée pour le futur écran mobile.

> **Repère technique · Q63 · source, ligne 5697**  
> *Quand les XP locaux deviennent-ils fiables ?*  
> La proposition distingue saisie locale, attente, confirmation, révision et abandon. Le serveur confirme l’opération et garde une période de correction. La page de synchronisation du prototype ne fournit pas à elle seule une file persistante sur le téléphone.

**Erik** — J’appuie sur « Valider », puis le réseau disparaît. Si je réessaie, comment le serveur sait-il que ce n’est pas une deuxième lecture ?

**ChatGPT** — Chaque envoi à reconnaître reçoit une référence unique. Si la même référence revient avec le même contenu, le serveur retrouve sa première réponse. C’est un peu comme présenter un reçu pour retrouver un achat plutôt que payer une deuxième fois.

> **Repère technique · Q64 · source, ligne 5700**  
> *Comment récupérer une réponse perdue ?*  
> Le profil conserve les opérations indexées par UUID. Un envoi identique renvoie le résultat enregistré. Le même identifiant avec une autre requête produit un conflit. Une réponse réseau perdue ne doit pas attribuer une deuxième récompense après redémarrage.

**Erik** — J’ai oublié de dire que j’avais aussi lu une page. Si j’envoie cette information, est-ce qu’elle va être ignorée comme un doublon ?

**ChatGPT** — Tu ajoutes une information. C’est une nouvelle décision et elle doit porter une nouvelle référence. La séance reste la même. La référence de l’envoi sert à distinguer « je répète mon message » de « je complète ma réponse ».

> **Repère technique · Q65 · source, ligne 5703**  
> *Comment traiter une occurrence déjà renseignée ?*  
> Les étapes transmises sont mises à jour individuellement. Une modification distincte peut compléter les étapes restantes. Un conflit non résolu ne bénéficie pas d’un écran complet de médiation. Une opération identique et une nouvelle décision de l’utilisateur exigent des identifiants différents.

**Erik** — Je lis dans le train le matin. Le soir, avant que la saisie arrive, j’archive la lecture. Quelle décision passe en premier ?

**ChatGPT** — La question utile est de savoir si la lecture était encore permise au moment où tu l’as faite. Une transmission tardive doit donner assez d’informations pour retrouver cette séance. L’arrivée après l’archivage ne suffit pas à elle seule pour trancher.

> **Repère technique · Q66 · source, ligne 5706**  
> *Quelle configuration retenir après annulation ?*  
> Une saisie différée doit identifier son occurrence et situer l’action avant l’annulation. Le serveur vérifie les dates et la période d’activité du lien. Une action postérieure à la mise en archive intégrale ne peut pas être régularisée en choisissant une date de transmission différente.

**Erik** — Pourquoi demander à la fois l’heure où j’ai lu et l’heure où j’ai enregistré ma réponse sur l’appareil ?

**ChatGPT** — Tu peux lire à 18 h, enregistrer à 19 h et retrouver du réseau à 21 h. Ces trois moments permettent de vérifier l’ordre et le délai. Ils ne constituent pas une preuve indépendante que tu as effectivement lu. La réalisation reste déclarée par la personne.

> **Repère technique · Q67 · source, ligne 5709**  
> *Quelle preuve d’heure demander ?*  
> Le rejeu exige l’heure de l’action et celle de sa sauvegarde. La sauvegarde doit se situer entre l’action et la clôture, sans dépasser le moment courant. Une marge supplémentaire de sept jours est prévue. Les horodatages déclarés permettent un contrôle de cohérence. Ils ne prouvent pas matériellement l’exécution du geste.

**Erik** — J’ai d’abord coché une page puis corrigé mon erreur. Si les deux messages arrivent dans le désordre, est-ce qu’on va remettre mon erreur ?

**ChatGPT** — C’est le risque. Le projet prévoit de transmettre les changements d’une même séance dans leur ordre de création. Si la première demande pose problème, il vaut mieux arrêter cette série avant d’appliquer sa correction. Les autres habitudes peuvent être traitées séparément.

> **Repère technique · Q68 · source, ligne 5712**  
> *Comment ordonner les opérations en attente ?*  
> Le scénario proposé respecte l’ordre de création par occurrence et suspend seulement la chaîne concernée si une révision est nécessaire. Cette orchestration appartient au futur client. La transaction serveur traite une demande à la fois pour le profil verrouillé.

**Erik** — Une erreur apparaît en rouge. Comment savoir si je dois appuyer à nouveau ou corriger ce que j’ai écrit ?

**ChatGPT** — Si la connexion s’est interrompue, répéter le même message peut aider. Si le formulaire demande une information absente, renvoyer la même fiche ne la remplira pas. Si deux contenus portent la même référence, il faut comprendre lequel correspond à ta décision.

> **Repère technique · Q69 · source, ligne 5715**  
> *Quels échecs justifient un nouvel essai ?*  
> Une nouvelle tentative convient à une rupture temporaire de connexion. Il faut corriger la saisie en cas de donnée invalide ou examiner un conflit de clé. Une réponse 409 ou 422 ne doit pas déclencher des envois identiques sans fin. La stratégie automatique cliente reste à développer.

**Erik** — Je me déconnecte sans avoir transmis ma lecture. La personne suivante qui utilise l’appareil pourrait-elle voir ma réponse ?

**ChatGPT** — C’est précisément le risque à traiter avant de proposer des comptes sur un même téléphone. Les données en attente devraient être isolées pour chaque profil. Le prototype local ne permet pas de garantir ce comportement dans une application mobile partagée.

> **Repère technique · Q70 · source, ligne 5718**  
> *Que deviennent les opérations après déconnexion ?*  
> Le projet mobile prévoyait une conservation protégée par profil puis une révision au-delà du délai supplémentaire. Le serveur actuel refuse les écritures hors fenêtre. Le profil local unique ne permet pas de démontrer une séparation de files entre plusieurs comptes.

#### Définir les limites du profil local

**Erik** — Est-ce que je peux ouvrir Habitudes sur un autre ordinateur et retrouver mon compte avec mon adresse électronique ?

**ChatGPT** — Le prototype dispose d’un profil local préparé pour la démonstration. Un autre ordinateur qui démarre sa propre installation aura son propre stockage. Il faudrait ajouter un service de comptes et de récupération pour retrouver automatiquement les mêmes données.

> **Repère technique · Q71 · source, ligne 5726**  
> *Comment créer et retrouver un profil ?*  
> Le prototype utilise un profil local prédéfini. Des comptes récupérables et utilisables sur plusieurs appareils appartiennent à une autre étape. Changer d’identité au sein de l’application ne change pas de compte.

**Erik** — Si un professeur teste l’application, est-ce qu’il voit mes habitudes personnelles ou son propre compte ?

**ChatGPT** — Cela dépend des données présentes dans l’installation qu’il ouvre. Pour une démonstration, utilise des exemples fictifs. Le fait que des tests distinguent plusieurs profils ne veut pas dire que chaque visiteur peut déjà créer un espace personnel protégé.

> **Repère technique · Q72 · source, ligne 5729**  
> *Qui peut lire les données et publier un barème ?*  
> Le projet distingue propriétaire et administrateur des paramètres. Les tests injectent des profils distincts. Aucune connexion multiutilisateur complète n’est livrée. L’isolation testée entre contextes ne permet pas de conclure à l’existence d’une authentification.

**Erik** — J’habite à Nancy. Pourquoi certaines heures pourraient-elles correspondre à la ville de Mexico ?

**ChatGPT** — Le programme doit connaître l’heure locale à utiliser pour décider quand une journée commence. Le réglage initial du projet prévoit Mexico par défaut. Pour une première installation destinée à Nancy, le README indique comment choisir Europe/Paris dès le démarrage.

> **Repère technique · Q73 · source, ligne 5732**  
> *Quelle zone choisir initialement ?*  
> La proposition prévoyait la zone de l’appareil. Le code lit HABITS_TIME_ZONE avec America/Mexico_City par défaut au premier démarrage du profil. Pour une démonstration à Nancy, préciser Europe/Paris avant la création du profil. Le déplacement automatique pendant un voyage reste hors périmètre.

**Erik** — Je lis à 23 h à Nancy, puis je pars au Mexique. Est-ce que ma lecture peut changer de jour quand je voyage ?

**ChatGPT** — Pour comprendre l’ancienne séance, il faut conserver son heure locale de référence. Le projet propose d’appliquer un changement aux nouvelles journées. Il faut distinguer cette proposition du changement automatique de pays par un téléphone, qui reste à développer.

> **Repère technique · Q74 · source, ligne 5735**  
> *Quand basculer les échéances après un voyage ?*  
> Le changement au lendemain constitue une proposition. Le calendrier s’appuie sur la zone mémorisée dans la configuration de l’occurrence pour classer les actions. Changer l’heure du poste ne doit pas réécrire l’interprétation des anciennes journées. Aucun écran de migration de fuseau n’est présumé.

**Erik** — Je ferme le navigateur et j’éteins l’application. Où se trouve ma lecture maintenant ?

**ChatGPT** — Après confirmation, elle est dans la base de l’installation. Docker peut garder les fichiers de cette base dans un espace qui survit à l’arrêt des services. Cela ne remplace ni une sauvegarde indépendante ni une protection contre la perte de l’ordinateur.

> **Repère technique · Q75 · source, ligne 5738**  
> *Que conserver sur l’appareil ?*  
> La cible mobile limite le cache et isole les données en attente. Le prototype utilise une base PostgreSQL locale dans un volume persistant. Arrêter les conteneurs conserve les données. Cela ne démontre ni chiffrement mobile ni effacement de session.

**Erik** — J’ai tout archivé. Est-ce que cela veut dire que j’ai aussi supprimé mes données personnelles ?

**ChatGPT** — Non. Tu viens justement d’utiliser une fonction conçue pour garder ton historique. Quitter définitivement un service supposerait une autre procédure, avec une possibilité d’export et une suppression effective des données concernées. Il ne faut pas promettre ce parcours dans cette version.

> **Repère technique · Q76 · source, ligne 5741**  
> *Comment quitter définitivement le service ?*  
> La proposition prévoit l’export JSON ou CSV et la suppression du profil avec ses activités. Le contrat actuel ne propose pas ce parcours complet. Archiver une habitude conserve précisément son historique. Il serait incorrect de présenter cette action comme l’effacement d’un compte.


#### Refaire les calculs avec un crayon

**Erik** — Avant de continuer, je voudrais essayer de retrouver le chiffre que l’écran devrait afficher. Les 76 réponses sont beaucoup plus faciles à suivre quand je peux prendre un exemple et faire le calcul moi-même.

**ChatGPT** — Prenons une habitude qui a déjà 37 points. Le premier geste est d’ouvrir le livre. L’étape supplémentaire consiste à lire trois pages et vaut trois points. Imagine d’abord que tu ouvres seulement le livre. À combien arrives-tu ?

**Erik** — À 47. Je ne perds rien parce que je n’ai pas lu les trois pages. Si je les lis ensuite, je gagne trois de plus, donc j’arrive à 50.

**ChatGPT** — Très bien. Maintenant tu recliques sur le même enregistrement après une coupure. Tu n’as pas lu de pages en plus. Que veux-tu obtenir ?

**Erik** — Toujours 50. Sinon je pourrais monter de niveau simplement en cliquant plusieurs fois.

**ChatGPT** — Et si tu avais en fait lu seulement une page et que tu retires la validation de cette étape supplémentaire ?

**Erik** — J’enlève les trois points que je n’aurais pas dû recevoir. Je reviens à 47 et je garde le premier geste.

| Moment de notre exemple | Variation attendue | Solde de l’habitude |
|---|---:|---:|
| Avant la séance | — | 37 |
| Premier geste confirmé | +10 | 47 |
| Étape supplémentaire terminée | +3 | 50 |
| Même message envoyé de nouveau avec la même référence | 0 | 50 |
| Correction de l’étape supplémentaire | −3 | 47 |

**ChatGPT** — Ce tableau est un exercice de vérification sur papier. Pour le reproduire dans l’application, il faudrait préparer le même solde de départ, la même difficulté et le même identifiant lors de la répétition du message.

**Erik** — Je vois encore « courbe quadratique » dans les documents. Je comprends les additions, mais qu’est-ce que cette courbe vient faire là ?

**ChatGPT** — Pour une habitude, la règle de la version examinée utilise le nombre 50. Pour trouver le seuil suivant, tu multiplies 50 par ton niveau actuel, puis une deuxième fois par ce même niveau.

| Niveau actuel | Calcul du seuil suivant | Total à atteindre |
|---|---|---:|
| 1 | 50 × 1 × 1 | 50 XP |
| 2 | 50 × 2 × 2 | 200 XP |
| 3 | 50 × 3 × 3 | 450 XP |
| 4 | 50 × 4 × 4 | 800 XP |

**Erik** — Quand j’arrive à 50, je dois encore gagner 200 ?

**ChatGPT** — Le seuil représente le total. Tu as déjà 50. Pour arriver à 200, il te manque 150. Si tu gagnais seulement les dix points du premier geste à chaque fois et qu’il n’y avait aucune perte, il faudrait quinze réalisations supplémentaires.

**Erik** — Donc le mot « quadratique » concerne le seuil de niveau. Il ne veut pas dire que ma lecture de demain va rapporter deux fois plus.

**ChatGPT** — C’est exactement la distinction à retenir. Le barème fixe le gain d’une action. Le seuil détermine comment ton solde se traduit en niveau. Les valeurs sont des paramètres du projet. Ce calcul, à lui seul, ne démontre aucun effet sur la motivation.

<a id="tests"></a>

## XIII · Du prototype aux tests · 13 décembre

#### Avant de lancer le serveur, comment vais-je reconnaître ce que j’ai devant moi ?

**Erik** — Quand j’ouvre le dossier, je vois une longue liste de fichiers. J’ai envie de commencer par double-cliquer sur `main.py`. Qu’est-ce que je dois regarder avant ?

**ChatGPT** — Choisis d’abord le but. Pour retrouver les exigences, commence par les documents. Pour découvrir le parcours sans installation, ouvre la maquette. Pour vérifier ce qui est réellement gardé après une saisie, il faut démarrer l’application et sa base. Voici comment reconnaître chaque pièce.

| Fichier ou dossier | Question qu’il aide à résoudre | Premier indice à rechercher |
|---|---|---|
| `README.md` | Comment préparer la démonstration ? | Les prérequis, le répertoire de travail et les commandes. |
| `docs/Maquette.html` | Que doit comprendre une personne en voyant les premiers écrans ? | Les exemples fictifs, les choix et la navigation. |
| `Makefile` | Que fait une commande courte comme `make run` ? | La tâche appelée et les instructions qu’elle regroupe. |
| `Dockerfile` | De quoi le programme Python a-t-il besoin pour démarrer ? | La version de Python et l’installation des dépendances. |
| `compose.yaml` | Comment le serveur et PostgreSQL se retrouvent-ils ? | Les services, les ports, les réglages et le volume conservé. |
| `app/main.py` | Quelles parties sont rassemblées au démarrage ? | La création de l’application et l’enregistrement des routes. |
| `app/activity/templates/log.html` | Comment les étapes et la référence arrivent-elles dans la fiche ? | Les champs qui portent les valeurs soumises. |
| `app/backend/models.py` | Sous quelle forme une réponse circule-t-elle ? | Les modèles de saisie et de profil. |
| `app/backend/repository.py` | Que garde-t-on entre deux ouvertures ? | La ligne du profil et les instructions de lecture et d’écriture. |
| `tests/` | Comment vérifier que le programme se comporte encore comme prévu ? | Les scénarios recensés dans la quatrième étape. |

**Erik** — Je comprends mieux pourquoi envoyer uniquement le fichier principal à quelqu’un ne suffit pas. Même si la première ligne fonctionne, il lui manquera les modèles, les pages et les services.

**ChatGPT** — Et si tu veux décrire une erreur à quelqu’un qui t’aide, indique ce que tu as ouvert. « La maquette ne garde pas ma lecture » et « le prototype perd une réalisation après redémarrage » peuvent produire la même impression mais demandent des réponses différentes.

### 55 — Comment faire démarrer le projet sur une autre machine ?

*Conversation 5, lignes 6524 à 9288.*

**Erik** — Si je donne le dossier à quelqu’un, comment éviter qu’il doive configurer Python, PostgreSQL et chaque dépendance à la main ?

**ChatGPT** — La demande initiale évoquait une image contenant Python et PostgreSQL. La solution réalisée utilise deux services Docker Compose. L’un exécute FastAPI avec Python 3.11. L’autre exécute PostgreSQL 17. Le projet fournit une commande pour les lancer ensemble.

**Erik** — Quelle commande dois-je connaître pour la démonstration ?

**ChatGPT** — Depuis la racine du dossier, avec Docker et Make disponibles, utilise `make run`. Tu peux ensuite ouvrir `http://127.0.0.1:8000`. La commande `make stop` retire les conteneurs en conservant le volume de la base.

**Erik** — Le fait que la page d’accueil s’affiche prouve-t-il que les données sont enregistrées ?

**ChatGPT** — À cette étape, la page d’accueil renvoyait le statut HTTP 200 et le pilote Psycopg pouvait exécuter `SELECT 1` depuis le conteneur de l’application. Le premier contrôle montre que le serveur répond. Le second montre qu’il communique avec PostgreSQL. Les routes utilisaient encore des données d’exemple. Pour prouver la persistance, il faudra enregistrer une vraie action, redémarrer puis la retrouver.

#### Où est-ce que je tape cette commande sur mon Mac ?

**Erik** — Quand tu écris « ouvre un terminal à la racine du dossier », je ne sais pas si je dois ouvrir le fichier README, le navigateur ou Python.

**ChatGPT** — Ouvre d’abord le dossier Habitudes dans le Finder. Cherche les fichiers `README.md`, `Makefile` et `compose.yaml`, ainsi que les dossiers `app` et `tests`. Le dossier qui les contient est celui depuis lequel les commandes sont prévues.

**Erik** — Je vois les fichiers. Comment indiquer à l’ordinateur que je veux travailler dans ce dossier ?

**ChatGPT** — Ouvre l’application Terminal de ton Mac. Écris `cd`, ajoute un espace, puis fais glisser le dossier Habitudes depuis le Finder dans la fenêtre du Terminal. Son chemin devrait apparaître. Appuie sur Entrée. La commande `cd` sert à choisir le dossier de travail. Tu peux ensuite demander où tu es et ce qu’il contient.

```bash
pwd
ls
```

**Erik** — Les deux lignes ont l’air de poser deux fois la même question.

**ChatGPT** — La première affiche l’adresse du dossier courant. La seconde affiche les noms de ses éléments. Si tu ne vois que des documents comme `Besoins.md` et `Architecture.md`, tu es probablement dans le sous-dossier `docs`. La commande `cd ..` remonte d’un niveau. Vérifie ensuite avec `ls`.

**Erik** — Comment être sûr que les outils importants sont disponibles avant de commencer ?

**ChatGPT** — Pour ce projet, tu peux demander leur version. Ces commandes te renseignent sur l’installation. Elles ne démarrent pas encore Habitudes.

```bash
docker --version
docker compose version
make --version
```

**Erik** — Si j’obtiens un numéro de version, est-ce que je peux lancer la démonstration ?

**ChatGPT** — Assure-toi également que le moteur Docker est démarré. Si tu utilises Docker Desktop, ouvre-le et laisse-le terminer son démarrage. Pour une première installation destinée à Nancy, voici la commande indiquée dans le README du dossier consolidé.

```bash
HABITS_TIME_ZONE=Europe/Paris make run
```

**Erik** — J’ai besoin de comprendre chaque morceau. Pourquoi une ville, puis un espace, puis deux mots anglais ?

**ChatGPT** — `HABITS_TIME_ZONE` est le nom du réglage qui indique le fuseau horaire. Le signe égal lui associe la valeur `Europe/Paris`. Cette valeur sert au premier démarrage du profil. Elle ne garantit pas la modification d’un profil existant. Ensuite `make` lit les instructions du fichier `Makefile` et `run` sélectionne la tâche de démarrage.

**Erik** — Si plein de lignes défilent et que je n’arrive plus à taper dans cette fenêtre, est-ce que ça veut dire que ça a planté ?

**ChatGPT** — Un serveur peut continuer à fonctionner dans cette fenêtre et y afficher son activité. Au premier lancement, il peut aussi télécharger ses composants. Garde le terminal ouvert. Une fois le démarrage terminé, ouvre ton navigateur et saisis l’adresse suivante dans sa barre d’adresse.

```text
http://127.0.0.1:8000/
```

**Erik** — Cette fois, je ne tape pas ça dans le Terminal ?

**ChatGPT** — Exact. Tu demandes au navigateur d’ouvrir une page. Le nombre 8000 indique le port, c’est-à-dire le numéro qui permet de joindre le bon service sur ta machine. Si le démarrage signale que ce port est déjà occupé, le README propose `make run PORT=8080`. Dans ce cas, remplace également 8000 par 8080 dans l’adresse.

**Erik** — Et quand j’ai terminé, est-ce que je ferme simplement l’onglet ?

**ChatGPT** — Pour fermer uniquement la page, oui. Pour arrêter les services du projet, ouvre un autre terminal dans le même dossier et lance la commande suivante.

```bash
make stop
```

**Erik** — Je croyais que Docker supprimait tout à l’arrêt. Comment ma lecture peut-elle rester ?

**ChatGPT** — Le projet conserve les données de PostgreSQL dans un volume, un espace de stockage prévu pour durer au-delà de l’arrêt des conteneurs. Une image indique à partir de quoi lancer un service. Le conteneur est l’instance qui fonctionne. Le volume garde les données. Ici, la commande d’arrêt conserve ce volume.

#### Quand le résultat ne ressemble pas à ce que j’attendais

| Ce que je constate | Ce que je vérifie d’abord |
|---|---|
| Le terminal indique que la commande est inconnue. | Quel mot est signalé ? Vérifier la commande et la présence de l’outil concerné. |
| Make ne trouve pas la tâche de démarrage. | Vérifier le dossier courant et la présence du bon `Makefile`. |
| Docker est installé mais ne répond pas. | Vérifier que le moteur Docker est en fonctionnement. |
| Le navigateur ne parvient pas à ouvrir la page. | Comparer le port de l’adresse avec celui du démarrage et lire les dernières lignes du terminal. |
| L’application s’ouvre mais mes exemples ne sont pas là. | Vérifier l’installation, la date, le profil et les filtres avant de modifier la base. |

**ChatGPT** — Ces repères viennent du mode de lancement du dossier. Ils ne constituent pas le compte rendu d’une installation sur ton Mac. Pour demander de l’aide, garde la commande employée et le message exact, en masquant les informations privées.

<a id="d14"></a>

#### D14 · Une erreur JSON qui commence dans Make

*Incident documenté · Transcription L8072–L8154*

**Erik** — Je vois un message `JSONDecodeError`. J’ai ouvert la documentation OpenAPI pour trouver une virgule manquante. Je ne vois rien d’évident. Est-ce qu’il faut que je relise le fichier ligne par ligne ?

**ChatGPT** — Avant de le faire, remonte à la commande qui produit le texte envoyé au lecteur JSON. Est-ce que cette commande ouvrait la documentation de l’API ?

**Erik** — Elle essayait de vérifier un port dans Docker Compose. Il y a aussi un message de Make, puis beaucoup de lignes qui ressemblent à une aide d’utilisation.

**ChatGPT** — Voilà l’indice décisif. Make ne reconnaît pas l’option `--eval` utilisée dans cette tentative. L’étape suivante attend une configuration au format JSON. Au lieu de pouvoir lire la valeur attendue, elle échoue dès le premier caractère. Rien ne permet d’attribuer cette erreur au contenu du fichier OpenAPI.

**Erik** — Je pensais qu’on avait forcément deux défauts indépendants puisque deux programmes affichaient une erreur.

**ChatGPT** — Pour comprendre le mécanisme, imaginons une situation très simple. Tu demandes à une première personne de compter des stylos et de donner un nombre à la seconde. La première répond « je ne comprends pas la consigne ». La seconde essaie d’additionner ce qu’elle reçoit et signale que le nombre est invalide. Tu n’as pas encore de raison de remplacer la calculatrice.

**Lecture de la séquence réelle**

1. La commande de vérification emploie une option non reconnue par la version de Make utilisée.
2. La sortie ne fournit pas la configuration exploitable attendue par le lecteur JSON.
3. Le contrôle est reformulé pour obtenir la configuration de Compose et lire correctement la partie structurée.
4. Le journal indique ensuite `Port override and private database verified`. Cette étape contrôle le changement de port et le maintien de la base hors de l’exposition directe prévue par la configuration.

**Erik** — La prochaine fois que deux messages d’erreur se suivent, j’essaierai de retrouver ce que le premier programme devait transmettre au deuxième.

**ChatGPT** — Et tu peux séparer le contrôle de configuration du contrôle d’exécution. Lire que le port est correctement paramétré ne prouve pas encore qu’une page répond ou que la base contient ta lecture.

[Retour au parcours des corrections](#incidents)

<a id="d15"></a>

#### D15 · Une commande terminée avec succès qui contient pourtant une erreur

*Incident documenté · Transcription L10477–L10492, L11213 et L12116–L12118*

**Erik** — Je lis « code de sortie 0 ». Juste en dessous, Python affiche qu’il ne trouve pas Psycopg. J’aurais écrit dans mon compte rendu que tout s’était bien passé.

**ChatGPT** — Regarde la commande entière. Elle a demandé à l’interpréteur Python d’effectuer plusieurs opérations, puis elle a affiché des fichiers de configuration. L’affichage des fichiers peut réussir même si l’importation précédente a échoué. Le statut global de cette suite ne répond pas à toutes les questions qu’on lui a posées.

```text
ModuleNotFoundError: No module named 'psycopg'
```

**Erik** — J’avais pourtant vu une installation de Psycopg dans les lignes sur Docker. Est-ce qu’il a été désinstallé entre les deux ?

**ChatGPT** — Il n’est pas nécessaire de faire cette hypothèse. La commande en échec invoque le Python de l’environnement local `.venv`. L’installation pendant la construction de l’image concerne un autre environnement. Un paquet peut exister dans l’un et manquer dans l’autre.

**Erik** — Donc le mot « installé » est incomplet si je ne dis pas dans quel environnement.

**ChatGPT** — Oui. Pour isoler le diagnostic, voici deux commandes de lecture à exécuter dans le même environnement Python lorsque l’on veut le contrôler. Ce sont des suggestions de diagnostic, distinctes des commandes historiques.

```bash
python -c "import sys; print(sys.executable)"
python -c "import psycopg; print(psycopg.__version__)"
```

**Erik** — Si la seconde affiche le numéro de version, est-ce que je peux annoncer que PostgreSQL a bien gardé mon profil ?

**ChatGPT** — Elle vérifie seulement que ce Python peut charger le connecteur. La vérification suivante consiste à établir une connexion et à exécuter une demande simple. Il faut encore créer une opération applicative et la relire après redémarrage pour parler de persistance. Le scénario V26 examine précisément ce dernier niveau.

**Ce qui a été résolu** — Les essais PostgreSQL réussissent dans l’environnement de test utilisé pour cette validation. Le dossier ne démontre pas que tous les autres interpréteurs disponibles sur le poste ont été modifiés. On évite donc d’inventer une réinstallation locale précise.

[Retour au parcours des corrections](#incidents)

### 56 — Que se passe-t-il quand je confirme ma lecture ?

*Conversation 5, lignes 9290 à 13030.*

**Erik** — Reprenons mon exemple. Il est 21 heures. Je valide ma lecture, mais le réseau se coupe avant que je voie la confirmation. Si je réessaie, comment éviter de gagner deux fois mes points ?

**ChatGPT** — Le serveur conserve un identifiant unique pour l’opération et le résultat associé. Quand la même demande revient avec le même identifiant, il peut restituer sa première réponse. Si le contenu a changé avec ce même identifiant, il doit signaler un conflit. Une correction volontaire est une nouvelle opération.

**Erik** — Et si deux demandes différentes arrivent au même instant ?

**ChatGPT** — C’est un autre problème. Si les deux lisent une ancienne version de ton profil puis enregistrent chacune leur modification, la dernière risque d’effacer la première. Le prototype regroupe les données du profil dans un document JSONB de PostgreSQL. Un verrou sur la ligne protège les écritures concurrentes.

**Erik** — Pourquoi le diagramme montre-t-il autant d’entités si la base regroupe les données ?

**ChatGPT** — Le diagramme explique qu’une habitude peut servir plusieurs objectifs. Le stockage précise comment on enregistre ces liens. Le regroupement simplifie la mise à jour d’un profil local. Si les profils deviennent très volumineux, il faudra réexaminer le coût de chaque réécriture.

**Erik** — Est-ce que les tests ont fonctionné du premier coup ?

**ChatGPT** — Non. Un premier problème est apparu avant même l’exécution des règles. Dans `time: time | None = None`, le nom du champ et celui du type se recouvraient. Le type a reçu le nom `LocalTime`. À ce stade, le programme pouvait enfin charger les modèles. *Lignes 10853 à 10895.*

**Erik** — Alors les tests ont commencé à vérifier le comportement de l’application ?

**ChatGPT** — Oui. Deux erreurs métier associées au statut 409 sont ensuite apparues. L’un concernait une confirmation après archivage, l’autre un titre d’objectif déjà occupé. Il fallait distinguer la reprise d’une ancienne confirmation d’une action nouvelle et corriger les données du scénario sur les titres. Une première série de quinze tests a ensuite réussi. *Lignes 10939 à 11014.*

**Erik** — Si les règles fonctionnaient, qu’est-ce qui pouvait encore empêcher la saisie ?

**ChatGPT** — Une erreur de formulaire pouvait interrompre la réponse HTML. Plus loin, le moteur de modèles ne parvenait pas à construire le lien de retour de la page de confirmation d’archivage. Tu pouvais donc avoir une règle d’archivage correcte sans pouvoir atteindre la page pour l’utiliser. Les traces montrent pourquoi il faut ouvrir les pages et soumettre réellement les formulaires. *Lignes 11293 à 11418 et 11545 à 11692.*

**Erik** — Imaginons que je rattache aujourd’hui ma lecture à un nouvel objectif. Que deviennent les points de la semaine dernière ?

**ChatGPT** — Le traitement doit tenir compte de la date des liens. Les modifications techniques autour de `LinkChange` et de `CreditWindow` permettent de distinguer les périodes concernées. Rejouer une ancienne opération ne doit pas lui donner un nouveau bénéficiaire simplement parce que la structure actuelle a changé. *Lignes 11708 à 11754.*

**Erik** — Quel chiffre dois-je retenir pour la soutenance ? Je vois plusieurs totaux dans le journal.

**ChatGPT** — Vingt-sept tests distincts dans la dernière série. Dix-huit portent sur les règles métier, sept sur HTTP et les formulaires, et deux sur PostgreSQL. Les séries précédentes reprennent une partie des mêmes tests. On ne les additionne donc pas. *Lignes 12792 à 12794, 12862 à 12864 et 13024 à 13030.*

**Erik** — Qu’est-ce que les deux tests PostgreSQL ajoutent concrètement ?

**ChatGPT** — Le premier vérifie qu’après un redémarrage, la saisie et la réponse à une nouvelle tentative sont toujours disponibles. Le second vérifie que deux écritures concurrentes sont conservées. Ensemble, ils répondent aux deux problèmes que tu viens de soulever.

**Erik** — Est-ce que je peux annoncer que l’application fonctionne hors connexion et qu’elle envoie mes rappels ?

**ChatGPT** — Tu peux montrer l’enregistrement d’une préférence de rappel et le traitement côté serveur d’une saisie retransmise. Il reste à faire parvenir les notifications et à conserver automatiquement les saisies dans le navigateur pendant une coupure. Pour démontrer le parcours complet, il faudrait pouvoir couper le réseau, saisir la lecture, rétablir la connexion puis retrouver une seule réalisation.

**Erik** — Quelle décision produit reste explicitement ouverte à la fin de cette conversation ?

**ChatGPT** — Que faire quand quelqu’un a mal orthographié le comportement qu’il souhaite réduire ? Le contrôleur exige une nouvelle habitude si ce champ change. Codex demande si une correction de texte pourrait conserver l’historique. La transcription ne contient pas de décision finale sur ce point.

#### Comprendre un échec sans savoir corriger le code soi-même

**Erik** — Les lignes rouges me font perdre le fil. Comment savoir si le problème vient de ma façon d’utiliser l’application ou d’une erreur dans le programme ?

**ChatGPT** — On peut commencer sans interpréter tout le message. Dis-moi ce que tu as fait, ce que tu attendais et la première chose différente que tu as observée. Par exemple, à quel moment le problème apparaît-il ? Avant l’ouverture de la page, en ouvrant la fiche, en validant ou seulement après avoir rechargé ?

**Erik** — Je pourrais dire « J’ai voulu archiver mon habitude et ça ne marche pas ». Est-ce suffisant ?

**ChatGPT** — Si je lis seulement ça, je ne sais pas si le bouton manque, si la page ne s’ouvre pas ou si l’habitude revient après confirmation. Regarde la différence avec cette fiche d’exemple, inspirée de l’erreur de lien repérée dans la transcription.

| Question | Exemple de réponse à transmettre |
|---|---|
| Où étais-je ? | Sur le parcours qui doit afficher le détail d’une habitude. |
| Qu’ai-je demandé ? | Ouvrir la fiche qui doit proposer le lien d’archivage. |
| Qu’attendais-je ? | Voir la fiche et pouvoir examiner les conséquences avant de confirmer. |
| Qu’ai-je constaté ? | La fabrication du lien échoue pendant l’affichage de la page. |
| Quelle information technique puis-je copier ? | Le journal mentionne `NoMatchFound` et `archive_confirmation`. |
| Comment vérifier ensuite ? | Ouvrir de nouveau la fiche et suivre le lien jusqu’à l’aperçu. Vérifier séparément la confirmation. |

**Erik** — Donc je n’ai pas besoin de dire « je sais ce qui est cassé ». Je peux aider en disant précisément à quel endroit j’ai cessé d’obtenir le résultat attendu.

**ChatGPT** — Oui. C’est même préférable à une cause inventée. Dans cet exemple, prétendre que la base a supprimé la mauvaise habitude serait injustifié. La page n’arrivait même pas à afficher correctement le lien.

#### Qu’est-ce qu’un test unitaire au juste ?

**Erik** — Le mot « unitaire » me donne l’impression qu’on fait le test une seule fois.

**ChatGPT** — Il désigne la partie qu’on essaie d’isoler. Si tu veux vérifier la règle du premier geste, tu peux préparer une séance et appeler la fonction qui traite sa confirmation sans afficher toute l’interface. Tu compares le résultat à une valeur attendue que tu as fixée avant de lancer le test.

**Erik** — Prenons un cas simple. J’ai zéro point. Je fais la première étape et je m’attends à dix. Qu’est-ce que le test ajoute à ce calcul très simple ?

**ChatGPT** — Il permet de refaire le même contrôle après un changement. Suppose qu’une modification destinée à la réduction donne accidentellement cinq points à tous les premiers gestes de lecture. Le test signale la différence même si la page affiche parfaitement le chiffre cinq.

**Erik** — Je comprends le calcul isolé. Dans ce cas, pourquoi tester aussi la page ?

**ChatGPT** — Le calcul peut fonctionner quand on lui fournit la bonne étape et échouer dans la pratique si le formulaire envoie une autre référence. Il faut donc vérifier la communication entre les parties. C’est l’idée d’un test d’intégration.

**Erik** — On peut reprendre une seule histoire et préciser ce que chaque groupe de tests regarde ?

**ChatGPT** — Prenons la réponse perdue après enregistrement. Lis les trois lignes du tableau comme trois questions successives.

| Ce que je veux savoir | Où retrouver un exemple dans le dossier | Indice que je cherche |
|---|---|---|
| Le métier reconnaît-il une opération déjà confirmée après relecture des données ? | `tests/test_domains.py` | Le résultat initial reste reconnaissable après conversion des données puis reconstruction du modèle. |
| Une demande envoyée par la voie HTTP produit-elle le même comportement ? | `tests/test_http.py` | La saisie, le progrès et le nouvel envoi sont cohérents au niveau des réponses du serveur. |
| Après avoir redémarré l’application, la base retrouve-t-elle encore l’opération ? | `tests/postgres_integration.py` | L’écriture et sa confirmation ont survécu au redémarrage. |

**Erik** — Où puis-je voir le résultat si je n’ai pas le temps de tout relancer ?

**ChatGPT** — Le fichier `docs/tests.txt` conserve une exécution du dossier préparé. Pour lancer les contrôles du projet dans l’environnement prévu, le README distingue deux commandes, à employer depuis le dossier principal pendant que les services sont disponibles.

```bash
make test
make test-postgres
```

**Erik** — Si j’obtiens « OK », je peux dire qu’il n’y a plus d’erreurs ?

**ChatGPT** — Tu peux dire que les scénarios exécutés ont donné les résultats attendus dans cet environnement. Le journal d’origine annonce 25 contrôles métier et HTTP, puis deux avec PostgreSQL. Une autre vérification du dossier a également retrouvé 27 réussites. Elle utilisait Python 3.12 et PostgreSQL 16.2, alors que le projet Docker vise Python 3.11 et PostgreSQL 17. Une nouvelle exécution est documentée juste après ce dialogue, avec ses conditions et ses limites.

**Erik** — Et aucun de ces nombres ne me dit combien de personnes ont amélioré leurs habitudes.

**ChatGPT** — Exact. Pour savoir si l’application est compréhensible, observe une personne qui essaie de créer sa première habitude sans aide. Pour savoir si elle soutient durablement une pratique, il faudrait un autre protocole, avec une mesure définie et un suivi dans le temps.

<a id="validation"></a>

## XIV · Vérification du logiciel et limites des résultats

### Retour sur les échecs du 13 décembre

<a id="d16"></a>

#### D16 · Un test annoncé alors qu’aucune règle métier n’avait encore été examinée

*Incident documenté et reproduit sur copie · Transcription L10853–L10895*

**Erik** — J’ai lu « Ran 1 test » et « FAILED ». J’ai cherché quel comportement de l’application était incorrect. Je ne trouvais aucune mention de l’habitude ou de la valeur des points.

**ChatGPT** — Regarde le nom de ce prétendu test dans le journal historique. Le chargeur indique qu’il n’a pas pu importer le module. Avant même de suivre le scénario de marche, Python devait comprendre la description des objets utilisés. Une ambiguïté dans un nom empêchait ce chargement.

**Erik** — Est-ce que je peux comprendre l’erreur sans connaître toute la syntaxe ?

**ChatGPT** — Lis la ligne suivante en trois morceaux. Le premier mot désigne le champ où l’on veut garder l’heure. Après les deux-points, on indique le type attendu. À droite du signe égal, on donne la valeur de départ quand l’utilisateur n’a pas choisi d’heure.

```python
time: time | None = None
```

**Erik** — J’ai deux fois le même mot. Le premier est le nom de ma case et le second devrait être la sorte de valeur qu’elle contient.

**ChatGPT** — Exact. Dans ce contexte de définition, les noms se recouvrent. Au moment où l’expression est évaluée, l’objet attendu comme type n’est plus ce que la personne qui a écrit le code voulait désigner. Le journal affiche ce message.

```text
TypeError: unsupported operand type(s) for |: 'NoneType' and 'NoneType'
```

**Erik** — Ma première idée serait de retirer la possibilité de laisser l’heure vide. Est-ce que cela résoudrait la confusion ?

**ChatGPT** — Tu changerais ce qu’on autorise dans le formulaire pour contourner un problème de nom. On souhaite toujours pouvoir représenter une préférence sans heure indiquée. La correction consiste à donner au type importé un nom distinct et à garder le nom du champ utilisé par les données.

```python
from datetime import date, datetime, time as LocalTime
```

Dans la classe concernée, la déclaration devient alors la suivante.

```python
time: LocalTime | None = None
```

**Erik** — Le nom que la fiche envoie reste donc « time ». C’est seulement dans le programme que l’on distingue le nom du type.

**ChatGPT** — Oui. Le même alias est employé pour la liste d’heures. Ce choix évite de changer le nom de chaque formulaire ou de retirer la possibilité d’utiliser une valeur vide. Après cette correction, la suite historique arrive à exécuter quinze scénarios. Deux autres erreurs apparaissent. C’est un progrès, car on peut enfin examiner les règles.

**Reproduction R1** — Dans une copie isolée de la version actuelle, l’alias a été retiré et les références au type ont été remises dans leur forme antérieure. La tentative de lancement de V02 échoue pendant l’importation, avec le même `TypeError`. Après restauration du modèle livré, V02 réussit. La tentative en échec ne permet pas de dire que le geste de trois minutes a été accepté ou refusé. Le programme n’était pas arrivé jusque-là.

[Retour au parcours des corrections](#incidents)

<a id="d17"></a>

#### D17 · Premier conflit 409, une ancienne réponse devenue impossible à corriger

*Incident documenté et reproduit sur copie · Transcription L10939–L10950 et L10981*

**Erik** — J’ai lu « l’habitude était inactive ». J’aurais fermé le dossier en disant que le refus est normal. Si j’ai archivé une habitude, je ne devrais plus pouvoir ajouter de séance.

**ChatGPT** — Lis l’action qui déclenche le refus. La personne tente de revenir sur une première réponse déjà confirmée. Elle ne demande pas à commencer une nouvelle activité après l’archivage. Quel est le risque si le programme regarde uniquement l’état actuel de l’habitude ?

**Erik** — Il oublie qu’elle était active quand j’ai effectivement fait le geste. Il peut conserver une information que je sais fausse et m’empêcher de la corriger.

**ChatGPT** — Maintenant, imagine la correction la plus rapide. On enlève toute vérification d’activité de la branche. Qu’est-ce que cette modification autoriserait par accident ?

**Erik** — Elle pourrait aussi accepter une action réellement nouvelle pendant la période d’archive. Je réglerais le premier problème en ouvrant une autre possibilité incorrecte.

**ChatGPT** — La modification consignée introduit une condition plus précise. Elle regarde s’il existe des heures d’action déjà enregistrées, si la correction ne fournit pas une nouvelle heure explicite et si l’heure utilisée correspond à l’une des heures déjà confirmées. La vérification générale reste en place pour les autres cas.

```python
using_confirmed_action = bool(
    recorded_times and data.action_at is None and action in recorded_times
)
if not active_at(ctx, occurrence.habit_id, action) and not using_confirmed_action:
    raise conflict("The habit was inactive when the action occurred")
```

*Extrait du principe de correction, mis en lignes pour la lecture. Les autres contrôles de délai et de validité de la saisie restent nécessaires.*

**Erik** — Cela ressemble au cas où je corrige une réponse de questionnaire. Je veux garder la date du fait décrit et indiquer que la correction arrive maintenant. Je n’ai pas besoin de transformer aujourd’hui en une nouvelle journée d’entraînement.

**ChatGPT** — C’est une bonne comparaison. Le test doit aussi vérifier la conséquence sur le solde. Dans V13, l’ancienne réponse est corrigée et le gain confirmé devient zéro. La restauration de la branche ne doit pas rendre ce gain par erreur.

**Reproduction R2** — Sur une copie, nous avons retiré l’exception `and not using_confirmed_action` de la condition finale. V13 a retrouvé le conflit 409 `The habit was inactive when the action occurred`. Le même scénario a réussi après remise en place de la condition livrée. C’est la branche du contrôle qui a été isolée. L’ensemble de la version historique n’a pas été réinstallé.

[Retour au parcours des corrections](#incidents)

<a id="d18"></a>

#### D18 · Deuxième conflit 409, la règle avait raison et le scénario était mal préparé

*Incident documenté et reproduit sur copie · Transcription L10953–L10962 et L10986*

**Erik** — Le message suivant est encore un 409. J’aurais pensé que le changement précédent devait corriger les deux. Pourquoi le second parle-t-il d’un titre ?

**ChatGPT** — Le second essai pose une autre question. Il veut vérifier qu’ajouter deux fois le même lien ne crée pas deux associations. Pour le préparer, le programme a créé une autre branche à l’aide d’une fonction pratique qui remplit automatiquement des informations.

**Erik** — Comme quand je duplique une fiche pour gagner du temps ?

**ChatGPT** — Exactement. Cette fonction permet de différencier le nom de l’identité, mais crée aussi un objectif nommé « Move ». Le premier objectif porte déjà ce titre. Au moment de relier le premier objectif à l’autre identité, celle-ci possède donc déjà un autre objet de même titre. Le premier ajout est bloqué avant qu’on puisse examiner la répétition.

| Ce que l’on souhaite tester | Situation avant correction | Situation après correction |
|---|---|---|
| Deux identités distinctes | Oui. | Oui. |
| Des titres d’objectifs compatibles au premier rattachement | Non. La branche de destination contient déjà « Move ». | Oui. Le deuxième objectif se nomme « Train ». |
| Possibilité de répéter exactement le même rattachement | La première tentative utile est bloquée. | La répétition peut atteindre le contrôle recherché. |
| Vérification des titres en double | Elle a correctement signalé un conflit. | Elle reste active et dispose de son propre scénario V01. |

**Erik** — Si je supprimais la vérification des titres pour faire passer le test, je pourrais croire que j’ai réparé le logiciel alors que j’ai retiré une protection.

**ChatGPT** — C’est pourquoi on examine d’abord la préparation. La correction historique crée explicitement une autre identité et un objectif intitulé « Train ». On peut ensuite demander deux fois les mêmes relations et compter les couples réellement conservés.

**Erik** — Je veux pouvoir répondre à la question « avez-vous changé le test parce que le logiciel ne marchait pas ? ». Ici je peux expliquer que le test s’arrêtait à une autre règle avant celle qu’il voulait examiner.

**ChatGPT** — Pour rendre cette réponse solide, vérifie aussi qu’un autre essai continue à refuser les noms en double. Ainsi, modifier la préparation de V03 ne retire pas du dossier le contrôle de l’unicité.

**Reproduction R3** — En remettant uniquement l’ancien appel de préparation `self.branch(" other")` dans le scénario V03, nous avons retrouvé le conflit `This identity already has a goal with this title`. L’utilisation des données distinctes de la version remise a permis au même scénario de réussir. Le code métier n’a pas été modifié dans cet exercice.

[Retour au parcours des corrections](#incidents)

<a id="d19"></a>

#### D19 · Le refus était attendu, mais la page d’erreur ne revenait pas correctement

*Incident documenté · Transcription L11293–L11418 et fichiers web remis*

**Erik** — J’essaie de créer une deuxième fois la même identité. Le logiciel le refuse. Pourtant le test est rouge. À ce stade, j’ai du mal à comprendre ce qui lui manque.

**ChatGPT** — Sépare l’événement en deux questions. Le système a-t-il empêché la création invalide ? La personne a-t-elle reçu une page exploitable pour comprendre et corriger la saisie ?

**Erik** — Si j’utilise l’application, je veux retrouver mon texte avec une indication qui explique le problème. Si tout se ferme, je ne peux même pas vérifier si j’avais écrit le nom deux fois.

**ChatGPT** — Dans la première partie de la trace, l’erreur de domaine indique qu’une identité de même nom existe déjà. Plus loin, une exception `FormError` termine l’exécution du scénario de formulaire. La règle a bien identifié le problème. Le parcours de retour au formulaire demande également une vérification.

**Erik** — Donc un test peut échouer après que le logiciel a pris la bonne décision, simplement parce qu’il n’arrive pas à la présenter correctement.

**ChatGPT** — Oui. Dans le code livré, le traitement du formulaire construit une réponse avec les valeurs soumises. L’application déclare explicitement un gestionnaire pour récupérer la réponse associée à `FormError`. Voici le passage de `app/main.py`.

```python
@app.exception_handler(FormError)
async def form_error(request: Request, exc: FormError):
    return exc.response
```

**Erik** — Est-ce qu’on peut dire qu’il a suffi d’ajouter ces lignes à ce moment-là ?

**ChatGPT** — Il faut être prudent. Une modification relative à ce gestionnaire apparaît déjà à la ligne 11046, avant la sortie en échec. La transcription seule ne permet donc pas d’attribuer la disparition du problème à l’ajout ultérieur de ces trois lignes. Le constat solide est qu’un essai a laissé remonter l’exception, puis qu’une exécution suivante a avancé jusqu’à un autre problème. Le test final V22 vérifie le code de refus, la valeur affichée et le message.

**Leçon de diagnostic** — Les trois assertions finales permettent d’expliquer ce que signifie « retour correct ». Le statut est 409, le champ garde « Active runner » et la page indique que le nom existe déjà. Elles ne démontrent pas que la formulation anglaise est accessible à toutes les personnes francophones. Ce point relève d’un essai d’usage.

[Retour au parcours des corrections](#incidents)

<a id="d20"></a>

#### D20 · Pourquoi le bouton de retour empêchait toute la page de s’ouvrir

*Incident documenté et reproduit sur copie · Transcription L11545–L11692, L11845–L11850 et L12043–L12045*

**Erik** — Le nom de l’erreur contient « archive ». J’avais commencé à chercher une erreur dans la manière dont on garde les points pendant les vacances.

**ChatGPT** — Regarde plutôt la dernière ligne du projet avant les messages internes des bibliothèques. La trace désigne la quatrième ligne du modèle `app/lifecycle/templates/confirm.html`. Elle prépare l’adresse du lien de retour. La page n’avait pas encore été présentée à la personne.

**Erik** — Mais pourquoi un lien que je n’ai même pas utilisé peut-il empêcher la page de s’afficher ?

**ChatGPT** — Le serveur prépare l’ensemble de la page avant de l’envoyer. Pour qu’un lien soit cliquable, il doit connaître son adresse au moment où il écrit le contenu HTML. Même si la personne n’a jamais l’intention de cliquer dessus, cette adresse doit être construite.

**Message enregistré**

```text
starlette.routing.NoMatchFound: No route exists for name "archive_confirmation" and params "habit_id".
```

**Erik** — Je vois qu’on lui donne la référence de l’habitude. Qu’est-ce qui lui manque ?

**ChatGPT** — Pour ouvrir la confirmation, l’adresse a besoin de connaître la fiche et l’action, par exemple archiver ou restaurer. Mais le lien de retour devrait pointer vers le détail de la fiche. Là, la référence de l’habitude suffit. Dans le contexte de rendu observé, le nom générique `endpoint` a conduit à utiliser la destination de confirmation avec les paramètres de la fiche de détail.

**Erik** — Je pourrais ajouter l’action manquante dans le lien.

**ChatGPT** — Cela pourrait permettre de fabriquer une adresse tout en renvoyant l’utilisateur vers la page qu’il essaie de quitter. Une adresse techniquement valide peut encore mener au mauvais endroit. La correction historique distingue la destination de détail sous le nom `detail_endpoint`. La partie Python et le modèle HTML sont modifiés ensemble.

| Emplacement | Avant | Après |
|---|---|---|
| Nom transmis par le routeur | `"endpoint": endpoint` | `"detail_endpoint": endpoint` |
| Destination utilisée par le modèle | `url_for(endpoint, **params)` | `url_for(detail_endpoint, **params)` |
| Sens du lien | Le nom pouvait être confondu avec la route active. | Le lien demande explicitement la destination de détail. |

**Erik** — Si je corrige seulement le modèle, je demande une information que la partie Python ne fournit pas. Si je corrige seulement la partie Python, le modèle continue de chercher l’ancien nom.

**ChatGPT** — Voilà pourquoi les deux changements forment une seule correction. Après eux, le journal rapporte vingt tests réussis. Une bonne vérification manuelle complémentaire consisterait à ouvrir la confirmation puis à utiliser « Retour » et à vérifier qu’aucune archive n’a été créée. Le test automatisé de la page ne se substitue pas à toute cette navigation.

**Reproduction R4** — Sur une copie, nous avons remis le nom générique dans le contexte Python et dans le modèle de confirmation. V22 a reproduit la même erreur `NoMatchFound` avec `archive_confirmation` et `habit_id`. Le rétablissement des deux références explicites a fait réussir V22. Une expérience complémentaire montrera qu’un autre défaut peut produire exactement le même message à un autre endroit.

[Retour au parcours des corrections](#incidents)

### 56.1 — Comment lire les preuves d’exécution

**Erik** — Dans mon rapport, je peux dire qu’il y a vingt-sept tests. Mais si l’on me demande « lequel vérifie cette règle ? », j’ai besoin de retrouver autre chose qu’un total.

**ChatGPT** — Nous allons relire chaque scénario avec quatre questions. Quel risque a motivé l’essai ? Quelles données ont été préparées ? Quel résultat a été comparé ? Qu’est-ce qui reste en dehors de cette comparaison ? Les fiches V01 à V27 sont des repères ajoutés à cette édition. Elles correspondent chacune à une fonction réellement exécutée. Les références T-01 à T-14 de la matrice initiale désignent les critères prévus pendant la conception.

**Nouvelle exécution pour cette édition.** Les commandes de découverte ont été lancées à partir de la copie du prototype remis, avec Python 3.12.16 et une instance temporaire dédiée de PostgreSQL 16.2. Les données de démonstration personnelles n’ont pas servi à ces essais. L’instance a été arrêtée à la fin. Les versions Docker prévues dans le dossier, Python 3.11 et PostgreSQL 17, n’ont pas été relancées lors de ce contrôle.

```bash
python -m unittest discover -s tests -v
python -m unittest discover -s tests -p postgres_integration.py -v
```

**Erik** — Pourquoi faut-il lancer deux commandes ? La première ne cherche-t-elle pas déjà tous les fichiers du dossier ?

**ChatGPT** — Par défaut, la découverte cherche les fichiers qui correspondent à `test*.py`. Les deux premiers fichiers commencent par ce préfixe. Le fichier `postgres_integration.py` porte un autre nom. La seconde commande indique exactement le fichier à découvrir. Elle suppose une base de test accessible et configurée. Dans le parcours Docker du README, on retrouve cette distinction avec `make test` et `make test-postgres`.

**Sorties de la nouvelle exécution, extraits**

```text
Ran 25 tests in 0.817s

OK

Ran 2 tests in 0.271s

OK
```

**Avertissement de compatibilité** — Starlette signale que l’utilisation de `httpx` avec son client de test est dépréciée dans cet environnement. Les contrôles se sont terminés avec succès. Avant une mise à jour des dépendances, il faudra vérifier la compatibilité du client et relancer les mêmes scénarios. La durée affichée décrit cette exécution ponctuelle et ne mesure pas les performances de l’application.

**Erik** — Si un test appelle une fonction qui doit refuser ma demande, est-ce que le mot « erreur » signifie que le test a échoué ?

**ChatGPT** — Lis d’abord ce qui est attendu. Dans un bloc `assertRaisesRegex`, le test exige qu’une exception du type prévu se produise avec le motif attendu. Si le logiciel laisse passer une demande interdite, le test échoue. Une réponse HTTP 409 ou 422 peut donc être la preuve que la règle fonctionne dans ce cas.

| Ce que je lis | Traduction pour ma relecture |
|---|---|
| `assertEqual(a, b)` | Je compare deux valeurs. Si elles diffèrent, je dois comprendre laquelle était attendue. |
| `assertTrue` ou `assertFalse` | Je vérifie qu’une condition est satisfaite ou non. |
| `assertIn` | Je cherche un élément, une référence ou un message dans une réponse. |
| `assertRaisesRegex` | J’attends un refus précis. Une autre erreur ne suffit pas. |
| `subTest` | Plusieurs valeurs sont essayées au sein de la même fonction. Elles ne sont pas comptées ici comme des tests indépendants. |
| `setUp` | Je prépare les données de départ avant chaque scénario. |
| `ok` | Toutes les vérifications de cette fonction se sont terminées comme prévu. |

#### Pourquoi l’horloge ne donne pas toujours la date de la soutenance

**Erik** — J’ouvre le fichier de test et il indique le 13 décembre à midi. Pourtant nous faisons la relecture le 18. Est-ce que le programme s’est trompé de jour ?

**ChatGPT** — Le test métier choisit une horloge fixe pour maîtriser les échéances. Il peut faire passer dix jours sans attendre réellement dix jours. La référence UTC évite que l’heure locale de la machine change le scénario de départ. Le test consacré aux changements d’heure impose ensuite un fuseau particulier.

*`tests/test_domains.py` · lignes 16 à 23*

```python
class DomainTest(unittest.TestCase):
    def setUp(self):
        self.now = datetime(2026, 12, 13, 12, tzinfo=timezone.utc)
        self.records = ProfileRecords(profile=Profile(id=uuid4(), time_zone="UTC"))

    @property
    def ctx(self):
        return Context(self.records, self.now)
```

**ChatGPT** — Les commentaires en français sont des explications pédagogiques. Les extraits de code et les noms anglais ci-dessous proviennent des fichiers examinés. Chaque extrait isole une vérification. Les points de suspension dans les blocs de refus indiquent les instructions omises. Le repère de fichier donne l’étendue de la méthode pour une lecture complète.

<a id="vm"></a>

### 56.2 — Les 18 scénarios métier

<a id="v01"></a>

#### V01 · Reconnaître le même nom malgré sa présentation

*US-01 · US-02 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 52 à 61  
`test_unique_names_and_profile_ownership`

**Erik** — Je saisis « Active » puis je recommence avec des majuscules et des espaces. Pourquoi empêcher la deuxième création si les caractères sont différents ?

**ChatGPT** — La personne verrait deux noms presque identiques et risquerait de renseigner la mauvaise fiche. Le scénario essaie cette variante, puis introduit une autre identité avec un objectif de même titre. Le titre peut exister dans un autre contexte. Il faut refuser de rassembler deux objectifs homonymes dans la même identité.

**Résultat vérifié** — Le nom équivalent est refusé. Une association ambiguë est bloquée et une identité inexistante ne peut pas recevoir d’objectif. Le sélecteur conserve le choix encore disponible.

*Extrait de la vérification, ligne 54.*

```python
with self.assertRaisesRegex(DomainError, "already exists"):
    ...
```

**Ce que cet essai laisse ouvert** — Une erreur de frappe comme « Actve » est une autre question. Le test ne démontre aucune détection approximative des fautes.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v02"></a>

#### V02 · Empêcher une activation sans action réalisable

*US-01 · US-04 · US-14 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 63 à 75  
`test_activation_requires_habit_and_validation`

**Erik** — J’ai créé mon identité et mon objectif. Si j’appuie sur « Activer », qu’est-ce que l’application pourra me proposer ce soir ?

**ChatGPT** — Rien pour l’instant. Le test commence dans cet état. Ensuite il essaie une étape dont la durée manque, puis une durée de trois minutes. Il examine aussi le cas où l’on demande une réduction sans décrire le comportement visé.

**Résultat vérifié** — Les demandes invalides échouent et la collection des habitudes reste vide. Empêcher une mauvaise création ne suffit pas si une fiche incomplète reste enregistrée.

*Extrait de la vérification, ligne 65.*

```python
with self.assertRaisesRegex(DomainError, "configured habit"):
    ...
```

**Ce que cet essai laisse ouvert** — Les deux durées refusées ne prouvent pas à elles seules que deux minutes exactes sont acceptées. Nous vérifions cette frontière séparément dans l’exercice complémentaire.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v03"></a>

#### V03 · Relier deux fois sans dupliquer

*US-02 · US-03 · US-10 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 77 à 88  
`test_repeated_links_keep_one_association_and_picker_excludes_links`

**Erik** — Comment une habitude peut-elle être présente dans deux objectifs sans apparaître deux fois dans le même ?

**ChatGPT** — Le test crée une deuxième branche. Il ajoute deux fois le même lien entre identité et objectif, puis deux fois celui entre objectif et habitude. Il examine les collections de liens et la liste des éléments encore disponibles pour une nouvelle association.

**Résultat vérifié** — Le scénario aboutit à trois couples identité–objectif et deux couples objectif–habitude. L’habitude déjà reliée ne revient pas parmi les choix disponibles pour ce même objectif.

*Extrait de la vérification, ligne 86.*

```python
self.assertEqual(len(self.records.goal_habits), 2)
```

**Ce que cet essai laisse ouvert** — Les nombres trois et deux viennent de cette configuration précise. Ils ne constituent pas une limite au nombre de liens autorisés.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v04"></a>

#### V04 · Changer la consigne de demain sans réécrire hier

*US-03 · US-04 · US-05 · US-08 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 90 à 101  
`test_edit_regenerates_future_occurrences_and_keeps_historical_steps`

**Erik** — Si je change « mettre mes chaussures » en un nouveau geste, pourquoi ne pas simplement remplacer le texte partout ?

**ChatGPT** — La personne vient de confirmer une séance avec la consigne initiale. On conserve une référence à la séance du lendemain avant de modifier les étapes. Après modification, on vérifie l’ancienne réponse, l’ancien rendez-vous futur et son remplaçant.

**Résultat vérifié** — La séance commencée conserve « Shoes ». Le rendez-vous futur initial porte le motif « rescheduled ». La nouvelle séance contient « New first ». La conversion directe en réduction est refusée.

*Extrait de la vérification, ligne 97.*

```python
self.assertEqual(first.configuration.steps[0].label, "Shoes")
```

**Ce que cet essai laisse ouvert** — Sans la vérification du rendez-vous remplacé, deux séances pourraient coexister demain tout en donnant l’impression que le changement a réussi.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v05"></a>

#### V05 · Faire face à une heure inexistante ou répétée

*US-05 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 103 à 111  
`test_dst_and_activation_after_first_slot`

**Erik** — Pourquoi le test utilise-t-il New York si je fais ma soutenance à Nancy ?

**ChatGPT** — Le programme a besoin d’exemples où une heure locale est sautée ou se reproduit. Le test choisit deux dates précises à New York. Il prévoit aussi 9 h et 18 h chaque jour et active l’habitude quand le premier horaire du jour est passé.

**Résultat vérifié** — Le 8 mars 2026 à 2 h 30 est reporté au premier instant disponible, soit 7 h UTC. Le 1er novembre à 1 h 30 correspond au premier passage, soit 5 h 30 UTC. Le planning compte treize séances, une aujourd’hui et deux pendant chacun des six jours suivants.

*Extrait de la vérification, ligne 111.*

```python
self.assertEqual([item.scheduled_at.hour for item in items if item.scheduled_date == self.ctx.today], [18])
```

**Ce que cet essai laisse ouvert** — Deux cas dans ce fuseau ne garantissent pas la justesse de tous les calendriers du monde. L’exemple français devra être essayé séparément si on veut en faire une démonstration.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v06"></a>

#### V06 · Rouvrir le programme après dix jours

*US-05 · US-08 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 113 à 121  
`test_horizon_fills_gap_after_absence`

**Erik** — Si l’application prépare une semaine à la fois, que devient le huitième jour lorsque je pars dix jours ?

**ChatGPT** — L’horloge du test est avancée de dix jours. La fonction de rafraîchissement doit combler l’intervalle manquant et préparer les prochains jours. Deux dates servent de témoins, une située dans l’intervalle passé et une à la fin de la nouvelle période visible.

**Résultat vérifié** — Une séance existe huit jours après le départ et une autre six jours après le retour. Le logiciel n’a pas considéré que la période entre les deux ouvertures pouvait être ignorée.

*Extrait de la vérification, ligne 118.*

```python
self.assertEqual(self.occurrence(original + timedelta(days=8), habit.id).scheduled_date,
                         original + timedelta(days=8))
```

**Ce que cet essai laisse ouvert** — Un rendez-vous retrouvé n’est pas une preuve de réalisation. La personne peut très bien n’avoir rien déclaré à cette date.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v07"></a>

#### V07 · Passer du brouillon à une correction

*US-04 · US-07 · US-09 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 123 à 142  
`test_draft_partial_completion_and_correction`

**Erik** — Si je coche d’abord la deuxième étape puis la première, pourquoi les points ne suivent-ils pas l’ordre de mes clics ?

**ChatGPT** — Un envoi vide reste en attente. La seconde étape confirmée seule donne un travail en cours et zéro point. La clôture de l’objectif est refusée. Quand le premier geste est confirmé, la séance devient complète. On retire ensuite la réponse à la deuxième étape.

**Résultat vérifié** — Le gain atteint quatorze, puis le total confirmé revient à dix. Trois modifications de saisie n’ont produit que deux mouvements de points, plus quatorze puis moins quatre. Le statut final est « minimum_success ».

*Extrait de la vérification, ligne 142.*

```python
self.assertEqual([event.effective for event in self.records.events], [14, -4])
```

**Ce que cet essai laisse ouvert** — Retirer un crédit attribué par erreur diffère d’une pénalité pour une option non réalisée. Le même total de dix aurait pu être atteint sans aucune correction.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v08"></a>

#### V08 · Reconnaître une confirmation après reconstruction des données

*US-07 · US-09 · US-13 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 144 à 154  
`test_retry_persists_confirmation_after_model_round_trip`

**Erik** — Si la réponse disparaît de l’écran, comment être sûr que le serveur ne se contente pas de se souvenir de mon dernier clic pendant quelques secondes ?

**ChatGPT** — On transforme les données du profil en texte JSON et on les reconstruit. On avance ensuite l’horloge d’une heure avant de présenter la même demande. On change enfin les données tout en gardant la première référence.

**Résultat vérifié** — La demande identique retrouve la réponse initiale. Le contenu différent est refusé. Un seul mouvement d’XP subsiste.

*Extrait de la vérification, ligne 151.*

```python
self.assertEqual(activity.log(self.ctx, occurrence.id, data), first)
```

**Ce que cet essai laisse ouvert** — La conversion aller-retour du modèle ne redémarre pas PostgreSQL. Le scénario V26 examine une autre étape de cette chaîne.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v09"></a>

#### V09 · Refuser une date future et une étape étrangère

*US-07 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 156 à 162  
`test_future_action_and_unrelated_steps_rejected`

**Erik** — Je peux envoyer une fiche qui semble bien remplie. Cela garantit-il qu’elle correspond réellement à ma séance ?

**ChatGPT** — Le test essaie une action à une heure que l’horloge du serveur n’a pas encore atteinte, puis une étape qui n’appartient pas à la séance. Ces deux demandes risquent de paraître correctes si on regarde seulement le format de la date et de la référence.

**Résultat vérifié** — Une erreur signale la période de saisie et une autre l’absence de rattachement. Le programme contrôle le sens de la demande dans son contexte.

*Extrait de la vérification, ligne 161.*

```python
with self.assertRaisesRegex(DomainError, "belong"):
    ...
```

**Ce que cet essai laisse ouvert** — Il reste impossible de prouver que la personne a physiquement accompli le geste à l’heure déclarée.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v10"></a>

#### V10 · Compenser une réussite reçue en retard

*US-07 · US-09 · US-13 · US-14 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 164 à 181  
`test_reduction_daily_partial_and_late_sync_compensation`

**Erik** — Comment une seule journée de réduction peut-elle donner deux mouvements positifs quand la réponse arrive en retard ?

**ChatGPT** — Un premier bilan partiel rapporte cinq points. Deux journées suivantes arrivent à échéance et le solde revient à zéro. Une réussite complète, enregistrée à temps pour la troisième journée, est ensuite reçue avec ses dates originales.

**Résultat vérifié** — Le registre contient successivement +5, −5, +5 et +10. Le troisième mouvement restitue une perte appliquée trop tôt. Le dernier rémunère la réussite. Le solde est quinze, tandis que la confirmation du dernier résultat indique dix.

*Extrait de la vérification, ligne 181.*

```python
self.assertEqual([event.effective for event in self.records.events], [5, -5, 5, 10])
```

**Ce que cet essai laisse ouvert** — On vérifie un retour admissible. Une déclaration créée tardivement sans trace de sauvegarde initiale n’a pas automatiquement droit à cette correction.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v11"></a>

#### V11 · Chercher une lecture au jour de l’action

*US-07 · US-08 · US-09 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 183 à 196  
`test_history_dates_calendar_and_level_thresholds`

**Erik** — Si j’ai planifié lundi et réalisé mardi, pourquoi les deux pages ne parlent-elles pas nécessairement de lundi ?

**ChatGPT** — La séance est créée à la date initiale. L’horloge est avancée d’un jour et le premier geste est confirmé à cette nouvelle date. Le calendrier puis l’historique de points sont consultés pour ce jour précis.

**Résultat vérifié** — Le calendrier donne une réussite minimale. Le filtre de l’historique retrouve un événement et le prochain seuil de cette habitude est cinquante.

*Extrait de la vérification, ligne 193.*

```python
self.assertEqual(data["indicators"][self.ctx.today], {"minimum_success": 1})
```

**Ce que cet essai laisse ouvert** — Le scénario vérifie la date de l’action et un prochain seuil. Il ne traverse pas tous les niveaux de la courbe quadratique.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v12"></a>

#### V12 · Répartir deux gains sur trois identités

*US-02 · US-03 · US-09 · US-10 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 198 à 214  
`test_shared_goal_allocations_and_rotation`

**Erik** — Je pensais trouver vingt points en additionnant les deux objectifs. Pourquoi chacun affiche-t-il déjà vingt ?

**ChatGPT** — Deux séances contribuent aux deux objectifs. On compare donc les indicateurs de chaque objectif au total du profil, puis les parts attribuées à trois identités. Le test trie les parts afin de vérifier leur distribution indépendamment de leurs noms.

**Résultat vérifié** — Le profil totalise vingt. Chaque objectif affiche vingt. Les trois identités ont six, sept et sept. Les identités se partagent donc exactement vingt points.

*Extrait de la vérification, ligne 214.*

```python
self.assertEqual(sorted(xp.summary(self.ctx, "identity", item.id).balance for item in [first, *others]), [6, 7, 7])
```

**Ce que cet essai laisse ouvert** — Le tri efface l’identité des bénéficiaires. Il prouve la répartition sur ces deux séances et ne suffit pas à confirmer à qui reviendra chaque reste dans toutes les configurations.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v13"></a>

#### V13 · Vérifier un aperçu devenu périmé

*US-10 · US-11 · US-07 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 216 à 236  
`test_archive_confirmation_recheck_restore_and_corrections`

**Erik** — J’accepte d’archiver une branche. Pourquoi le programme me redemande-t-il mon avis si j’avais déjà accepté ?

**ChatGPT** — Entre l’aperçu et la confirmation, une autre branche devient active pour la même habitude. La conséquence n’est plus celle affichée initialement. Le test examine la deuxième confirmation, l’archivage direct de l’habitude, la correction d’un geste passé puis la restauration.

**Résultat vérifié** — Le premier accord devient caduc. La nouvelle branche conserve un chemin actif après le premier archivage. La correction ramène le crédit à zéro et la restauration retrouve l’habitude sans réinventer de points.

*Extrait de la vérification, ligne 225.*

```python
with self.assertRaisesRegex(DomainError, "impact changed"):
    ...
```

**Ce que cet essai laisse ouvert** — Le cas fait intervenir plusieurs opérations. En cas d’échec, il faudra localiser la première étape où l’état a changé de façon inattendue.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v14"></a>

#### V14 · Conserver une heure quand le rappel est désactivé

*US-05 · US-06 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 238 à 248  
`test_reminder_preferences_validate_schedule_and_keep_disabled_time`

**Erik** — Pourquoi garder 18 h si j’ai décidé de désactiver le rappel ?

**ChatGPT** — L’heure est mon réglage préféré. Le fait de recevoir ou non une alerte est une seconde information. Le test active un rappel pour une activité prévue à 18 h, le désactive et examine aussi une habitude sans programmation.

**Résultat vérifié** — L’heure reste fixée à 18 h alors que la préférence est désactivée. La capacité de diffusion est fausse. Activer un rappel sans programmation est refusé.

*Extrait de la vérification, ligne 245.*

```python
self.assertFalse(result["delivery_available"])
```

**Ce que cet essai laisse ouvert** — La vérification porte sur les préférences conservées. Elle ne livre ni message sur un téléphone ni notification dans un navigateur.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v15"></a>

#### V15 · Réutiliser une séance avant d’en créer une autre

*US-05 · US-07 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 250 à 257  
`test_spontaneous_reuses_same_day_pending_occurrence`

**Erik** — J’ai marché plus tôt que prévu. Faut-il me proposer une autre marche parce que je suis passé par le bouton spontané ?

**ChatGPT** — La première demande spontanée arrive alors que la journée a encore une séance disponible. Après confirmation de cette séance, une seconde demande arrive le même jour. Les deux appels n’ont plus le même contexte.

**Résultat vérifié** — Le premier renvoie la référence du rendez-vous déjà prévu. Le second fournit une véritable séance spontanée. Le changement de réponse vient du changement d’état.

*Extrait de la vérification, ligne 253.*

```python
self.assertEqual(item["id"], self.occurrence(self.ctx.today).id)
```

**Ce que cet essai laisse ouvert** — Le scénario ne départage pas à lui seul tous les cas de plusieurs horaires encore libres dans la journée.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v16"></a>

#### V16 · Préserver le solde pendant un archivage complet

*US-09 · US-11 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 259 à 268  
`test_fully_archived_habit_stops_penalties_and_preserves_balance`

**Erik** — Quelle preuve permet de choisir entre les deux versions de la règle des vacances ?

**ChatGPT** — On confirme un premier geste, on avance de deux jours, puis on archive directement l’habitude. On avance encore de douze jours avant de demander au logiciel de réexaminer les échéances.

**Résultat vérifié** — Le solde reste de dix et le registre contient toujours une seule écriture. Une perte suivie d’un remboursement aurait pu laisser dix points mais plusieurs lignes. Le nombre d’événements permet d’écarter ce cas.

*Extrait de la vérification, ligne 267.*

```python
self.assertEqual(xp.summary(self.ctx).balance, 10)
```

**Ce que cet essai laisse ouvert** — L’archivage d’une identité qui laisse un autre chemin actif doit être étudié séparément. V13 explique cette différence.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v17"></a>

#### V17 · Ne pas redistribuer le passé lors d’une nouvelle liaison

*US-02 · US-09 · US-10 · US-13 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 270 à 282  
`test_new_links_do_not_reattribute_past_action_on_replay`

**Erik** — Une heure après ma lecture, je l’associe à un autre objectif. Qui doit recevoir les points si la déclaration arrive après cette modification ?

**ChatGPT** — On garde l’heure initiale de l’action et de sa sauvegarde. L’horloge avance d’une heure. Une nouvelle branche est construite et activée avant que le message portant l’heure d’origine ne soit traité.

**Résultat vérifié** — La première identité reçoit dix points. La seconde reste à zéro pour cette lecture. L’état présent des liens n’a pas été appliqué rétroactivement.

*Extrait de la vérification, ligne 282.*

```python
self.assertEqual(xp.summary(self.ctx, "identity", other.id).balance, 0)
```

**Ce que cet essai laisse ouvert** — Cette vérification traite l’ajout d’un lien. Un retrait suivi d’une restauration constituerait un scénario supplémentaire.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v18"></a>

#### V18 · Ne jamais créer de dette

*US-09 · US-14 · Réussi lors de la nouvelle exécution*  
`tests/test_domains.py` · lignes 284 à 295  
`test_penalty_is_capped_and_zero_events_are_omitted`

**Erik** — Pourquoi regarder à la fois le nombre théorique et le nombre réellement soustrait ?

**ChatGPT** — Une réduction partielle donne cinq points. Une correction retire trois, ce qui en laisse deux. Le programme doit traiter les échéances après douze jours. Une perte théorique de cinq dépasse ce qu’il reste.

**Résultat vérifié** — Le test retrouve une pénalité théorique de −5, une perte effective de −2 et le motif « insufficient_balance ». Le solde termine à zéro. Les pertes sans effet ne produisent pas de nouvelles lignes de pénalité.

*Extrait de la vérification, ligne 293.*

```python
self.assertEqual([(item.theoretical, item.effective, item.cap_reason) for item in penalties],
                         [(-5, -2, "insufficient_balance")])
```

**Ce que cet essai laisse ouvert** — Un contrôle du solde seul aurait laissé passer un journal rempli de pertes nulles ou un montant théorique perdu.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="vh"></a>

### 56.3 — Les 7 scénarios HTTP et HTML

<a id="v19"></a>

#### V19 · Retrouver les éléments du bon profil par l’API

*US-01 · US-02 · US-03 · Réussi lors de la nouvelle exécution*  
`tests/test_http.py` · lignes 54 à 71  
`test_structure_endpoints_and_profile_isolation`

**Erik** — Pourquoi refaire par le serveur ce que l’on a déjà vérifié directement dans les règles ?

**ChatGPT** — On passe par les routes qui créent, relisent, renomment et relient les éléments. On remplace ensuite le profil de test. L’identifiant d’une habitude est encore connu du scénario, même si le second profil ne devrait pas la voir.

**Résultat vérifié** — Les nouvelles valeurs se relisent, les éléments reliés quittent les listes disponibles et le deuxième profil reçoit une liste vide. Les tentatives ciblées sur la première habitude renvoient 404.

*Extrait de la vérification, ligne 67.*

```python
self.assertEqual(self.api("GET", "/habits")[0]["title"], "Morning walk")
```

**Ce que cet essai laisse ouvert** — Les profils sont fournis au test par substitution. Ce résultat ne certifie pas un système complet de connexion, de mot de passe ou de gestion des sessions.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v20"></a>

#### V20 · Envoyer deux fois la même confirmation HTTP

*US-05 · US-07 · US-08 · US-09 · US-13 · Réussi lors de la nouvelle exécution*  
`tests/test_http.py` · lignes 73 à 94  
`test_activity_progress_and_offline_replay_http_contract`

**Erik** — Je veux retrouver la preuve dans plusieurs écrans. Par quoi commencer ?

**ChatGPT** — On lit la journée, on prend la séance en attente, puis on envoie une déclaration complète avec sa référence. Le même contenu repart. Une troisième demande remplace la réussite par un résultat partiel sans changer de référence.

**Résultat vérifié** — La première réponse indique dix points, la seconde est identique et la troisième produit 409. Le profil et l’habitude indiquent dix, le registre contient un mouvement et le 13 décembre 2026 affiche une réalisation complète. Le planning renvoie sept séances à venir.

*Extrait de la vérification, ligne 84.*

```python
self.assertEqual(self.api("POST", f"{path}/logs", json=operation), result)
```

**Ce que cet essai laisse ouvert** — Ce parcours HTTP est très utile pour repérer les désaccords entre vues. Il ne reproduit pas l’action d’un téléphone réellement privé de réseau.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v21"></a>

#### V21 · Lire un message d’erreur et confirmer une archive

*US-06 · US-10 · US-11 · Réussi lors de la nouvelle exécution*  
`tests/test_http.py` · lignes 96 à 112  
`test_lifecycle_reminders_and_error_fields`

**Erik** — À quoi sert le chiffre 422 si je ne sais pas quelle case corriger ?

**ChatGPT** — On transmet une heure avec le suffixe Z dans un champ qui attend une heure locale. Puis on active le rappel sans fournir d’heure et on vérifie le réglage choisi. Enfin on compare l’aperçu d’archivage avec une liste erronée puis avec la bonne liste.

**Résultat vérifié** — La réponse 422 pointe le champ de l’heure. La préférence relue vaut 20 h. Un aperçu incohérent entraîne un conflit 409. L’identité archivée quitte l’arbre actif, puis la restauration et la suspension sont exercées.

*Extrait de la vérification, ligne 99.*

```python
self.assertIn("time", invalid["detail"][0]["loc"])
```

**Ce que cet essai laisse ouvert** — Une erreur localisable par le programme reste à traduire en consigne compréhensible pour une personne. La lisibilité ne se déduit pas du code HTTP.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v22"></a>

#### V22 · Passer par les vrais formulaires HTML

*US-01 · US-02 · US-03 · US-07 · US-09 · Réussi lors de la nouvelle exécution*  
`tests/test_http.py` · lignes 114 à 148  
`test_html_forms_reuse_controllers_and_render_submitted_values`

**Erik** — Est-ce que toutes les vérifications passent uniquement par des messages techniques que l’utilisateur ne voit jamais ?

**ChatGPT** — Ce scénario envoie un nom dans le formulaire, provoque un doublon, essaie une activation prématurée puis ajoute l’objectif et l’habitude. Il récupère la référence de l’opération dans la page de saisie, confirme le geste et interroge ensuite la progression.

**Résultat vérifié** — La création oriente vers la page suivante avec 303. Le doublon renvoie 409 en conservant le nom saisi et le motif. Après configuration, la progression obtenue par l’API montre dix points. Des pages liées sont ensuite ouvertes.

*Extrait de la vérification, ligne 122.*

```python
self.assertIn('value="Active runner"', duplicate.text)
```

**Ce que cet essai laisse ouvert** — Le client de test reçoit le HTML. Il ne juge ni le positionnement des boutons ni leur utilisation au clavier sur un vrai appareil.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v23"></a>

#### V23 · Empêcher une modification à moitié enregistrée

*US-03 · US-04 · Réussi lors de la nouvelle exécution*  
`tests/test_http.py` · lignes 150 à 153  
`test_invalid_patch_rolls_back_partial_changes`

**Erik** — Je corrige deux cases. Une seule est invalide. Est-ce que l’autre a quand même modifié ma fiche ?

**ChatGPT** — Le même message contient une nouvelle description « Discard » et une liste vide d’étapes. Le serveur doit répondre qu’il ne peut pas enregistrer cette modification. Le test relit ensuite la fiche au lieu de s’arrêter à l’erreur.

**Résultat vérifié** — La demande reçoit 422 et la description relue est encore vide. Le changement valide pris isolément n’a pas été gardé après le refus de l’ensemble.

*Extrait de la vérification, ligne 153.*

```python
self.assertEqual(self.api("GET", f"/habits/{habit}")["description"], "")
```

**Ce que cet essai laisse ouvert** — V26 revient sur cette situation avec une base PostgreSQL réelle et une nouvelle instance de l’application.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v24"></a>

#### V24 · Détacher une habitude sans la rendre introuvable

*US-02 · US-03 · US-10 · Réussi lors de la nouvelle exécution*  
`tests/test_http.py` · lignes 155 à 167  
`test_unlink_routes_require_a_remaining_parent`

**Erik** — Si je retire mon habitude de son objectif, pourquoi le serveur m’en empêche-t-il d’abord puis l’accepte-t-il ensuite ?

**ChatGPT** — La première demande laisserait la fiche sans rattachement. Le scénario crée de nouveaux liens, retire les anciens et relit les objets restants ainsi que l’historique de liaison.

**Résultat vérifié** — Les premières suppressions renvoient 409. Une fois les liens de remplacement présents, les suppressions réussissent avec 204. L’habitude et l’objectif retrouvent chacun leur nouveau parent. Le dernier changement de lien indique un retrait.

*Extrait de la vérification, ligne 167.*

```python
self.assertFalse(self.api("GET", f"/goals/{goal}")["link_history"][-1]["added"])
```

**Ce que cet essai laisse ouvert** — La suppression de la relation conserve les fiches. Cela ne démontre pas l’effacement définitif d’un compte.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v25"></a>

#### V25 · S’assurer que la documentation décrit le bon formulaire technique

*US-07 · Réussi lors de la nouvelle exécution*  
`tests/test_http.py` · lignes 169 à 174  
`test_openapi_describes_request_and_response_models`

**Erik** — Si l’API fonctionne, pourquoi consacrer un test à sa documentation ?

**ChatGPT** — Une autre personne pourrait créer une interface à partir d’un contrat devenu obsolète. Le test ouvre le document OpenAPI généré et cherche l’opération POST qui déclare une réalisation pour une occurrence.

**Résultat vérifié** — La demande est décrite par LogInput et la réponse réussie par OccurrenceDetails. Le document répond avec le statut 200.

*Extrait de la vérification, ligne 174.*

```python
self.assertIn("OccurrenceDetails", operation["responses"]["200"]["content"]["application/json"]["schema"]["$ref"])
```

**Ce que cet essai laisse ouvert** — Une opération de référence est inspectée. L’essai ne compare pas automatiquement chaque route à chaque exemple du fichier statique distribué.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="vp"></a>

### 56.4 — Les 2 scénarios avec PostgreSQL

<a id="v26"></a>

#### V26 · Redémarrer l’application et retrouver la réponse

*US-03 · US-04 · US-07 · US-09 · US-13 · Réussi lors de la nouvelle exécution*  
`tests/postgres_integration.py` · lignes 30 à 53  
`test_api_writes_and_replays_survive_application_restart`

**Erik** — Que se passe-t-il si le service redémarre entre mon premier clic et ma deuxième tentative ?

**ChatGPT** — Un premier client crée les données et confirme une action. Il tente aussi une modification invalide. Une autre instance de l’application ouvre ensuite le même profil PostgreSQL et renvoie la demande de confirmation initiale.

**Résultat vérifié** — La description reste intacte, la réponse retrouvée correspond à la première, le registre conserve un seul événement et le solde vaut dix. L’information a survécu au remplacement de l’application.

*Extrait de la vérification, ligne 52.*

```python
self.assertEqual(api.get("/api/v1/xp-events").json()["total"], 1)
```

**Ce que cet essai laisse ouvert** — La base est restée en service. Ce test ne restaure pas une sauvegarde après destruction du stockage et ne redémarre pas toute la machine.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="v27"></a>

#### V27 · Conserver deux changements qui arrivent presque ensemble

*US-01 · Réussi lors de la nouvelle exécution*  
`tests/postgres_integration.py` · lignes 55 à 73  
`test_concurrent_writes_keep_both_updates`

**Erik** — Si deux fenêtres ajoutent chacune une identité, la dernière risque-t-elle d’effacer le travail de la première ?

**ChatGPT** — Deux tâches sont lancées ensemble sur le même profil. Chacune ouvre une transaction et crée une identité. Une pause volontaire permet à l’autre tâche d’avancer. Une nouvelle transaction relit les noms après la fin des deux tâches.

**Résultat vérifié** — L’ensemble final contient « First » et « Second ». Le test vérifie les noms exacts et ne dépend pas de l’ordre dans lequel les deux tâches se terminent.

*Extrait de la vérification, ligne 71.*

```python
self.assertEqual({item.name for item in records.identities.values()}, {"First", "Second"})
```

**Ce que cet essai laisse ouvert** — Deux créations concurrentes réussies ne donnent ni une limite de charge ni une preuve pour tous les conflits possibles sur un même champ.

[Retour aux vérifications](#validation) · [Consulter la matrice des besoins](#couverture)

<a id="limites"></a>

### 56.5 — Huit essais complémentaires autour des deux minutes

**Erik** — Dans le tableau de la section 49, nous avions prévu une, deux et trois minutes. Maintenant que le code existe, pouvons-nous effectivement demander au programme ce qu’il accepterait ?

**ChatGPT** — Nous avons appelé le modèle `StepInput` puis la fonction `validate_steps` en utilisant une seule étape de lecture de type `build`. Les résultats ci-dessous ont été relevés séparément des vingt-sept fonctions de la suite. Ils concernent la validation en Python. Ils ne mesurent pas la durée réelle du geste et ne vérifient pas les contraintes de chaque champ du navigateur.

| Durée proposée en minutes | Premier geste facultatif ? | Résultat observé | Comment le lire |
|---|---|---|---|
| Absente | Non | DomainError | La donnée vide peut être représentée, mais la règle du premier geste exige une durée. |
| 0 | Non | ValidationError | Le modèle rejette une valeur qui n’est pas strictement positive. |
| 0,5 | Non | Accepté | Trente secondes suffisent dans la couche métier. |
| 1 | Non | Accepté | Une action inférieure à deux minutes est recevable. |
| 2 | Non | Accepté | La limite est incluse. |
| 2,01 | Non | DomainError | Un dépassement de 0,01 minute, soit 0,6 seconde, est refusé. |
| 3 | Non | DomainError | Le refus attendu du scénario initial est retrouvé. |
| 1 | Oui | DomainError | Une durée courte ne rend pas le premier geste facultatif. |

**Erik** — Si je résume, j’avais d’abord retenu « deux minutes ». Le code fait en réalité trois contrôles. La durée doit être fournie, elle doit être supérieure à zéro et au maximum égale à deux, et la première étape doit être obligatoire.

**ChatGPT** — Oui. La ligne à zéro explique aussi pourquoi on lit deux noms d’erreurs. La première barrière contrôle la forme et les valeurs d’un objet. La seconde examine si cet objet convient à la place qu’il occupe dans une habitude. Cette distinction permet d’indiquer à la personne chargée du développement où rechercher un comportement inattendu.

**Exercice reproductible dans l’environnement Python du projet** — Le code ci-dessous reprend les huit entrées vérifiées. Il ne crée ni profil ni écriture en base.

```python
from pydantic import ValidationError
from app.backend.errors import DomainError
from app.backend.models import StepInput
from app.backend.structure_controller import validate_steps

cas = [(None, False), (0, False), (0.5, False), (1, False),
       (2, False), (2.01, False), (3, False), (1, True)]

for duree, facultative in cas:
    try:
        geste = StepInput(label="Lire", duration_minutes=duree,
                          optional=facultative)
        validate_steps("build", None, [geste])
    except (ValidationError, DomainError) as erreur:
        print(duree, facultative, type(erreur).__name__)
    else:
        print(duree, facultative, "Accepté")
```

<a id="couverture"></a>

### 56.6 — Remonter d’un besoin à une preuve

**Erik** — Puis-je maintenant mettre une coche verte devant toutes les User Stories ?

**ChatGPT** — Avant de le faire, lis la dernière colonne. Un même test contribue à plusieurs besoins. Inversement, les vérifications d’une fonction peuvent être insuffisantes pour une exigence complète. Le tableau est une correspondance proposée pour cette relecture, sans calcul de pourcentage de couverture du code.

| US | Besoin | Scénarios liés | Limite à retenir |
| --- | --- | --- | --- |
| 01 | Créer et retrouver une identité | [V01](#v01), [V02](#v02), [V19](#v19), [V22](#v22), [V27](#v27) | L’isolation entre profils de test ne constitue pas un système complet de comptes. |
| 02 | Associer un objectif à une identité | [V01](#v01), [V03](#v03), [V12](#v12), [V17](#v17), [V19](#v19), [V22](#v22), [V24](#v24) | Les conséquences d’un transfert d’objectif entre plusieurs identités demandent aussi une observation à l’écran. |
| 03 | Créer une habitude liée à un objectif | [V03](#v03), [V04](#v04), [V12](#v12), [V19](#v19), [V22](#v22), [V23](#v23), [V24](#v24), [V26](#v26) | Une configuration techniquement valide peut rester difficile à comprendre. |
| 04 | Définir un premier geste court | [V02](#v02), [V04](#v04), [V07](#v07), [V23](#v23), [V26](#v26) | La durée proposée est contrôlée, sans observation ni chronométrage du geste réel. |
| 05 | Choisir des jours et une fréquence | [V04](#v04), [V05](#v05), [V06](#v06), [V14](#v14), [V15](#v15), [V20](#v20) | Les fuseaux, les changements d’heure et les rythmes possibles ne sont pas tous couverts. |
| 06 | Activer et désactiver un rappel | [V14](#v14), [V21](#v21) | Le réglage est testé. La diffusion effective reste à réaliser. |
| 07 | Déclarer une action datée | [V07](#v07), [V08](#v08), [V09](#v09), [V10](#v10), [V11](#v11), [V13](#v13), [V15](#v15), [V20](#v20), [V22](#v22), [V25](#v25), [V26](#v26) | Les dates et statuts sont vérifiés sur des cas choisis. La réalisation reste déclarative. |
| 08 | Consulter les actions par date | [V04](#v04), [V06](#v06), [V11](#v11), [V20](#v20) | Les résultats et les pages sont contrôlés, pas l’interprétation du calendrier par un débutant. |
| 09 | Consulter un solde et un niveau | [V07](#v07), [V08](#v08), [V10](#v10), [V11](#v11), [V12](#v12), [V16](#v16), [V17](#v17), [V18](#v18), [V20](#v20), [V22](#v22), [V26](#v26) | La cohérence de plusieurs gains et corrections est vérifiée. L’effet sur la motivation reste à étudier. |
| 10 | Comprendre les liens dans l’arbre | [V03](#v03), [V12](#v12), [V13](#v13), [V17](#v17), [V21](#v21), [V24](#v24) | La relation est vérifiée, mais la lisibilité de l’arbre demande un essai d’usage. |
| 11 | Archiver puis restaurer | [V13](#v13), [V16](#v16), [V21](#v21) | L’effet d’archives est testé sur plusieurs scénarios, sans procédure d’effacement d’un compte. |
| 12 | Consulter et saisir sans Internet | Non couvert de bout en bout | Aucune démonstration complète de saisie autonome dans le navigateur sans serveur. |
| 13 | Transmettre sans créer de doublon | [V08](#v08), [V10](#v10), [V17](#v17), [V20](#v20), [V26](#v26) | Le rejeu est testé côté serveur. La conservation et l’envoi autonomes par un client hors ligne restent à réaliser. |
| 14 | Suivre un comportement à réduire | [V02](#v02), [V10](#v10), [V18](#v18) | Le traitement des résultats est vérifié dans certains cas. La distinction entre les réponses reste à évaluer avec des personnes. |

**Erik** — Pour US-12, je vois pourquoi je ne peux pas simplement présenter V20. La requête arrive au serveur dans le test. La question de l’histoire est justement de savoir ce qui se passe quand il est inaccessible.

**ChatGPT** — Tu peux montrer cette différence au professeur en partant du scénario du train. V20 vérifie ce que le serveur fait lorsqu’il reçoit le même message. Pour couvrir la première moitié de l’histoire, il faudrait couper l’accès au serveur, créer la saisie sur l’appareil, fermer puis rouvrir le client sans réseau et retrouver cette saisie en attente. L’étape de transmission ne pourrait venir qu’ensuite.

### 56.7 — Si un test devient rouge demain

**Erik** — J’ai besoin d’un exemple où tu me laisses chercher au lieu de me donner immédiatement la correction.

**ChatGPT** — Imaginons une future modification. Le test V20 signale que le solde est de vingt alors que dix étaient attendus. Ce défaut est fictif. Il n’a pas été observé lors de l’exécution de cette édition. Quelle est ta première question ?

**Erik** — Je regarde si j’ai envoyé deux fois la même référence ou si j’ai fabriqué une nouvelle demande à chaque fois. Si les références diffèrent, peut-être que mon essai ne reproduit pas le cas que je veux vérifier.

**ChatGPT** — Très bien. Supposons que la référence et le contenu soient identiques. Quelle donnée demandes-tu ensuite ?

**Erik** — Le nombre de mouvements dans le registre. S’il y en a deux de dix, la répétition semble avoir créé un deuxième gain. S’il y en a un seul de dix, il faut plutôt regarder comment le total affiché a été obtenu.

**ChatGPT** — Et si le registre contient un mouvement de vingt ?

**Erik** — Je regarde le calcul du premier gain et les étapes transmises. Si le premier enregistrement vaut déjà vingt, chercher seulement du côté du double clic serait une mauvaise piste.

| Observation dans ce scénario hypothétique | Première vérification utile | Contrôle associé |
|---|---|---|
| Deux messages portent deux références différentes. | Lire le formulaire avant et après le premier envoi. | Revoir la construction de la demande et V22. |
| Même référence, deux lignes de gain. | Examiner la vérification de la confirmation antérieure. | V08 et V20. |
| Une seule ligne avec une valeur trop haute. | Comparer les étapes, leur difficulté et le montant déjà crédité. | V07. |
| Une ligne correcte, total global trop grand. | Comparer la portée du calcul et les projections. | V12 et V20. |
| Tout fonctionne avant le redémarrage, puis la réponse se dédouble. | Vérifier les informations conservées en base. | V26. |

**ChatGPT** — Voilà une façon de travailler avec l’IA sur une anomalie. Tu fournis le résultat attendu, le résultat observé, les actions nécessaires pour reproduire et ce que tu as déjà éliminé. Tu peux demander deux hypothèses distinctes et un contrôle pour les départager. Une fois la cause établie, tu compares le même scénario avant et après la modification, puis tu relances les autres contrôles susceptibles d’être touchés.

<a id="labo"></a>

### 56.7 bis — Un test aurait-il repéré mon erreur ?

**Erik** — Quand tu me dis que les vingt-sept tests passent, je pense à un questionnaire où tout le monde obtiendrait la bonne réponse. Comment savoir si une question permet vraiment de repérer une confusion ?

**ChatGPT** — On peut introduire volontairement une erreur dont on connaît l’effet. Si je remplace « deux minutes » par « trois minutes », quel scénario devrait protester ? Écris ta prédiction avant de regarder le résultat. C’est le principe du test par mutation. Une mutation est ici une petite modification volontaire du programme.

**Erik** — Et si le test réussit malgré le changement ?

**ChatGPT** — Lis d’abord ce qu’il vérifie. Il peut très bien contrôler le nombre de points sans examiner le libellé de la réussite. On va rencontrer ce cas dès la deuxième expérience.

**Protocole du 18 décembre 2026** — Les onze modifications ci-dessous ont été introduites pour cette édition dans des copies temporaires du prototype. Elles ne décrivent pas des erreurs commises pendant le développement. Pour chaque comparaison, le même test a été exécuté avec Python 3.12.16 et `unittest` sur la copie modifiée puis après restauration du fragment livré. Les numéros de ligne désignent les fichiers de cette version. Les messages sont limités à la dernière ligne utile. Les fiches V donnent le contexte des tests.

| Expérience | Contrôles concernés |
|---|---|
| [L01 · La règle des trois minutes que personne n’a demandée](#l01) | [V02](#v02) |
| [L02 · Deux tests verts pour un statut pourtant incorrect](#l02) | [V04](#v04), [V06](#v06), [V07](#v07) |
| [L03 · La réponse vide qui ne double pourtant aucun point](#l03) | [V08](#v08) |
| [L04 · Une réussite tardive qui ne rembourse plus la perte](#l04) | [V10](#v10) |
| [L05 · Le prochain seuil saute un niveau](#l05) | [V11](#v11) |
| [L06 · Vingt points justes, trois soldes injustes](#l06) | [V12](#v12) |
| [L07 · Une confirmation devenue dangereusement facile](#l07) | [V13](#v13) |
| [L08 · Le rappel est bien éteint, mais l’heure a disparu](#l08) | [V14](#v14) |
| [L09 · Le solde finit à zéro avec les deux règles](#l09) | [V18](#v18) |
| [L10 · Une heure valide qui ne correspond pas au choix prévu](#l10) | [V21](#v21) |
| [L11 · Deux chemins vers la même erreur de lien](#l11) | [V22](#v22) |

<a id="l01"></a>

#### L01 · La règle des trois minutes que personne n’a demandée

**Erik** — Si j’augmentais la limite de deux à trois minutes, ce serait juste un peu plus permissif. Comment montrer qu’il s’agit d’un changement du contrat avec la personne ?

**ChatGPT** — Nous avons modifié la limite dans une copie et lancé V02. Le scénario présente notamment un geste de trois minutes qui doit être refusé. La demande devient recevable. Le test signale qu’il attendait une erreur de domaine et qu’elle ne s’est pas produite.

**Erik** — Donc la phrase « DomainError not raised » se lit à l’envers de mon premier réflexe. Le problème est justement qu’aucune erreur n’a été annoncée.

**ChatGPT** — Oui. Pour réparer, on rétablit la limite supérieure à deux. On conserve une comparaison stricte, car une durée exactement égale à deux est autorisée. Une correction de la forme « supérieur ou égal à deux » créerait une seconde faute. Les essais de la section 56.5 permettent de distinguer ces deux possibilités.

**Vérification** · `app/backend/structure_controller.py`, ligne 142

- Fragment livré et rétabli après l’essai → `duration_minutes > 2`
- Modification temporaire → `duration_minutes > 3`

| Test | Sur la copie modifiée | Après restauration |
|---|---|---|
| [V02](#v02) | `AssertionError: DomainError not raised` | OK |

[Retour aux expériences](#labo)

<a id="l02"></a>

#### L02 · Deux tests verts pour un statut pourtant incorrect

**Erik** — Je vois deux résultats verts et un rouge pour la même ligne modifiée. Si je votais à la majorité, je garderais la modification.

**ChatGPT** — Reprenons ce que chaque scénario demande. V04 regarde notamment si les anciennes consignes restent lisibles après une modification. V06 cherche deux dates dans le planning après une absence. Nous avons remplacé la réponse « réussite minimale » par « terminé ». Les deux scénarios peuvent continuer à retrouver leurs anciennes consignes et leurs dates, même si ce statut est faux.

**Erik** — V07, lui, retire la deuxième étape après une réussite complète. Il a besoin de constater que le premier geste reste acquis sans que la séance soit encore présentée comme terminée.

**ChatGPT** — Exact. Dans cette copie, le calcul du crédit et le texte du statut peuvent diverger. La comparaison de V07 signale `completed` là où `minimum_success` était attendu. Les deux autres résultats verts ne contredisent pas ce constat. Les scénarios posent des questions différentes.

**Erik** — J’aurais pu écrire seulement « les tests ont été lancés » et passer à côté du problème en lançant ceux qui m’arrangeaient.

**ChatGPT** — C’est pourquoi il faut garder les noms des scénarios exécutés. Pour corriger le défaut, on rend à la branche du premier geste son statut spécifique. On ne remplace pas l’attente de V07 par « terminé » pour le faire passer. Après restauration, les trois scénarios réussissent. Ce cas justifie une conclusion limitée à ces trois essais ciblés.

**Vérification** · `app/backend/activity_controller.py`, ligne 58

- Fragment livré et rétabli après l’essai → `return "minimum_success"`
- Modification temporaire → `return "completed"`

| Test | Sur la copie modifiée | Après restauration |
|---|---|---|
| [V04](#v04) | **Réussi malgré le défaut** | OK |
| [V06](#v06) | **Réussi malgré le défaut** | OK |
| [V07](#v07) | `AssertionError: 'completed' != 'minimum_success'` | OK |

[Retour aux expériences](#labo)

<a id="l03"></a>

#### L03 · La réponse vide qui ne double pourtant aucun point

**Erik** — J’avais résumé le problème des doubles clics en écrivant « si on reçoit le même message, on ne fait rien ». Est-ce insuffisant ?

**ChatGPT** — Si le serveur a déjà compté la réponse, il peut éviter un nouveau crédit. Mais que voit la personne dont le premier accusé de réception s’est perdu ? Pour examiner cette différence, nous avons fait renvoyer un objet vide au lieu de la confirmation mémorisée.

**Erik** — L’application ne gagne peut-être aucun point supplémentaire, mais la personne ne sait toujours pas si la lecture a été enregistrée.

**ChatGPT** — Le contrôle V08 compare la réponse de retour à la première. Il constate que l’objet vide ne contient pas les informations de la confirmation. Le scénario s’arrête à ce désaccord. On ne prétend donc pas que ses assertions suivantes ont été exécutées sur la copie fautive.

**Erik** — Je reformule la règle. Si le message et sa référence sont identiques, le serveur doit retrouver le résultat déjà enregistré et le rendre à la personne sans produire un nouveau gain.

**ChatGPT** — Oui. La correction rétablit le retour de la confirmation précédente. Cela explique pourquoi la version normale vérifie à la fois le nombre de mouvements et le contenu retourné.

**Vérification** · `app/backend/activity_controller.py`, ligne 286

- Fragment livré et rétabli après l’essai → `return previous.result`
- Modification temporaire → `return {}`

| Test | Sur la copie modifiée | Après restauration |
|---|---|---|
| [V08](#v08) | `AssertionError: {} != {…} (extrait abrégé)` | OK |

[Retour aux expériences](#labo)

<a id="l04"></a>

#### L04 · Une réussite tardive qui ne rembourse plus la perte

**Erik** — Je voudrais comprendre ce qu’on a réellement cassé dans cet exemple. Est-ce qu’on a modifié la valeur d’une réussite complète ?

**ChatGPT** — Non. On a conservé la récompense et remplacé le montant du remboursement par zéro. La fonction de registre ignore les mouvements nuls. La perte antérieure n’est donc plus compensée. V10 signale cinq dans la confirmation là où dix étaient attendus.

**Erik** — J’aurais cherché tout de suite la ligne qui indique combien vaut une réussite. Pourquoi le montant confirmé peut-il changer si la valeur de base n’a pas bougé ?

**ChatGPT** — Le résultat associé à la séance tient compte des mouvements du dossier. Dans le scénario normal, le journal contient +5, −5, +5 et +10. Le troisième mouvement annule une perte. Si on le retire sur le papier, le profil aboutit à dix au lieu de quinze. L’exécution fautive s’interrompt à la comparaison de la confirmation. Le solde que nous venons de calculer est une déduction sur papier.

**Erik** — Donc un résultat de cinq peut venir de deux causes très différentes. Soit on a accordé un résultat partiel, soit on a gardé une ancienne perte.

**ChatGPT** — Pour les départager, regarde le motif et la date de chaque mouvement. La correction rétablit l’opposé de la perte réellement inscrite. Elle évite aussi de rendre cinq points quand seuls deux avaient été retirés.

**Vérification** · `app/backend/progression_controller.py`, ligne 159

- Fragment livré et rétabli après l’essai → `amount=-penalty.effective`
- Modification temporaire → `amount=0`

| Test | Sur la copie modifiée | Après restauration |
|---|---|---|
| [V10](#v10) | `AssertionError: 5 != 10` | OK |

[Retour aux expériences](#labo)

<a id="l05"></a>

#### L05 · Le prochain seuil saute un niveau

**Erik** — Je sais qu’on calcule toujours le niveau suivant. J’aurais donc ajouté un à la variable du niveau avant de la multiplier par elle-même.

**ChatGPT** — C’est précisément le changement introduit dans la copie. Pour une habitude au niveau un, la formule livrée renvoie cinquante. La variante calcule cinquante fois deux au carré et affiche deux cents. V11 signale l’écart.

**Erik** — Mais la formule du document de conception dit bien que le seuil d’un niveau n vaut cinquante fois n moins un au carré. Où est passé le moins un ?

**ChatGPT** — On cherche le seuil du niveau suivant. Si ton niveau actuel est n, le suivant est n + 1. Dans la formule du seuil, on retire ensuite un à cette quantité. Il reste n. Le programme fait déjà cette simplification. Ajouter de nouveau un revient à sauter un niveau.

**Erik** — J’utiliserai désormais le premier niveau comme contrôle mental. Une formule qui me demande deux cents points dès le départ ne correspond pas au tableau que nous avons défini.

**ChatGPT** — C’est un exemple où le calcul sur papier permet de corriger du code sans commencer par apprendre toute la syntaxe du langage.

**Vérification** · `app/backend/progression_controller.py`, ligne 39

- Fragment livré et rétabli après l’essai → `next_threshold=coefficient * level ** 2`
- Modification temporaire → `next_threshold=coefficient * (level + 1) ** 2`

| Test | Sur la copie modifiée | Après restauration |
|---|---|---|
| [V11](#v11) | `AssertionError: 200 != 50` | OK |

[Retour aux expériences](#labo)

<a id="l06"></a>

#### L06 · Vingt points justes, trois soldes injustes

**Erik** — On avait vu que la somme pouvait rester juste malgré une répartition incorrecte. Est-ce ce qui s’est produit ici ?

**ChatGPT** — Nous avons demandé à la fonction de repartir sans tenir compte de la dernière identité ayant reçu le point supplémentaire. Pour deux séances de dix points, elle a produit les parts triées six, six et huit. L’attente était six, sept et sept.

**Erik** — Je peux refaire les deux séances. La première donne quatre, trois et trois. Si je recommence au même endroit, je donne encore quatre, trois et trois. Après addition, j’obtiens huit, six et six.

**ChatGPT** — C’est le résultat expérimental. Dans la version livrée, on lit la dernière identité bénéficiaire et on cherche la suivante. Sur deux tours et un groupe stable, deux bénéficiaires différents reçoivent le surplus.

**Erik** — Le tri de la liste de résultats me fait perdre le nom des identités. Il me suffit ici pour repérer que la même a reçu les deux restes.

**ChatGPT** — Oui. Il faudrait une autre vérification pour affirmer que le prochain bénéficiaire est bien celui attendu après une modification du groupe ou un redémarrage entre deux séances. On ne généralise pas ce résultat au-delà des conditions examinées.

**Vérification** · `app/backend/progression_controller.py`, ligne 66

- Fragment livré et rétabli après l’essai → `last = ctx.records.allocation.last_identity`
- Modification temporaire → `last = None`

| Test | Sur la copie modifiée | Après restauration |
|---|---|---|
| [V12](#v12) | `AssertionError: Lists differ: [6, 6, 8] != [6, 7, 7]` | OK |

[Retour aux expériences](#labo)

<a id="l07"></a>

#### L07 · Une confirmation devenue dangereusement facile

**Erik** — Dans la première version de la discussion, je voulais éviter de fatiguer la personne avec des questions répétées. Ici, on fait échouer le test parce que le logiciel ne demande plus une nouvelle confirmation.

**ChatGPT** — L’aperçu antérieur montrait une conséquence précise. Entre-temps, un autre lien a modifié cette conséquence. Nous avons désactivé sur copie la condition qui compare l’ensemble prévu à celui qui résulte désormais de l’archivage. La demande ancienne a pu franchir l’étape qui devait signaler le conflit.

**Erik** — C’est comme accepter un devis dont le contenu change avant la signature. Je peux accepter l’ancien sans accepter le nouveau.

**ChatGPT** — La comparaison n’a pas pour objectif de demander deux fois la même chose. Si les conséquences n’ont pas changé, l’accord reste utilisable. Si elles ont changé, il faut montrer à nouveau ce que la personne va faire. V13 attend précisément ce refus.

**Erik** — La correction remet en service la comparaison des ensembles. Je ne demande pas une confirmation supplémentaire à chaque clic.

**Vérification** · `app/backend/lifecycle_controller.py`, ligne 77

- Fragment livré et rétabli après l’essai → `if expected is not None and set`
- Modification temporaire → `if False and expected is not None and set`

| Test | Sur la copie modifiée | Après restauration |
|---|---|---|
| [V13](#v13) | `AssertionError: DomainError not raised` | OK |

[Retour aux expériences](#labo)

<a id="l08"></a>

#### L08 · Le rappel est bien éteint, mais l’heure a disparu

**Erik** — En désactivant le rappel, je pense à l’action présente. Pourquoi la fiche conserve-t-elle une valeur dont je ne veux plus aujourd’hui ?

**ChatGPT** — Parce qu’en disant « je ne veux plus être averti », tu n’as pas nécessairement dit « oublie l’heure que j’avais choisie ». La variante remplace la recherche de la préférence antérieure par une valeur absente lorsque le nouveau message ne précise pas d’heure.

**Erik** — Le bouton est dans la bonne position, donc quelqu’un qui regarde seulement la page pourrait ne rien remarquer.

**ChatGPT** — V14 vérifie aussi la valeur conservée. Le scénario attend 18 h et retrouve une valeur vide. La restauration redonne la priorité à l’heure déjà enregistrée lorsqu’aucune nouvelle heure n’est envoyée.

**Erik** — J’ai besoin de distinguer trois intentions. Garder l’heure précédente, fournir une heure de remplacement et désactiver l’avis.

**ChatGPT** — C’est un bon réflexe pour tout formulaire de modification. Une donnée absente de la demande ne signifie pas automatiquement que l’on veut effacer cette donnée.

**Vérification** · `app/backend/reminder_controller.py`, ligne 27

- Fragment livré et rétabli après l’essai → `else previous.time if previous else None`
- Modification temporaire → `else None`

| Test | Sur la copie modifiée | Après restauration |
|---|---|---|
| [V14](#v14) | `AssertionError: None != datetime.time(18, 0)` | OK |

[Retour aux expériences](#labo)

<a id="l09"></a>

#### L09 · Le solde finit à zéro avec les deux règles

**Erik** — J’ai changé la perte de moitié en perte complète. J’aurais dû voir une différence de solde. Pourquoi le dossier peut-il encore se terminer à zéro ?

**ChatGPT** — Ce scénario laisse deux points disponibles. Dans la règle initiale, la perte théorique vaut cinq. Dans la copie erronée, elle vaut dix. Comme on ne peut retirer que les deux points disponibles, les deux calculs donnent une perte effective de deux.

**Erik** — Donc si mon test disait simplement « le solde ne devient pas négatif », cette erreur pourrait passer inaperçue.

**ChatGPT** — Exactement. V18 compare aussi la valeur théorique, la perte réelle et le motif du plafonnement. La différence apparaît dans le premier élément de la comparaison. Le contrôle a conservé les deux valeurs que tu aurais pu confondre en regardant uniquement l’écran.

**Erik** — Je peux expliquer pourquoi le registre est plus précis que le seul compteur. Il permet de distinguer une formule incorrecte d’une formule correcte dont l’effet a été limité par le solde.

**ChatGPT** — Pour corriger l’essai, on remet le calcul de la moitié de la récompense de référence et on conserve la protection du solde. Les deux règles interviennent à des endroits différents.

**Vérification** · `app/backend/activity_controller.py`, ligne 112

- Fragment livré et rétabli après l’essai → `amount=-(scale.first_step // 2)`
- Modification temporaire → `amount=-scale.first_step`

| Test | Sur la copie modifiée | Après restauration |
|---|---|---|
| [V18](#v18) | `AssertionError: Lists differ: [(-10, -2, 'insufficient_balance')] != [(-5, -2, 'insufficient_balance')]` | OK |

[Retour aux expériences](#labo)

<a id="l10"></a>

#### L10 · Une heure valide qui ne correspond pas au choix prévu

**Erik** — Si je vois 8 h au lieu de 20 h, je risque de croire que l’application confond le matin et le soir ou qu’il y a un décalage entre Nancy et Mexico.

**ChatGPT** — Plusieurs explications peuvent produire une différence d’horaire. Ici, nous connaissons celle que nous avons introduite. Le réglage de repli a été remplacé par huit heures. Le message envoyé par le scénario ne fournit pas d’heure explicite. Le serveur doit donc choisir la valeur prévue pour ce cas.

**Erik** — Huit heures est une valeur parfaitement utilisable. Le programme n’a aucune raison de la rejeter si on regarde seulement son format.

**ChatGPT** — Oui. Le test V21 attend précisément `20:00:00` et obtient `08:00:00`. Cette comparaison vérifie un choix fonctionnel. Pour comprendre un incident réel qui afficherait la même différence, il faudrait encore contrôler ce que la personne a transmis, la préférence précédente, la configuration du planning et l’heure de repli.

**Erik** — Je commence à voir le piège du diagnostic automatique. Même si la différence ressemble à un problème de fuseau, elle peut venir d’une seule valeur de configuration.

**Vérification** · `app/backend/reminder_controller.py`, ligne 29

- Fragment livré et rétabli après l’essai → `else time(20)`
- Modification temporaire → `else time(8)`

| Test | Sur la copie modifiée | Après restauration |
|---|---|---|
| [V21](#v21) | `AssertionError: '08:00:00' != '20:00:00'` | OK |

[Retour aux expériences](#labo)

<a id="l11"></a>

#### L11 · Deux chemins vers la même erreur de lien

**Erik** — Cette erreur de route ressemble exactement à celle que nous avions retrouvée dans la transcription. Est-ce qu’on vient simplement de refaire le même essai ?

**ChatGPT** — Nous avons volontairement changé un autre fichier. Lors de la reproduction R4, le problème concernait le lien de retour de la page de confirmation. Ici, nous retirons l’information indiquant l’action d’archivage dans le lien de départ de la fiche de l’habitude.

**Erik** — Donc, dans un cas, je n’arrive pas à préparer la fiche qui sert à sortir de la confirmation. Dans l’autre, la page qui doit m’y conduire ne peut déjà plus préparer son lien.

**ChatGPT** — Les deux demandes tentent de former une adresse appelée `archive_confirmation` avec seulement `habit_id`. L’erreur finale porte donc le même nom. Pour les départager, il faut retrouver le modèle où l’appel a été fait. Dans la première situation, le bon choix était de viser une autre destination. Dans la seconde, la destination est correcte et l’action manque réellement.

**Erik** — Si je donne à ChatGPT uniquement la dernière ligne, il pourrait me faire appliquer la correction du premier cas au deuxième.

**ChatGPT** — Transmets aussi le nom du fichier, la ligne du modèle concerné, l’action que tu voulais effectuer et le résultat attendu. Le même texte d’erreur peut être compatible avec deux corrections différentes. La restauration du paramètre retiré dans la fiche d’habitude rétablit ici le succès de V22.

**Vérification** · `app/habit_structure/templates/habit.html`, ligne 20

- Fragment livré et rétabli après l’essai → `, action='archive'`
- Modification temporaire → *Paramètre retiré*

| Test | Sur la copie modifiée | Après restauration |
|---|---|---|
| [V22](#v22) | `starlette.routing.NoMatchFound: No route exists for name "archive_confirmation" and params "habit_id".` | OK |

[Retour aux expériences](#labo)

#### Qu’est-ce que je peux défendre à l’oral ?

**Erik** — J’ai onze erreurs introduites et treize comparaisons. Si j’additionne les lignes des tableaux aux vingt-sept tests, j’obtiens un total plus grand. Est-ce que j’ai créé de nouveaux tests ?

**ChatGPT** — Tu as réutilisé les mêmes tests dans d’autres conditions. Dix modifications ont chacune fait l’objet d’une comparaison. Pour la onzième, celle du statut en L02, nous avons comparé trois scénarios. Cela donne treize paires d’exécutions. Onze exécutions ont signalé le défaut et deux sont restées vertes. Après restauration, les treize ont réussi. Chacune des onze modifications a été détectée par au moins un des contrôles choisis.

**Erik** — Je peux donc dire que les onze modifications choisies ont été repérées. Pour une erreur que je n’aurais pas imaginée, je ne connais pas le résultat.

**ChatGPT** — Exactement. Le choix des modifications a été guidé par les règles déjà couvertes. Il serait trompeur d’en déduire un pourcentage général de fiabilité. Pour le dossier, garde les vingt-sept tests de référence, les quatre reproductions d’incidents et ces onze expériences dans trois catégories distinctes.

**Erik** — La prochaine fois, au lieu de demander à l’IA de « corriger les points », je commencerai par écrire ce que j’ai fait, ce que je devrais voir et ce qui me surprend. Avec l’exemple de la pénalité, si je ne donne que le solde final, je cache précisément l’information dont elle a besoin.

**Exemple de demande préparé après l’expérience L09**

> Je commence avec 2 XP. La première étape vaut 10 XP et la pénalité prévue est de 50 %. Après un échec, mon solde affiche zéro, comme prévu. Pourtant, l’historique indique une perte demandée de 10 XP et une perte appliquée de 2 XP. Peux-tu m’aider à distinguer le calcul de la pénalité et la limite qui empêche le solde de devenir négatif ? Avant de proposer du code, donne-moi un deuxième solde de départ qui permettrait de départager ces explications.

**ChatGPT** — Reprends la même action avec 12 XP disponibles. Si la pénalité demandée est de 5, il reste 7. Si elle est de 10, il reste 2. Dans les deux cas, le solde est suffisant pour appliquer toute la perte. Tu as maintenant un moyen de voir le problème directement à l’écran. C’est une prédiction à vérifier lors d’un prochain essai.

**Erik** — Je vois aussi ce que cette expérience ne me dit pas. Même avec un calcul correct, la personne qui regarde l’écran peut ne pas comprendre pourquoi elle a perdu deux points. C’est une question que je dois lui poser en la laissant utiliser l’application.

[Retour au parcours des corrections](#incidents)

<a id="usage"></a>

### 56.8 — Préparer une validation avec une personne qui découvre le logiciel

**Erik** — Dans les vingt-sept tests, j’ai appris que le résultat est cohérent. Je ne sais toujours pas si quelqu’un qui n’a jamais vu Habitudes va comprendre quoi faire. Comment commencer sans lui donner la réponse ?

**ChatGPT** — Choisis des tâches formulées avec un objectif concret. Garde pour toi le nom des boutons et le trajet prévu. Explique que c’est l’interface qui est évaluée et que la personne peut s’arrêter à tout moment. Utilise des données fictives. Les exercices qui suivent sont proposés pour une future séance, sans prétendre qu’elle a déjà eu lieu.

| Consigne donnée à la personne | Ce que j’observe | Relance après l’essai |
|---|---|---|
| « Vous aimeriez lire en français les lundis et jeudis. Préparez votre première semaine. » | Où elle cherche le point de départ, comment elle comprend identité et objectif, si elle retrouve les deux jours. | « Que pensez-vous devoir faire jeudi ? » |
| « Vous avez seulement ouvert le livre. Gardez une trace de ce que vous avez fait. » | Si elle trouve la première étape et si elle pense devoir cocher toutes les autres. | « Comment expliquez-vous le résultat affiché ? » |
| « Vous remarquez que vous avez coché une étape de trop. Corrigez la journée. » | Si elle retrouve la séance et explique le changement du total. | « D’où vient la différence de points ? » |
| « Pendant les vacances, cette activité doit disparaître de votre liste active sans perdre votre historique. » | Si elle distingue suppression, retrait de lien et archivage. | « Qu’espérez-vous retrouver à votre retour ? » |
| « Vous avez moins utilisé votre téléphone que prévu, mais vous l’avez utilisé. Indiquez votre résultat. » | Si elle sait exprimer une amélioration partielle sans choisir l’évitement complet. | « Quelle différence faites-vous entre ce résultat et une journée sans réponse ? » |

**Erik** — Qu’est-ce que je devrais noter pour ne pas mélanger observation et interprétation ?

**ChatGPT** — Écris séparément la tâche, la première action observable, la dernière page atteinte, l’aide que tu as donnée, l’explication de la personne et ton interprétation. Tu peux utiliser « terminé sans aide », « terminé avec aide », « interrompu » ou « résultat différent de l’objectif ». Pour toute tâche impossible dans la version actuelle, note « fonctionnalité indisponible » afin de ne pas attribuer une limite technique à la personne.

**Erik** — Et pour l’accessibilité ?

**ChatGPT** — Prépare une deuxième série de contrôles. Essaie de parcourir les champs avec la touche de tabulation, repère où est le curseur, vérifie si chaque choix reste compréhensible sans distinguer les couleurs et regarde si le message d’erreur indique le champ à corriger. Une page qui renvoie HTTP 200 ne valide aucun de ces points à elle seule. Ces vérifications restent à mener dans un navigateur adapté.

#### Synthèse des quatre étapes avant la soutenance

**Erik** — J’aimerais pouvoir relier tout le dossier en moins d’une minute si le professeur m’interrompt.

**ChatGPT** — Pars de ce que la personne veut faire. Tu peux enchaîner ainsi.

**Erik** — Je voulais qu’un premier effort reste visible, même lorsque la séance demeure incomplète. Pendant l’analyse, j’ai distingué l’absence de réponse, le refus et la réalisation d’une partie de l’action. Pendant la conception, j’ai séparé l’habitude, la séance prévue, les étapes et les points. Pour comprendre le développement, j’ai suivi une saisie depuis la page jusqu’à la fonction qui calcule sa conséquence. Enfin, j’ai examiné les tests où une correction ramène quatorze points à dix et où une deuxième tentative ne crée pas un nouveau gain. Cela vérifie le comportement du programme. La question de savoir si ce fonctionnement aide réellement une personne à garder son habitude nécessite encore une étude d’usage.

<a id="fin"></a>

## XV · Expliquer et conserver le travail · 13 décembre

### 57 — Comment présenter le fonctionnement à quelqu’un qui débute ?

*Conversation 6, lignes 13040 à 14697.*

**Erik** — J’aimerais pouvoir expliquer l’application à quelqu’un qui connaît Python et les bases de données, mais qui n’a jamais utilisé une API. Par quoi commencer ?

**ChatGPT** — Montre-lui le bouton qui permet de confirmer sa lecture. Demande-lui ce qu’il s’attend à retrouver demain. Il te dira probablement « la date, ce que j’ai fait et mes points ». Tu peux ensuite expliquer le trajet de ces informations.

**Erik** — Je clique. Que se passe-t-il en premier ?

**ChatGPT** — Le navigateur envoie la saisie au serveur. FastAPI reconnaît la route concernée. Le contrôleur vérifie que les étapes appartiennent bien à cette séance et calcule les conséquences. Le dépôt de données enregistre le résultat dans PostgreSQL. La page suivante peut maintenant afficher le progrès.

**Erik** — Comment présenter l’API sans entrer dans les détails du code ?

**ChatGPT** — Imagine que tu veuilles consulter le même résultat depuis une application mobile. Elle n’a pas besoin de recevoir toute la page HTML du navigateur. Elle peut demander des données structurées au serveur. L’API définit la forme de cette demande, les réponses possibles et les erreurs prévues.

**Erik** — Et comment expliquer l’intérêt des tests en une phrase ?

**ChatGPT** — Prends ton exemple de connexion interrompue. Après chaque modification du programme, un test peut vérifier que renvoyer la même lecture ne rapporte toujours qu’une seule récompense. C’est le type d’explication présenté dans le guide pédagogique `GUIA_CONCEPTOS_PROGRAMACION.md`.

#### Ma première démonstration, avec mes propres mots

**Erik** — Je vais essayer de tout expliquer sans regarder la liste des technologies. Si je dis quelque chose de trop vague, interromps-moi.

**ChatGPT** — Je joue le rôle d’une personne qui découvre le projet. Je te demande pourquoi je devrais commencer par une identité alors que je sais déjà que je veux lire.

**Erik** — Parce que je voulais garder visible le lien entre le geste et la personne que j’aimerais devenir. Dans mon exemple, j’aimerais être quelqu’un qui lit régulièrement en français. Terminer un livre donne un objectif concret. Ce soir, ouvrir le livre est déjà une action que je peux essayer.

**ChatGPT** — Et si je n’ai que trente secondes ?

**Erik** — Je peux choisir un geste inférieur à deux minutes. Le logiciel n’a pas besoin de me regarder pendant deux minutes. Il me laisse déclarer le geste que j’ai fait.

**ChatGPT** — Comment sais-tu que la personne a vraiment ouvert le livre ?

**Erik** — Je ne peux pas le savoir. Je sais seulement ce qu’elle a indiqué et à quel moment elle l’a signalé. C’est une limite importante de la mesure. L’application repose sur la déclaration de la personne.

**ChatGPT** — Pourquoi faudrait-il alors garder une date de saisie différente de la date de lecture ?

**Erik** — Si j’ai lu hier et que je remplis la fiche aujourd’hui, je veux retrouver hier dans mon histoire de lecture. En même temps, le programme a besoin de savoir quand je lui ai donné l’information pour appliquer les délais.

**ChatGPT** — Je viens de voir une page qui affiche dix points. Que peux-tu me montrer d’autre que ce nombre ?

**Erik** — Je peux revenir au calendrier et retrouver la séance qui l’explique. Je peux ensuite ouvrir les tests qui vérifient que le même message ne me récompense pas deux fois. Il faudrait une autre étude pour affirmer que ces dix points me motivent vraiment.

**ChatGPT** — Dernière question. Qu’as-tu pris en charge personnellement ?

**Erik** — J’ai travaillé sur le problème de départ, les besoins, les choix de conception et la manière de les réunir dans un dossier compréhensible. Mon collègue a conduit le développement et les tests avec Codex. Pour consolider le projet, j’ai besoin de relier mes choix aux comportements qu’on peut montrer et d’expliquer les limites de la version actuelle.

#### Si j’oublie tout le vocabulaire technique

**Erik** — Je voudrais une feuille très courte à consulter si j’oublie un mot en plein milieu de l’explication.

**ChatGPT** — Garde l’exemple de la lecture dans chaque définition. Tu pourras retrouver le sens du terme même si tu ne te souviens plus de sa définition exacte.

| Mot que je rencontre | Ce qu’il signifie dans mon exemple |
|---|---|
| Donnée | Une information enregistrée, comme le jour où j’ai lu. |
| Champ | La partie de la fiche réservée à une information, comme le titre. |
| Identifiant | La référence qui distingue deux fiches appelées « Lire ». |
| Occurrence | Une séance particulière, par exemple celle de jeudi à 20 h. |
| Fonction | Une partie du programme chargée d’une tâche, comme calculer le prochain seuil. |
| Condition | Une question qui change la suite du traitement, par exemple « Le premier geste est-il confirmé ? ». |
| Boucle | Une consigne répétée pour chaque habitude de la liste. |
| Interface | Les pages et les boutons que j’utilise. |
| Serveur | Le programme qui reçoit ma demande et prépare une réponse. |
| Route | L’entrée prévue pour une opération précise, comme consulter une séance. |
| API | Les règles qui permettent à un programme de demander un résultat à un autre. |
| JSON | Une façon de représenter les informations avec des noms et des valeurs. |
| JSONB | Le format utilisé par PostgreSQL ici pour conserver le document structuré d’un profil. |
| SQL | Le langage qui permet notamment de définir et d’interroger les structures d’une base relationnelle. |
| Persistance | Le fait de pouvoir retrouver ma lecture après un redémarrage. |
| Transaction | Une opération qui garde ensemble les changements qui doivent être validés ensemble. |
| Synchronisation | La transmission et la mise en cohérence de changements effectués à des moments ou sur des appareils différents. |
| Rejeu | Le nouvel envoi d’une opération, par exemple après la perte de sa réponse. |
| Idempotence | La propriété qui permet ici de répéter la même confirmation sans gagner une deuxième récompense. |
| Test de régression | Une vérification répétée après une modification pour repérer si un comportement qui fonctionnait a été cassé. |

### 58 — Comment garder une trace fidèle de ce qui a été fait ?

*Conversation 7, lignes 14707 à 14720.*

**Erik** — Je veux pouvoir revenir à l’échange d’origine si on me demande d’où vient une décision. Qu’est-ce que le dernier chat a permis de récupérer ?

**ChatGPT** — Codex annonce avoir trouvé sept conversations dans ce projet, y compris celle consacrée à l’export. Il précise n’avoir trouvé aucune conversation archivée et indique qu’il conservera les messages dans leurs langues d’origine ainsi que l’activité enregistrée.

**Erik** — Est-ce que l’on voit la dernière confirmation de l’export ?

**ChatGPT** — Le fichier se termine juste après cette annonce. On peut citer la demande et les deux messages d’avancement. La réponse finale éventuelle n’apparaît pas dans l’extrait disponible.

#### Ce que je mettrais dans mes notes après cette relecture

**Erik** — J’avais tendance à commencer mon résumé par « Python, PostgreSQL, FastAPI ». Maintenant, je crois que je commencerais par la case vide du mardi.

**ChatGPT** — Pourquoi celle-là ?

**Erik** — Parce que c’est la première question que je comprends vraiment. Si la case est vide, je ne peux pas conclure que la personne n’a pas lu. Je dois donc garder une façon de distinguer ce qu’elle a dit de ce que le système calcule après un délai. À partir de là, je comprends pourquoi on a dû définir des réponses, des dates et des règles.

**ChatGPT** — Et si tu dois retrouver la preuve d’une décision ?

**Erik** — Pour le besoin, je cherche la User Story. Pour le choix technique, je lis l’ADR. Pour le comportement prévu, je cherche un exemple de test. Pour dire ce qui a réellement été exécuté, j’ouvre le résultat des tests. S’il me manque une de ces pièces, je peux encore expliquer l’idée, mais je précise ce que je n’ai pas pu vérifier.

**ChatGPT** — C’est aussi la raison de conserver les extraits originaux qui suivent. Les questions pédagogiques que nous venons de parcourir servent à comprendre les décisions. Pour savoir ce que la personne chargée du développement a exactement demandé à Codex, on revient au texte d’origine.

#### Bilan de notre relecture

**Erik** — Si le professeur me demande une seule décision qui résume le projet, laquelle puis-je expliquer en détail ?

**ChatGPT** — Reprends le premier geste de lecture. Tu voulais reconnaître un effort même quand la séance reste incomplète. Cette idée a conduit à séparer les étapes de l’habitude, à choisir un barème, à conserver les réalisations et à traiter le cas d’une confirmation envoyée deux fois. Tu peux montrer le geste dans l’interface, sa conséquence dans le registre et le test qui empêche une double récompense. C’est une façon concrète de relier ton intention de départ au logiciel livré.

---

<a id="extraits"></a>

## Annexe · Extraits originaux en anglais et sources

Les demandes ci-dessous sont celles de la personne ayant conduit la session technique avec Codex. Les numéros de ligne renvoient à `TRANSCRIPT_GRAVL_HABITOS(1).md`. Les commandes de terminal, les chemins locaux et les sorties volumineuses restent dans le fichier source.

**Demande originale · L1313**

> After reviewing pros and cons, I've decided to move forward with this project using fastAPI as a backend framework, with jinja2 to generate front end using templates and a PostgreSQL database. We will containerize the project using docker images. First of all, I want you to create inside the "project_requirements" folder a document for the specs. We need to start with front end that will live in the templates, to first define the user experience through the app. Create a markdown document where you suggest the screens that would be needed to accomplish what the user stories suggest. Be specific on which information will be contained in each view, which interactive elements it should have and how it should flow into next views so the user can do what each requirement says.

**Demande originale · L982**

> For every document I ask for, please create it in english. Translate the 04_Specification_frontend.md to english

**Demande originale · L2020**

> Nice, lets focus on the generals for now. Using this screen specification, lets work on a backend specification. I'd like you to group the screens we are contemplating into backend domains. We are contemplating to use a model view controller architecture, so for each domain, define the adequate models to be used and the REST routes needed for this. All the decision logic will live in the controller, so let's just define at a high level this and then when we work on each domain we can get into the implementation details and decisions to be made around that business logic. Generate the backend specification file from this

**Demande originale · L2386**

> Ok, let us start with the components to see the flow. For each domain, create the necessary templates (create an "app" folder and inside a folder for each domain with a template folder within; there you place the generated templates). Instead of the dynamic data, just put placeholders for now, so we can iterate through the design without having wired things. Please do create the router for each domain that should serve the just created templates. Add a makefile to make easier to start the project with one command.

**Demande originale · L3432**

> For every domain, generate a list of questions that need to be answered in order to define the business logic. Please do it in spanish, and generate just one markdown file that contains all the domains

**Demande originale · L6526**

> Now with the respuestas_logica_de_negocio.md file, you have most of what is needed to start working on the backend. Please start by creating a docker image with postgresql and python, since it will be easier to run the database there and run the application. Please modify the makefile to execute the code using docker instead of calling directly the fastapi server

**Demande originale · L9292**

> Lets start working on the backend domains. Please use the definitions we have to write the endpoints, the models and the controllers. Please keep all the business logic inside the controller and add unit testing to everything. Base all of this development from the backend specification file we already created and let me know if there are some questions

**Réponse de Codex · L13024**

> Implemented the backend domains from the specification and the updated business rules. The `/api/v1` endpoints and existing HTML forms now share controllers for habit structure, scheduling, activity, XP, reminders, and archiving. PostgreSQL persists the data for a single local profile, and retrying a confirmed log returns the original result without awarding XP twice.

**Réponse de Codex · L13026**

> **Verified:** 25 unit and HTTP tests and 2 PostgreSQL integration tests passed. I also checked the live Today page and API in Docker. Start the app with `make run` and open [API docs](http://127.0.0.1:8000/docs).

**Réponse de Codex · L13028**

> Reminder preferences are saved. Notification delivery and the browser’s offline queue remain deferred. The server already accepts queued log replays.

**Réponse de Codex · L13030**

> **One product question:** Should users be able to fix typos in a reduction habit’s tracked behavior while keeping its history? The current controller requires a new habit whenever that field changes.

### Documents complémentaires

**Documents complémentaires utilisés pour la relecture** — Échanges disponibles de Projet_habitudes et Project_habitudes 2, ancienne trace reconstituée de l’analyse des besoins, classeur de simulation identifié à la section 12, `README.md`, `docs/Besoins.md`, `docs/Architecture.md` et `docs/schema.sql` du prototype consolidé. Les exercices sur papier et les scénarios d’essai du présent document sont des explications pédagogiques. Ils ne constituent pas de nouvelles observations auprès d’utilisateurs.

[Retour au sommaire](#sommaire)

---

<a id="doc-001"></a>

# Déclaration et traces d’utilisation de l’IA

PROJET HABITUDES / M1 SCIENCES COGNITIVES / ERIK MORA  
Version consolidée • 6 décembre 2026

> Document de conception initiale. La rubrique 08 décrit les choix du prototype web.

## Outil

ChatGPT (OpenAI). Assistance à la structuration, au questionnaire, à la formalisation des besoins, aux diagrammes et aux décisions techniques.

## Trace disponible

Validation utilisateur : gains selon étapes et difficulté ; pénalité 50 % ; courbe quadratique ; niveaux non plafonnés ; CustomTkinter ; PostgreSQL. L’auteur a délégué les choix techniques ordinaires.

## Limite

Cette synthèse ne constitue pas un export exhaustif des échanges. Joindre les conversations originales si exigées. Les paramètres numériques proposés ne sont pas des résultats expérimentaux.
