# Objectifs du repo

Ce repo explique pas à pas comment effectuer une analyse RNA-seq à l'aide du package R DESeq2.
Nous nous basons sur l'article Maturi, V., Morén, A., Enroth, S., Heldin, C., & Moustakas, A. (2018). Genomewide binding of transcription factor Snail1 in triple‐negative breast cancer cells. Molecular Oncology, 12(7), 1153‑1174. https://doi.org/10.1002/1878-0261.12317.
L'obectif est de reproduire les figures de l'article et apprendre l'analyse RNA-seq. 

# Introduction à la biologie moléculaire :  De l’ADN à l’ARN messager, puis aux protéines

Pour comprendre l’article que nous allons analyser, il est utile de rappeler les fondements de la biologie moléculaire moderne.

## 1. Les cellules : briques du vivant

Le corps humain est constitué d’environ 30 000 milliards de cellules, chacune fonctionnant comme une petite usine biologique. À l’intérieur de presque toutes ces cellules se trouve le noyau, qui contient le matériel génétique : l’ADN.

## 2. L’ADN : une bibliothèque d’instructions

L’ADN (acide désoxyribonucléique) est une macromolécule en forme de double hélice, composée d’une succession de nucléotides notés A, T, C et G.

L’être humain possède environ 3 milliards de paires de nucléotides, organisées en 20 000 gènes.

Chaque gène peut être vu comme une instruction permettant la fabrication d’une protéine.

## 3. De l’ADN à l’ARN messager : la transcription

Lorsqu’une cellule a besoin d’une protéine, l’information contenue dans un gène est copiée en ARN messager (ARNm).
Ce processus, réalisé par une enzyme appelée ARN polymérase, s’appelle transcription.

Exemple : Si une cellule du sein a besoin davantage de récepteurs hormonaux, les gènes codant pour ces récepteurs sont transcrits en ARNm.

## 4. De l’ARN messager à la protéine : la traduction

L’ARN messager quitte ensuite le noyau et est lu par un complexe moléculaire appelé ribosome.
Le ribosome “parcourt” l’ARNm trois nucléotides par trois, et assemble des acides aminés pour former une protéine.
Ce processus s’appelle traduction.

Une protéine peut être: 
* une enzyme qui catalyse une réaction
* un récepteur à la surface d’une cellule
* un facteur de transcription qui régule l’expression d’autres gènes
* un élément structurel (ex : l’actine)

La cellule humaine produit des milliers de protéines différentes, contrôlant l’ensemble des fonctions biologiques.

## 5. Application à la recherche contre le cancer du sein

Le dogme central est essentiel pour comprendre comment les tumeurs se développent, évoluent et résistent aux traitements.

### Exemple 1 : Surexpression de gènes oncogéniques

Dans certains cancers du sein, des gènes comme HER2 sont transcrits en excès, menant à une surproduction de protéines favorisant la prolifération cellulaire.

### Exemple 2 : ARNm comme cible thérapeutique

Certains médicaments visent à bloquer la traduction de protéines cancéreuses.

D’autres cherchent à réduire la stabilité des ARNm pro-tumoraux.

### Exemple 3 : Comprendre le rôle de Snail1

Snail1 est un facteur de transcription, c’est-à-dire une protéine qui se fixe sur l’ADN et modifie l’expression de nombreux gènes.

Dans le cancer du sein, Snail joue un rôle majeur dans :

La transition épithélio-mésenchymateuse (EMT)
→ un processus qui rend les cellules tumorales plus mobiles et plus invasives.

La résistance aux traitements
→ en modifiant l’expression de gènes liés à l’apoptose.

La formation de métastases
→ en aidant les cellules cancéreuses à quitter la tumeur primaire.

Ainsi, comprendre comment l’ADN est transcrit en ARNm puis traduit en protéines permet d’étudier comment Snail régule ces étapes et pourquoi son activation contribue à la progression du cancer du sein.

# Résumé de l'arcticle "Genomewide binding of transcription factor Snail1 in triple‐negative breast cancer cells"

La capacité des cellules cancéreurese malignes à quitter le tissuss d'origine, se mouvoir, survivre dans un millieux stressant et s'installer sur un autre tissus est un facteur agravant leur agréssivité. Identifier et comprendre le comportement des gènes qui permettent aux cellules d'aquérir de telles propriétés de mouvance est crucial dans la recherche contre le cancer, nottament le cancer du sein triple négatif.

En terme biologiques, des cellules stables, fixes, proches les unes des autres sont des cellules dites **épithélilales** et des cellules qui peuvent se mouvoir et sont plus libre sont des cellules  dites **meso**. Une cellule peut passer d'un état à l'autre, le procesus biologique s'appelle EMT, (et inverssement MET).

La proteine **Snail1** est identifié pour permettre d'initier et d'amplifier l'EMT. Snail1 se fixe à l'ADN 

