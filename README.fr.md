# Geometric Logic Fabric

[Read in English](README.md)

**Recherche indépendante en systèmes informatiques par Jérémie Fréreault**

Un système informatique peut-il apprendre par l’expérience, conserver ses acquis et s’adapter quand son environnement change ? J’ai lancé Geometric Logic Fabric (GLF) pour explorer cette question en commençant par une autre, plus précise. Est-ce qu’organiser les calculs selon des relations spatiales apporte un avantage face à des solutions bien optimisées ?

## Jalons

- **Un prototype au comportement reproductible.** Deux implémentations indépendantes ont reproduit le même comportement dans la suite de tests examinée, y compris lors d’une reprise à partir d’un état sauvegardé. C’était une base solide pour comparer les performances.
- **La première hypothèse de performance a été réfutée.** GLF a été plus lent que la meilleure solution de référence admissible dans les 125 configurations d’une étude préenregistrée sur un seul fil d’exécution, sur processeur. Ce résultat a clos cette première hypothèse et réorienté la recherche vers ce que le système pouvait apprendre et retenir.
- **Un résultat d’apprentissage ciblé s’est confirmé.** Dans une expérience menée sur des cas réservés à l’évaluation, un prototype ultérieur a appris à relier une rétroaction différée à une action antérieure. Les méthodes de référence à base de graphes et de files d’attente ont donné exactement les mêmes résultats. Le comportement est établi et la question d’un avantage géométrique reste ouverte.
- **Deux systèmes ont appris à jouer des rôles complémentaires.** Dans une tâche de levage simulée, aucun rôle ne leur avait été attribué au départ. Quand la rétroaction dépendait du résultat du levage commun, 15 paires sur 16 ont appris des rôles complémentaires, contre 3 sur 16 avec une rétroaction indépendante.
- **L’environnement a servi de mémoire partagée.** Dans une autre simulation, un système a laissé une marque que l’autre pouvait lire après la disparition du signal initial. Quatorze paires sur 16 ont appris une convention commune et l’ont utilisée pour trier des objets. Aucune paire n’a satisfait au critère dans les trois conditions témoins.
- **Deux habiletés ont persisté après le retrait du soutien initial.** En simulation, le système a appris deux tâches de manipulation et a conservé ses acquis en poursuivant la pratique. Sur une nouvelle séquence de test, 58 cas sur 80 ont satisfait au critère pour les deux habiletés avec un soutien initial, contre 5 sur 80 sans ce soutien. Ces gains ont exigé davantage de mouvements simulés et concernent les tâches étudiées.

## Les travaux qui situent GLF

Le calcul amorphe a montré comment des interactions locales peuvent produire un comportement coordonné. GraphPulse a illustré l’intérêt de l’exécution événementielle pour le traitement de graphes. Des travaux comme e-prop ont montré que des réseaux récurrents de neurones impulsionnels peuvent apprendre en ligne à partir d’une rétroaction différée. [Amorphous Computing](https://groups.csail.mit.edu/mac/projects/amorphous/papers/aim1665.pdf) · [GraphPulse](https://www.cs.ucr.edu/~gupta/research/Publications/Comp/graphpulse2020.pdf) · [e-prop](https://www.nature.com/articles/s41467-020-17236-y)

La coordination par modification d’un environnement partagé a déjà été étudiée dans des modèles de construction distribuée. L’expérience de GLF posait une question plus précise. Deux systèmes peuvent-ils apprendre une convention commune pour interpréter une marque après la disparition du signal initial ? [Coordination in Distributed Building](https://pubmed.ncbi.nlm.nih.gov/17758813/)

GLF cherche à savoir si une organisation spatiale du calcul apporte un gain une fois le coût total pris en compte, et si les acquis résistent aux changements de l’environnement. La comparaison sur processeur a répondu à la première question pour un prototype et une famille de charges de travail. Les résultats montrent que des systèmes peuvent conserver certains acquis et apprendre à coopérer dans des simulations précises. L’avantage sur les approches classiques et le transfert vers des tâches véritablement nouvelles restent à établir.

## Prochaine étape

La prochaine expérience porte sur des occasions d’agir qui disparaissent au bout d’un certain temps, indépendamment du système. Celui-ci peut avoir acquis une habileté et répondre trop tard pour l’utiliser. Je veux savoir si le fait d’accélérer une action apprise retarde systématiquement l’autre, et si ce compromis se retrouve quand on répète l’expérience. Les résultats actuels proviennent d’expériences logicielles. Les performances matérielles et la consommation d’énergie restent à évaluer.

## Méthode de recherche

Je veux passer d’expériences courtes, réglées au cas par cas, à un environnement simulé persistant où le système peut continuer à apprendre par l’interaction. Ses actions devraient avoir des conséquences qui comptent par la suite. Au fil du temps, il devrait pouvoir s’appuyer sur ses acquis avec moins de corrections imposées de l’extérieur.

Les expériences contrôlées resteront nécessaires pour établir ce que le système a appris. Pour chaque nouvelle capacité, je définirai les critères de réussite et d’échec, je ferai la comparaison avec des solutions de référence crédibles et je vérifierai si le comportement persiste après le retrait du soutien. J’évaluerai le transfert à des tâches inédites et rendrai compte des coûts, des échecs et des résultats à égalité.

## Fil directeur à long terme

La progression que je souhaite explorer commence par des objectifs simples avec des ressources limitées. Elle mène ensuite à l’utilisation de nouveaux outils, au suivi d’objets qui ne sont plus visibles, puis à la communication et à la coopération. Le jeu, la musique et les activités créatives pourraient un jour servir à vérifier si les acquis se transfèrent à des situations plus ouvertes.

Avant d’introduire des interactions sociales, je veux déterminer quelles expériences sont appropriées, quels garde-fous et critères d’arrêt prévoir, et comment l’écart entre le temps simulé et le rythme humain pourrait influer sur les échanges. Quelles responsabilités assumons-nous à partir du moment où des personnes commencent à traiter un système apprenant comme un partenaire social ? J’étudierai des capacités observables, comme respecter les tours de parole, résoudre un malentendu et reconnaître les limites d’autrui. La question est de savoir si un système peut apprendre à prendre part à des activités humaines tout en poursuivant son propre parcours d’apprentissage.

_État de la recherche, décembre 2026._
