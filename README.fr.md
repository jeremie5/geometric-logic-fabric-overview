# Geometric Logic Fabric

[Read in English](README.md)

**Recherche indépendante en systèmes informatiques par Jérémie Fréreault**

Un système informatique peut-il apprendre par l’expérience, conserver ses acquis et s’adapter quand son environnement change ? J’ai lancé Geometric Logic Fabric (GLF) pour explorer cette question en commençant par une autre, plus précise. Est-ce qu’organiser les calculs selon des relations spatiales apporte un avantage face à des solutions bien optimisées ?

GLF explore un substrat de calcul événementiel organisé dans l’espace et composé de sites de traitement locaux interconnectés. Le projet étudie comment l’apprentissage local, la plasticité structurelle et les interactions entre ces sites peuvent produire des comportements adaptatifs qui se maintiennent dans le temps.

## Jalons

### Du prototype reproductible à l’apprentissage

- **Un prototype au comportement reproductible.** Deux implémentations indépendantes ont reproduit le même comportement dans la suite de tests examinée, y compris lors d’une reprise à partir d’un état sauvegardé. C’était une base solide pour comparer les performances.
- **La première hypothèse de performance a été réfutée.** GLF a été plus lent que la meilleure solution de référence admissible dans toutes les configurations testées lors d’une étude préenregistrée sur processeur, avec un seul fil d’exécution. Ce résultat a clos cette première hypothèse et réorienté la recherche vers ce que le système pouvait apprendre et retenir.
- **Un résultat d’apprentissage ciblé s’est confirmé.** Dans une expérience menée sur des cas réservés à l’évaluation, un prototype ultérieur a appris à relier une rétroaction différée à une action antérieure. Les méthodes de référence à base de graphes et de files d’attente ont donné exactement les mêmes résultats. Le comportement est établi et la question d’un avantage géométrique reste ouverte.

### Apprendre par l’interaction

- **Un système a appris à vérifier un indice avant d’agir.** Dans une recherche de nourriture simulée, il a appris à consulter un signal visuel quand cette vérification coûtait peu, et à choisir directement un plateau quand elle coûtait davantage. Toutes les configurations à faible coût ont satisfait au critère, contre 25 % dans la comparaison initiale.
- **Un trajet appris s’est transposé à un corridor inédit.** En partant sans réponse motrice apprise, le système a acquis un trajet dans une pièce simulée. Après s’être exercé à deux distances, il a aussi franchi un corridor d’une longueur inconnue dans toutes les configurations testées. Les règles d’interprétation du signal visuel étaient fournies.
- **Une habileté a été retrouvée après un changement du câblage moteur.** Au cours d’une simulation continue, le système a retrouvé sa capacité à atteindre sa cible sans redémarrage, dans toutes les configurations testées pour les deux changements de câblage. Le système de comparaison, qui conservait ses anciennes correspondances motrices, n’y est parvenu dans aucun de ces cas.
- **L’assemblage a révélé une limite à la généralisation.** Tous les systèmes entraînés ont inséré la pièce dans le mauvais sens lors de leur première rencontre avec une combinaison inédite de pièce et de logement, y compris ceux qui avaient maîtrisé toutes les combinaisons sur lesquelles ils s’étaient exercés.
- **Des trajets de communication plus courts ont coïncidé avec un coût d’assemblage plus élevé.** En simulation, une même disposition a réduit d’environ moitié le trafic d’une partie du calcul, tant pour le tri que pour l’assemblage. Le trafic total a baissé pour le tri et augmenté de 28 % pour l’assemblage. Ces deux résultats montrent l’intérêt de mesurer le coût de la tâche entière.

### Apprendre avec un partenaire

- **Une stratégie de recherche d’aide s’est transposée à de nouvelles configurations.** En simulation, la même règle de recherche a réussi dans tous les cas réalisables réservés à l’évaluation. La méthode de référence fixe a échoué chaque fois qu’il fallait chercher au-delà des options initiales. Les deux méthodes ont échoué quand aucun trajet utilisable n’était disponible.
- **Certains systèmes sont devenus interdépendants.** Dans une simulation où chacun devait atteindre une cible, 12,5 % des paires entraînées ensemble ont conservé une réponse coopérative qui leur a permis d’atteindre les deux cibles. Dans ces paires, les deux partenaires ont échoué lors des essais individuels.
- **L’environnement a servi de mémoire partagée.** Dans une autre simulation, un système a laissé une marque que l’autre pouvait lire après la disparition du signal initial. Environ 88 % des paires ont appris une convention commune et l’ont utilisée pour trier des objets. Aucune paire des groupes témoins n’a satisfait au critère.
- **Des partenaires ont appris des rôles complémentaires.** Dans une tâche de levage simulée, aucun rôle ne leur avait été attribué au départ. Lors d’une expérience de suivi où la fréquence des rétroactions positives était la même, environ 94 % des paires ont appris à se répartir les rôles quand la rétroaction dépendait du levage commun, contre 13 % quand elle en était indépendante.
- **La coopération s’est étendue à des partenaires inconnus.** Dans un autre essai, des systèmes qui avaient déjà réussi la tâche se sont exercés avec un nouvel indice sur l’action de leur partenaire. Tous ont ensuite coopéré avec des partenaires inconnus des deux types étudiés et conservé leur capacité à travailler avec leur partenaire d’origine.

### Conserver les acquis

- **Des habiletés peu sollicitées ont persisté après une période sans pratique.** Dans une tâche simulée où il fallait atteindre des cibles, le système a atteint toutes les cibles dès la première reprise des mouvements délaissés. Le système de comparaison, qui ne protégeait pas les acquis inutilisés, les a toutes ratées. Une représentation classique a reproduit le résultat positif.
- **Deux habiletés ont persisté après le retrait du soutien initial.** En simulation, le système a appris deux tâches de manipulation et a conservé ses acquis en poursuivant la pratique. Sur une nouvelle séquence de test, environ 73 % des cas ont satisfait au critère pour les deux habiletés avec un soutien initial, contre 6 % sans ce soutien. Ces gains ont exigé davantage de mouvements simulés et concernent les tâches étudiées.

## Les travaux qui situent GLF

Le calcul amorphe a montré comment des interactions locales peuvent produire un comportement coordonné. GraphPulse a illustré l’intérêt de l’exécution événementielle pour le traitement de graphes. Des travaux comme e-prop ont montré que des réseaux récurrents de neurones impulsionnels peuvent apprendre en ligne à partir d’une rétroaction différée. [Amorphous Computing](https://groups.csail.mit.edu/mac/projects/amorphous/papers/aim1665.pdf) · [GraphPulse](https://www.cs.ucr.edu/~gupta/research/Publications/Comp/graphpulse2020.pdf) · [e-prop](https://www.nature.com/articles/s41467-020-17236-y)

La coordination par modification d’un environnement partagé a déjà été étudiée dans des modèles de construction distribuée. L’expérience de GLF posait une question plus précise. Deux systèmes peuvent-ils apprendre une convention commune pour interpréter une marque après la disparition du signal initial ? [Coordination in Distributed Building](https://pubmed.ncbi.nlm.nih.gov/17758813/)

GLF cherche à savoir si une organisation spatiale du calcul apporte un gain une fois le coût total pris en compte, et si les acquis résistent aux changements de l’environnement. La comparaison sur processeur a répondu à la première question pour un prototype et une famille de charges de travail. Les résultats montrent une rétention des acquis, un transfert limité et une capacité de coopération dans des simulations précises. Un avantage général sur les approches classiques et le transfert entre différents types de tâches restent à établir.

## Prochaine étape

Dans la dernière comparaison terminée, modifier la vitesse de réponse a changé le temps écoulé dans chaque comparaison appariée, tout en préservant les acquis de chaque système. Ces environnements attendaient encore que le système agisse. La prochaine expérience étudiera ce qui se passe quand une occasion d’agir peut expirer d’elle-même, et si accélérer une action réduit de façon répétée les occasions d’exercer l’autre. Les performances matérielles et la consommation d’énergie restent à évaluer.

## Méthode de recherche

Je veux passer d’expériences courtes, réglées au cas par cas, à un environnement simulé persistant où le système peut continuer à apprendre par l’interaction. Ses actions devraient avoir des conséquences qui comptent par la suite. Au fil du temps, il devrait pouvoir s’appuyer sur ses acquis avec moins de corrections imposées de l’extérieur.

Les expériences contrôlées resteront nécessaires pour établir ce que le système a appris. Pour chaque nouvelle capacité, je définirai les critères de réussite et d’échec, je ferai la comparaison avec des solutions de référence crédibles et je vérifierai si le comportement persiste après le retrait du soutien. J’évaluerai le transfert à des tâches inédites et rendrai compte des coûts, des échecs et des résultats à égalité.

## Fil directeur à long terme

La progression que je souhaite explorer commence par des objectifs simples avec des ressources limitées. Elle mène ensuite à l’utilisation de nouveaux outils, au suivi d’objets qui ne sont plus visibles, puis à la communication et à la coopération. Le jeu, la musique et les activités créatives pourraient un jour servir à vérifier si les acquis se transfèrent à des situations plus ouvertes.

Avant d’introduire des interactions sociales, je veux déterminer quelles expériences sont appropriées, quels garde-fous et critères d’arrêt prévoir, et comment l’écart entre le temps simulé et le rythme humain pourrait influer sur les échanges. Quelles responsabilités assumons-nous à partir du moment où des personnes commencent à traiter un système apprenant comme un partenaire social ? J’étudierai des capacités observables, comme respecter les tours de parole, résoudre un malentendu et reconnaître les limites d’autrui. La question est de savoir si un système peut apprendre à prendre part à des activités humaines tout en poursuivant son propre parcours d’apprentissage.

_État de la recherche, décembre 2026._
