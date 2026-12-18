---
type: personne
---
![[image-723.webp|296x262]]
# Viktor Antonov

## Présentation

Il est particulièrement connu pour avoir conçu l'identité visuelle des villes de science-fiction des jeux vidéo [[Half-Life 2]] et [[Dishonored]] :
- City 17 est une inspiration de l'architecture de [[Sofia]] (sa ville natale)
- Dunwall est une inspiration des grandes villes industrielles du Royaume-Uni au 19e siècle telle que [[Londres]] et [[Edimbourg]].
Son dernier univers créé avant son décès serait celui de [[Guns of Eschaton]]

## Informations Générales
- **Date de naissance** :  1972 - 2025
- **Nationalité** :  Bulgare
- **Profession(s)** : Artiste
- **Entreprise(s) associée(s)** : 
	- [[Arkane Studios]]
	- [[Valve]]

```timeline-labeled
[line-5, body-2]
date:  
title: 
content:
```


## Contributions Notables

```dataviewjs
const pages = dv.pages("");
const results = [];
const personnalite = dv.current().file.name.toLowerCase();  // Nom de la note actuelle

for (let page of pages) {
    const content = await dv.io.load(page.file.path);
    const lowerFileName = page.file.name.toLowerCase();

    if (content.toLowerCase().includes(personnalite) && lowerFileName !== personnalite) {
        results.push({
            link: page.file.link,
            name: page.file.name.toLowerCase()
        });
    }
}

// Tri **sans localeCompare**, via comparaison de chaînes simples
results.sort((a, b) => {
    if (a.name < b.name) return -1;
    if (a.name > b.name) return 1;
    return 0;
});

// Affichage sous forme de tableau à une colonne
const tableData = results.map(item => [item.link]);

if (tableData.length > 0) {
    dv.table(["A travaillé pour/avec/sur/est lié à"], tableData);
}

```

## Récompenses et Distinctions
Lister les prix et reconnaissances obtenues.

## Controverses ou Faits Marquants
Évoquer les polémiques ou événements notables liés à cette personne.

| Description | URL |
| ----------- | --- |
|             |     |
