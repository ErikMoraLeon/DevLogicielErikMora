# Habitudes · 05 — User Stories

Erik Mora León · M1 Sciences cognitives · Développement logiciel

- [`Besoins`](#doc-018)
- [`04_User_Stories.pdf`](#doc-017)

---

<a id="doc-018"></a>

# Habitudes · Analyse des besoins

Comment aider une personne à commencer une action simple, à la répéter et à réduire un comportement indésirable ? Le prototype vise un usage individuel. La conception part de l’identité souhaitée et de la règle des deux minutes de James Clear, *Atomic Habits* (2018).

## User Stories

- **US-01** En tant qu’utilisateur, je souhaite définir qui je souhaite devenir pour orienter mes choix.
- **US-02** En tant qu’utilisateur, je souhaite relier un objectif à une identité pour traduire mon intention en résultat concret.
- **US-03** En tant qu’utilisateur, je souhaite associer une habitude à un objectif pour préparer ma routine.
- **US-04** En tant qu’utilisateur, je souhaite commencer en deux minutes au maximum pour réduire l’effort initial.
- **US-05** En tant qu’utilisateur, je souhaite choisir mes jours et horaires pour intégrer ma routine au quotidien.
- **US-06** En tant qu’utilisateur, je souhaite régler un rappel pour limiter les oublis.
- **US-07** En tant qu’utilisateur, je souhaite consigner chaque étape pour garder une trace de mon effort.
- **US-08** En tant qu’utilisateur, je souhaite retrouver mes actions par date pour repérer les interruptions.
- **US-09** En tant qu’utilisateur, je souhaite consulter mes XP et mon niveau pour voir ma progression.
- **US-10** En tant qu’utilisateur, je souhaite explorer les liens entre habitudes et objectifs pour comprendre mes progrès.
- **US-11** En tant qu’utilisateur, je souhaite archiver et restaurer une branche pour changer de priorité sans perdre mon passé.
- **US-12** En tant qu’utilisateur, je souhaite consulter et saisir sans réseau pour maintenir mon suivi en déplacement.
- **US-13** En tant qu’utilisateur, je souhaite retrouver mes saisies à la reconnexion pour éviter de les ressaisir.
- **US-14** En tant qu’utilisateur, je souhaite déclarer une réduction partielle pour reconnaître mes efforts.

Les identifiants T désignent des critères prévus. La liste des tests réellement exécutés figure dans [tests.txt](04_Tests.md#doc-016). US-06 couvre le paramétrage. US-12 et US-13 décrivent la cible mobile, avec prise en charge du rejeu côté serveur uniquement.

[Consulter le backlog et les critères](06_Backlog.md#doc-082)

## Exigences non fonctionnelles
BNF-01 confidentialité. BNF-02 intégrité XP. BNF-03 simplicité. BNF-04 synchronisation fiable. BNF-05 accessibilité. BNF-06 maintenabilité. BNF-07 évolutivité. BNF-08 historique.

## Enquête : méthode et portée

Le questionnaire a été conçu pour une diffusion via Google Forms, sans demander les noms ni les adresses électroniques. Il aborde la régularité des habitudes, les obstacles, la motivation et le lien avec l’identité souhaitée. Le classeur utilisé pour tester le traitement contient des profils simulés. Le présent rendu ne publie ni effectifs ni pourcentages issus de la collecte. Les besoins ci-dessous font le lien entre les thèmes du questionnaire et les choix de conception à évaluer.

| Thème exploré | Questions | Besoins associés |
|---|---|---|
| Maintien et réduction des habitudes | Q1-A, Q1-B | BF-03, BF-14 |
| Difficulté du premier geste et intégration au quotidien | Q3-B, Q3-C | BF-04, BF-05, BF-06 |
| Suivi des progrès et récompenses | Q4, Q5 | BF-08, BF-09 |
| Identité souhaitée et cohérence des habitudes | Q6 à Q10 | BF-01, BF-02, BF-10 |

## Annexe : dictionnaire des variables

| Code | Variable | Modalités | Utilisation / interprétation |
| --- | --- | --- | --- |
| Q0 | Consentement | Oui, j'accepte / Non, je n'accepte pas | Filtre éthique; seuls les consentants sont conservés. |
| Q0-A | Tentative antérieure de changement non maintenue | Oui / Non | Filtre d'éligibilité; seuls les profils répondant Oui sont conservés. |
| Q1-A | Échec de maintien d'une nouvelle habitude | Jamais à Toujours | Fréquence déclarée. |
| Q1-B | Échec de réduction/abandon d'une habitude indésirable | Jamais à Toujours | Fréquence déclarée. |
| Q2-A | Difficulté actuelle à maintenir une habitude | Jamais à Toujours / Non concerné(e) | Difficulté actuelle. |
| Q2-B | Baisse de motivation après les premiers jours | Jamais à Toujours / Non concerné(e) | Évolution de la motivation. |
| Q3-A | Manque de temps | Jamais à Toujours / Non concerné(e) | Obstacle contextuel. |
| Q3-B | Action trop difficile | Jamais à Toujours / Non concerné(e) | Obstacle lié à la difficulté perçue. |
| Q3-C | Difficulté d'intégration au quotidien | Jamais à Toujours / Non concerné(e) | Obstacle d'intégration comportementale. |
| Q4 | Les progrès encouragent la poursuite | Jamais à Toujours | Intérêt potentiel du suivi des progrès. |
| Q5 | Une récompense concrète motive la répétition | Jamais à Toujours | Intérêt potentiel de la gratification. |
| Q6 | Réflexion sur l'identité souhaitée | Jamais à Toujours | Lien entre identité et changement. |
| Q7 | Objectifs définis selon l'identité souhaitée | Jamais à Toujours | Traduction de l'identité en objectifs. |
| Q8 | Visualisation de la personne que l'on souhaite devenir | Jamais à Toujours | Projection identitaire. |
| Q9 | Habitudes actuelles cohérentes avec l'identité souhaitée | Jamais à Toujours | Cohérence perçue entre habitudes et identité. |
| Q10 | Capacité à décrire ses habitudes/qualités futures | Pas du tout à Tout à fait capable | Clarté de l'identité souhaitée. |

---

<a id="doc-017"></a>

# User Stories et acceptation

PROJET HABITUDES / M1 SCIENCES COGNITIVES / ERIK MORA  
Version consolidée • 6 décembre 2026

## Catalogue

| ID | En tant qu’utilisateur, je souhaite… | Acceptation |
| --- | --- | --- |
| US-01 | Créer des identités | Identité enregistrée et consultable |
| US-02 | Associer des objectifs | Association persistée |
| US-03 | Créer des habitudes | Habitude liée à un objectif |
| US-04 | Définir une microhabitude de deux minutes | Première étape de deux minutes |
| US-05 | Programmer les occurrences | Jours et fréquence enregistrés |
| US-06 | Configurer les rappels | Rappel activable et désactivable |
| US-07 | Déclarer les réalisations horodatées | Date, heure et statut conservés |
| US-08 | Consulter le calendrier | Historique affiché par date |
| US-09 | Visualiser les XP et niveaux | Solde et niveau conformes au registre |
| US-10 | Consulter l’arbre des identités | Relations visibles |
| US-11 | Archiver et restaurer | Historique conservé après restauration |
| US-12 | Utiliser les fonctions essentielles hors ligne | Consultation et validation sans Internet |
| US-13 | Synchroniser sans doublons | Rejeu sans duplication |
| US-14 | Suivre les habitudes à réduire | Type réduction disponible |

## INVEST

Stories indépendantes autant que possible, négociables, utiles, estimables, petites et testables. Décomposer les stories complexes avant implémentation.
