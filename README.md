# Analyse du Mix Énergétique Régional Français (2013-2024)

Le nucléaire reste-t-il incontournable ?
Quelles régions sont déficitaires ?

---

# Objectif du projet

Ce projet analyse l’équilibre entre production et consommation électrique
dans les régions françaises à partir des données RTE eCO2mix.

L’objectif est de comprendre :

* quelles régions sont déficitaires,
* à quels moments le réseau est le plus sous tension,
* et quel rôle jouent les énergies renouvelables dans l’équilibre énergétique français.

---

# Aperçu du projet

Le projet analyse plus de 2,7 millions d’observations
de production et consommation électrique régionale
entre janvier 2013 et janvier 2024.

Le dashboard Power BI permet d’étudier :

* les déséquilibres régionaux,
* les périodes de tension du réseau,
* le mix énergétique français,
* l’évolution des filières renouvelables,
* et le rôle du nucléaire dans la stabilité du système électrique.

---

# Dashboard Power BI

## Page 1 — Régions déficitaires & équilibre énergétique

![Dashboard Mix](dashboard_mix.png)

### Analyses principales

KPI Cards
Interprétation

Les indicateurs montrent que la France produit globalement plus d’électricité qu’elle n’en consomme.

Consommation nationale :
7,93 milliards MW
Balance nationale :
+1,14 milliard MW

Cependant, cette situation masque de fortes inégalités régionales.

L’Île-de-France reste la région la plus consommatrice du pays.

## Graphique Production vs Consommation
### Interprétation

* Ce graphique compare la production et la consommation d’électricité dans chaque région.

* On observe que certaines régions comme : Auvergne-Rhône-Alpes , Grand Est produisent beaucoup plus d’électricité qu’elles n’en consomment. Ces régions sont donc exportatrices.

* À l’inverse : Île-de-France , Bretagne , Pays de la Loire consomment davantage qu’elles ne produisent. Elles dépendent donc des autres régions pour couvrir leurs besoins énergétiques.

* Le graphique montre également que la production électrique est concentrée dans quelques régions, alors que la consommation est répartie sur tout le territoire.

## Graphique Balance nationale
### Interprétation

* Ce graphique met en évidence les déséquilibres énergétiques entre les régions françaises.

* Les régions affichées en vert possèdent une balance positive : elles produisent plus qu’elles ne consomment. Ces régions peuvent donc exporter de l’électricité vers le reste du pays.
* À l’inverse, les régions en rouge sont déficitaires : leur consommation dépasse leur production locale.Elles doivent donc importer de l’électricité depuis les régions excédentaires.

* Le graphique montre ainsi que certaines régions dépendent fortement du réseau national.

## Courbe de saisonnalité
### Interprétation

* Cette courbe montre que le risque de tension du réseau est maximal pendant l’hiver.

* La consommation atteint un pic en janvier et février, puis diminue fortement pendant l’été.

* Cette hausse hivernale s’explique principalement par le chauffage électrique.

* Le graphique met donc en évidence un déséquilibre saisonnier important du système électrique français.

## Graphique Taux d’autosuffisance
### Interprétation

* Le taux d’autosuffisance mesure la capacité d’une région à couvrir sa consommation grâce à sa propre production.

* Les régions comme : Centre-Val-de-Loire , Normandie présentent des taux très élevés grâce à leur forte production nucléaire. Elles produisent largement plus que leurs besoins locaux. À l’inverse, l’Île-de-France possède un taux très faible, ce qui montre une forte dépendance énergétique aux autres régions.

* Ce graphique résume donc les inégalités régionales du système électrique français.

## Conclusion — Page 1

* La France est globalement excédentaire, mais les inégalités régionales restent très importantes.
* 5 régions sur 13 sont structurellement déficitaires.

* Le risque de tension est principalement concentré en hiver, notamment dans les régions disposant de peu de production locale.

---

# Page 2 — Mix énergétique français

![Dashboard Regions](dashbord_regions.png)

## KPI Cards
### Interprétation

* Les indicateurs montrent que le nucléaire reste la principale source de production électrique en France.

Nucléaire : 65,14%
Renouvelables : 25,54%
Thermique : 7,60%

* Le nucléaire domine largement le mix énergétique français.

## Graphique Production Mix par Filière
### Interprétation

* Ce graphique confirme la domination du nucléaire dans la production électrique française.

* La production nucléaire est très largement supérieure aux autres filières.

* L’hydraulique arrive en deuxième position, tandis que le solaire et l’éolien restent encore limités en volume total.

* Le graphique montre que les énergies renouvelables progressent, mais restent encore minoritaires face au nucléaire.

## Graphique TCO par Filière
### Interprétation

* Le TCO (Taux de Couverture Objectif) mesure la capacité de chaque filière à couvrir la consommation électrique nationale.

* Le nucléaire dépasse largement 100%, ce qui signifie qu’il peut couvrir à lui seul la consommation nationale.

* L’hydraulique couvre une partie importante de la demande, mais reste loin derrière le nucléaire.

* Le solaire et l’éolien progressent, mais leur contribution reste encore limitée.

* Le graphique montre donc que le nucléaire reste aujourd’hui indispensable à l’équilibre du réseau.

## Donut Mix énergétique
### Interprétation

* Ce graphique montre la répartition du mix énergétique français.

* Le nucléaire représente la majorité de la production électrique.

* L’hydraulique et le thermique occupent également une place importante.

* Le solaire et l’éolien apparaissent progressivement dans le mix, mais restent encore minoritaires.

* Le graphique permet donc de visualiser rapidement la domination du nucléaire dans le système électrique français.

## Graphique barres empilées par année
### Interprétation

* Ce graphique montre l’évolution du mix énergétique français entre 2013 et 2024.

* La part du nucléaire reste relativement stable sur toute la période. Cependant, on observe une progression progressive :

du solaire, et de l’éolien, notamment à partir de 2018.

Cette évolution illustre le développement progressif des énergies renouvelables dans le mix énergétique français.

* Le graphique montre donc que la transition énergétique est en cours, même si le nucléaire reste dominant.

## Conclusion — Page 2

* Le nucléaire reste aujourd’hui indispensable au système électrique français. Aucune autre filière ne peut actuellement le remplacer seule. Cependant, les énergies renouvelables progressent progressivement et jouent un rôle de plus en plus important dans l’équilibre énergétique. La stabilité du réseau repose donc sur la complémentarité entre nucléaire et renouvelables.

# Mesures DAX principales

## Balance nationale

```dax
Balance nationale =
[Production Total] - [Consomation Total]
```

Calcule la différence entre production et consommation :

* positif = région excédentaire
* négatif = région déficitaire

---

## Consommation moyenne

```dax
Consomation Moyenne =
AVERAGE(df_clean[Consommation (MW)])
```

Moyenne de consommation électrique.

---

## Consommation totale

```dax
Consomation Total =
SUM(df_clean[Consommation (MW)])
```

Consommation totale sur la période sélectionnée.

---

## Énergie nucléaire %

```dax
Energie Nucléaire % =
DIVIDE(
    [Production Nucléaire],
    [Production Total]
)
```

Part du nucléaire dans la production totale.

---

## Énergies renouvelables %

```dax
Energie Renouvelable % =
DIVIDE(
    [Production Eolien]
    + [Production Hydraulique]
    + [Production Solaire],
    [Production Total]
)
```

Part des énergies renouvelables dans le mix énergétique.

---

## Énergie thermique %

```dax
Energie Thermique % =
DIVIDE(
    [Production Thermique],
    [Production Total]
)
```

Part du thermique dans la production totale.

---

## Nombre de régions déficitaires

```dax
Nb régions déficitaires =
COUNTROWS(
    FILTER(
        VALUES(df_clean[Région]),
        CALCULATE([Balance nationale]) < 0
    )
)
```

Compte les régions dont la consommation dépasse la production.

---

## Pic de consommation

```dax
Pic consomation =
MAX(df_clean[Consommation (MW)])
```

Valeur maximale de consommation observée.

---

## Taux d’autosuffisance

```dax
Taux autosuffisance % =
DIVIDE(
    [Production Total],
    [Consomation Total]
)
```

Mesure la capacité d’une région à couvrir sa consommation.

* > 100% : excédentaire
* <100% : déficitaire

---

## Production Mix dynamique

```dax
Production Mix =
SWITCH(
    SELECTEDVALUE(Mix[Filiere]),

    "Nucléaire", [Production Nucléaire],
    "Solaire", [Production Solaire],
    "Bioénergies", [Production Bioénergies],
    "Eolien", [Production Eolien],
    "Hydraulique", [Production Hydraulique],
    "Thermique", [Production Thermique]
)
```

Mesure dynamique utilisée pour les graphiques du mix énergétique.

---

## Région la plus consommatrice

```dax
Top région Conso =
CONCATENATEX(
    TOPN(
        1,
        VALUES(df_clean[Région]),
        [Consomation Moyenne],
        DESC
    ),
    df_clean[Région],
    ", "
)
```

Retourne la région avec la consommation moyenne la plus élevée.

---

## Table des filières

```dax
Mix =
DATATABLE(
    "Filiere", STRING,
    {
        {"Nucléaire"},
        {"Solaire"},
        {"Bioénergies"},
        {"Eolien"},
        {"Hydraulique"},
        {"Thermique"}
    }
)
```

Table utilisée pour les graphiques dynamiques du mix énergétique.

---

## Table calendrier

```dax
Calendar =
CALENDAR(
    DATE(2013,01,01),
    DATE(2025,01,01)
)
```

Table utilisée pour les analyses temporelles.

---

# Technologies utilisées

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Power BI
* DAX
* Google Colab

---

# Auteur

Safae
Formation Data Analyst — Liora
Master Informatique
