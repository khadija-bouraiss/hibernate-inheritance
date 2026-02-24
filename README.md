# Projet Hibernate - Gestion de véhicules, employés et produits

## Description
Ce projet illustre l'utilisation de **Hibernate** pour gérer différentes entités dans une base de données.  
Il couvre trois stratégies principales d’héritage : `SINGLE_TABLE`, `JOINED` et `TABLE_PER_CLASS`

## Objectifs
_ Créer un projet Maven avec Hibernate et H2
_ Implémenter les trois stratégies d'héritage JPA/Hibernate
_ Comprendre les avantages et inconvénients de chaque stratégie
_ Tester les opérations CRUD sur des hiérarchies de classes

## Prérequis
_ JDK 8 ou supérieur installé
_ Maven installé
_ Un IDE (IntelliJ IDEA, Eclipse, NetBeans, etc.)
_ Connaissances de base sur JPA/Hibernate

## Diagramme de classes – Stratégies d’héritage JPA/Hibernate

- Stratégie SINGLE_TABLE (Véhicules)

<img width="885" height="576" alt="Screenshot 2026-02-24 122419" src="https://github.com/user-attachments/assets/17d1ef72-3e0a-46e1-85f8-eb3df58e6b18" />

_ Mapping

Une seule table : vehicules

Colonne discriminante : type_vehicule

- Stratégie JOINED (Employés)

<img width="913" height="571" alt="Screenshot 2026-02-24 122439" src="https://github.com/user-attachments/assets/7f07f966-b2c2-47c6-a1a9-3daf909f52d2" />

_ Mapping

Table parent : employes

Tables enfants : developpeurs, managers

Clé primaire partagée (JOIN)

- Stratégie TABLE_PER_CLASS (Produits)

<img width="931" height="631" alt="Screenshot 2026-02-24 122632" src="https://github.com/user-attachments/assets/ab6f2cb7-2b59-4ac5-ba9d-f5f7550c06ca" />

_ Mapping

Une table par classe concrète : livres, electroniques

Pas de table pour Produit

## Captures d'écran


-  Suppression des tables et séquence lors de l’initialisation Hibernate

  <img width="967" height="698" alt="image" src="https://github.com/user-attachments/assets/665d6da2-7f92-40e4-a6f6-5ef843a91f77" />

-  Création du schéma de la base de données par Hibernate

  <img width="1013" height="438" alt="image" src="https://github.com/user-attachments/assets/bf1cc28a-0d57-49b9-8fdc-db9bdad6d467" />

  <img width="891" height="457" alt="image" src="https://github.com/user-attachments/assets/a3cda284-7e10-468d-9cca-5d94d60aa5ef" />


- Génération des tables et des clés étrangères – Stratégies d’héritage Hibernate

  <img width="753" height="738" alt="image" src="https://github.com/user-attachments/assets/bf0acf31-0c3f-424f-bc25-e9516748d633" />

  <img width="776" height="736" alt="image" src="https://github.com/user-attachments/assets/c915d276-cfa5-4da4-9672-8fb24943079c" />

  <img width="789" height="399" alt="image" src="https://github.com/user-attachments/assets/fabeab4b-8f75-43ac-84f3-a57b8fbfe808" />

- Insertion des données – Stratégie SINGLE_TABLE

  <img width="1534" height="840" alt="image" src="https://github.com/user-attachments/assets/4842c849-273d-4831-9301-9b8ab6b03aa0" />

-  Récupération des entités via héritage SINGLE_TABLE (Hibernate)

  <img width="1600" height="595" alt="image" src="https://github.com/user-attachments/assets/906bb629-0bea-4802-925a-7a6d73a62cb9" />

- Récupération des entités Voiture via colonne discriminante

  <img width="1600" height="530" alt="image" src="https://github.com/user-attachments/assets/10631e65-abae-47a3-acd2-2b6fe5b0d156" />

- Récupération des entités Moto via colonne discriminante

  <img width="1600" height="497" alt="image" src="https://github.com/user-attachments/assets/2b0293e4-8fb2-4df8-81b3-deeabf2e51df" />

- Persistance des entités avec héritage JOINED (Hibernate)

  <img width="955" height="732" alt="image" src="https://github.com/user-attachments/assets/26c3e5ca-565b-485c-9222-95820302848f" />

  <img width="811" height="725" alt="image" src="https://github.com/user-attachments/assets/6b4e6de2-b861-4af5-aef3-3ba1e2f3dbce" />

  <img width="716" height="121" alt="image" src="https://github.com/user-attachments/assets/3e7fd0f5-fb9c-4974-affc-bd39f4ff33b0" />

- Récupération des entités avec jointures – Héritage JOINED

  <img width="861" height="714" alt="image" src="https://github.com/user-attachments/assets/83657194-1ce6-44b2-b8c8-1eacc402618b" />

  <img width="1600" height="297" alt="image" src="https://github.com/user-attachments/assets/30370b31-b099-42d6-9bc7-416c3b2b3d05" />

- Récupération des développeurs via jointure parent-enfant

  <img width="1738" height="615" alt="Screenshot 2026-02-24 224150" src="https://github.com/user-attachments/assets/08a37933-ecac-4f99-8b66-227e74d6fd7d" />

- Récupération des managers via jointure parent-enfant

  <img width="1742" height="578" alt="Screenshot 2026-02-24 224219" src="https://github.com/user-attachments/assets/7b3aa50d-530f-4fd2-9657-86dff1261497" />

- Insertion des données – Stratégie TABLE_PER_CLASS

  <img width="1171" height="838" alt="Screenshot 2026-02-24 224403" src="https://github.com/user-attachments/assets/6341745e-fe56-450f-b20f-4b72f28e5209" />

  <img width="1247" height="268" alt="Screenshot 2026-02-24 224424" src="https://github.com/user-attachments/assets/7e71c741-dc57-4277-b919-536a1b45f98a" />

- Récupération polymorphique des entités – Stratégie TABLE_PER_CLASS

  <img width="876" height="596" alt="Screenshot 2026-02-24 224552" src="https://github.com/user-attachments/assets/10f9a89d-4164-49ae-b2c2-798937b5d7f4" />

  <img width="983" height="735" alt="Screenshot 2026-02-24 224614" src="https://github.com/user-attachments/assets/fdb2c904-2dbc-4c1a-b28a-55c316c96d45" />

  <img width="1746" height="727" alt="Screenshot 2026-02-24 224635" src="https://github.com/user-attachments/assets/8b4fd18f-d64b-4085-a612-4a26c3d42390" />
 
  <img width="1732" height="502" alt="Screenshot 2026-02-24 224818" src="https://github.com/user-attachments/assets/62c8470c-2ada-4fbe-a305-5fc85aa728b6" />


- Suppression des tables et séquence Hibernate

  <img width="977" height="694" alt="Screenshot 2026-02-24 224958" src="https://github.com/user-attachments/assets/fd862d04-7b99-42e4-aa3e-be4ce53d039e" />

  




















