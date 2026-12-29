# Suivi en temps réel de vélos en libre-service dans Microsoft Fabric (Londres)

**Microsoft Fabric · Real-Time Intelligence · Eventstream · Eventhouse · KQL · Vue matérialisée · Real-Time Dashboard**

> **En bref.** Un flux continu envoie l'état de **120 stations** de vélos londoniennes. J'ai construit dans Microsoft
> Fabric toute la chaîne, de l'arrivée des événements au tableau de bord qui se met à jour en direct :
> **6 millions de relevés** ingérés en 7 jours, avec exactement autant de lignes propres que de lignes brutes.
> Le résultat principal : **les vélos manquent à Battersea, Old Ford et Mile End, alors que les places manquent dans
> le West End et à Chelsea**. Un rééquilibrage entre ces quartiers répondrait aux deux problèmes à la fois.

![Tableau de bord](images/01_dashboard.png)

*English summary: real-time monitoring of 120 London bike-sharing stations with Microsoft Fabric Real-Time
Intelligence. An Eventstream feeds an Eventhouse (6M readings in 7 days), an update policy cleans each batch on
arrival, a materialized view keeps the latest reading per station, and a Real-Time Dashboard shows the network live
with a neighbourhood filter. Key finding: bikes run out in Battersea, Old Ford and Mile End while docks run out in the
West End and Chelsea. Data checks also showed that one "empty" station was in fact out of service, and that the sample
stream replays the same 72 minutes in a loop.*

## Questions métier

1. Quel est l'état du réseau en ce moment : combien de vélos, combien de stations vides ou pleines ?
2. Quelles stations faut-il réapprovisionner en priorité ?
3. Quels quartiers manquent régulièrement de vélos, et lesquels manquent de places ?

## Ce que j'ai trouvé

1. **Les vélos manquent à l'est et au sud-ouest.** Le taux d'occupation moyen est de **29 %** à Battersea
   (14 stations), 33 % à Old Ford et 38 % à Mile End. Ces trois quartiers regroupent 6 des 8 stations qui se
   retrouvent vides au moins une fois.
2. **Les places manquent au centre.** L'occupation atteint **70 %** dans le West End et 69 % à Fitzrovia et Chelsea.
   Montpelier Street (Knightsbridge) est pleine **46 %** du temps, Pall Mall East (West End) 41 %.
3. **Le problème est concentré sur quelques stations.** Twig Folly Bridge (Mile End) est vide **76 %** du temps et
   Orbel Street (Battersea) **49 %**. Les deux suivantes tombent à 28 %.

## Recommandations

1. **Déplacer des vélos du West End et de Chelsea vers Battersea et Mile End**, plutôt que d'en ajouter au réseau.
2. **Traiter d'abord Twig Folly Bridge et Orbel Street**, les deux stations les plus souvent vides.
3. **Séparer « vide » et « hors service » dans le suivi** : envoyer des vélos à une station en panne ne sert à rien.

## Le tableau de bord

Quatre tuiles : l'état du réseau, la carte des stations, l'occupation dans le temps et la liste des stations à
réapprovisionner (2 vélos ou moins, en rouge quand il n'en reste aucun). Un filtre par quartier s'applique à
l'ensemble, ici sur Battersea :

![Filtre sur Battersea](images/02_filtre_battersea.png)

## Architecture

```
Flux d'exemple « Bicycles » (Fabric)
   │
   ▼
es_bikes            ── Eventstream : reçoit les événements en continu
   │
   ▼
bikes_raw           ── Eventhouse (base KQL eh_bikes) : événements bruts
   │  update policy + fonction fn_bikes_transform
   ▼
bikes               ── table propre : horodatage, capacité, taux d'occupation
   │  vue matérialisée (arg_max)
   ▼
mv_station_latest   ── dernier relevé de chaque station
   │
   ▼
rtd_bike_monitoring ── Real-Time Dashboard (4 tuiles, filtres période et quartier)
```

![Eventstream](images/03_eventstream.png)

- **Update policy** : chaque lot est transformé dès son arrivée, sans traitement planifié.
- **Vue matérialisée** : les tuiles « en direct » lisent 120 lignes au lieu de parcourir des millions de relevés.

## Points de qualité des données traités

- **Pas d'horodatage dans la source.** L'heure d'ingestion (`ingestion_time()`) sert de date de relevé.
- **Stations hors service comptées comme vides.** Ashley Crescent (Battersea) n'affiche ni vélo ni place libre dans
  **49,9 %** de ses relevés. Elle était donc comptée à la fois comme vide et comme pleine. Ces relevés sont maintenant
  exclus des indicateurs avec `Capacity > 0`.
- **Le flux d'exemple tourne en boucle.** L'analyse de périodicité (`series_periods_detect`) trouve le même cycle de
  **72 minutes** dans tous les quartiers. Les pourcentages ci-dessus décrivent donc cet échantillon rejoué, et non une
  semaine réelle d'activité à Londres : la méthode est transposable, pas les chiffres.
- **Un quartier écrit de deux façons** : « St. John's Wood » et « St.John's Wood ». Identifié mais pas encore corrigé,
  il apparaît donc deux fois dans le filtre.

## Contenu du dépôt

```
kql/01_setup.kql         tables, fonction, update policy, vue matérialisée
kql/02_analysis.kql      stations vides ou pleines, occupation par quartier
kql/03_data_quality.kql  contrôles de volume, stations hors service, périodicité du flux
kql/04_dashboard.kql     requêtes des tuiles et du filtre
images/                  captures du tableau de bord et de l'Eventstream
```

## Reproduire le projet

1. Dans un espace de travail Fabric (une capacité d'essai suffit), créer un Eventhouse `eh_bikes`.
2. Créer un Eventstream `es_bikes` avec la source d'exemple **Bicycles** et comme destination la table `bikes_raw` de
   l'Eventhouse (format JSON), puis le publier.
3. Exécuter les commandes de `kql/01_setup.kql` une par une.
4. Créer un Real-Time Dashboard connecté à `eh_bikes`, ajouter le paramètre `_neighbourhood` (choix multiple, valeur
   par défaut « Select all ») et les tuiles de `kql/04_dashboard.kql`.

## Auteure

**Chaimaa Faquir**, Data Analyst, certifiée Microsoft PL-300 (Power BI Data Analyst) et DP-600 (Fabric Analytics
Engineer). [LinkedIn](https://www.linkedin.com/in/chaimaa-faquir) · [GitHub](https://github.com/chaimaa-faquir)
