Problématique :

La gestion actuelle des smart grids implique l’intervention de plusieurs intermédiaires et la rédactions de plusieurs contrats par des entités centrales qui ne procèdent pas d’une organisation cohérente de leurs prérogatives. La multiplication des auto-producteurs posent d’énormes problèmes aux réseaux de distributions traditionnels conçus de façon univoque. Ceci entraîne une lourdeur dans les interventions et des factures énergétiques encore élevées.

Solution proposé :

Pourquoi la blockchain dans le domaine des énergies et smart grid ? La possibilité d’automatiser la contractualisation, la réduction des intermédiaires et la gestion autonome de la distribution fait de la blockchain le système le mieux adapté. Ces réseaux qui combinent énergie renouvelable et économie de partage se multiplient et entament une transformation du paysage énergétique, tout en permettant de se réapproprier la production et la consommation d’énergie. La blockchain permet d’accompagner cette transformation en facilitant tous les mécanismes de production et de revente d’énergie, en créant de mini réseaux énergétiques distribués et scalables. Ainsi, l’utilisation des capteurs transmettant les informations à la blockchain et les smart contracts, qui régissent l’utilisation de l’énergie et la rémunération des producteurs, entame une vraie révolution dans ce secteur. On peut imaginer appliquer cela du plus petit smart grid à la plus grande smart city. La circulation de token, créées lors du lancement du projet, permettra des échanges de biens et services aussi bien au niveau local qu’au niveau internationale.

Objectif :

Apporter un moyen automatisée de distribution et redistribution, des productions et surplus d’énergie renouvelable dans un réseau (de type smart grid) et entre différents acteurs. Les consommateurs et producteurs posséderont une certaine quantité de token pour faire vivre le système.

Cas d’usage :

Le producteur Adam produit de l’électricité, consomme ce dont il a besoin et le surplus est vendu à Sonia via un smart contract (Adam et Sonia peuvent être aussi des bâtiments, des entreprises, des commerçants ou des maisons individuelles). Les capteurs indiquent à la blockchain la quantité produite et celle disponible par l’intermédiaire des Ledger. Il faudra veiller à ce que tous les acteurs du réseaux aient un accès équitable à la production.
L’utilisation du réseau entrainant des économies sur la facture d’énergie, permettra de financer les installation de production, d’améliorer l’efficacité énergétique des bâtiments et de profiter de biens et service payés par les jetons. Les commerçants, entreprises accédant au réseau devront proposer des biens et services en échange de jetons puisqu’ils sont aussi consomm’acteur et donc profitent du système et des économies sur leur facteur énergétique.




Technologie utilisée :

La blockchain Hyperledger Sawtooth est la plus adaptée au regard du use case, de consomm’acteur des énergies renouvelables. Smart Grid Token (SGT) est le token représentant un certaine quantité, d’énergie produite  mesurée en kWc (énergie produite par les appareils de productions (1 SGT = 10kWc)), divisible jusqu’à 0,01 SGT donc 0,01 SGT = 0,1kWc.

-Hyperledger : développer des smart contract régissant la distribution de l’électricité et déclenchant le paiement en utilisant des tokens (SGT).

-Consensus :Le protocole de consensus utilisé sera POET. Ce système est très peu énergivore, distribue le droit de valider les transactions de manière équitable et évite de concentrer le pouvoir de décision autour des acteurs possédant la pllus grande puissance de calcul ou à ceux possédant le plus de token. De plus, il permet un changement d’échelle interessant car la validation est plus rapides, on peut donc augmenter la quantité de transaction par seconde. Proof of Elapsed Time (PoET), un algorithme de consensus de style Nakamoto conçu pour être un protocole de production capable de prendre en charge de grandes populations de réseau. PoET s'appuie sur l'exécution sécurisée des instructions pour obtenir les avantages de mise à l'échelle d'un algorithme de consensus de style Nakamoto sans les inconvénients de consommation d'énergie de l'algorithme Proof of Work.

-Nœud : Il existe des nœuds validateurs et d’autres qui ne sont pas validateurs et tout le monde peut participer à valider les transactions.

-Capteurs : Ledger Origin Devkit infalsifiables, possédant une clé privé (de laquelle on tire une clé publique) unique, intégré à la blockchain. Avec la combinaison de la clé public et le numéro de l’appareil produisant l’électricité on authentifie la quantité d’énergie disponible produite par chacun des  systèmes de production et donc l’origine renouvelable.


Gouvernance :

Tokenization :
Si le projet entraîne une levée de fond et/ou créé un token, il est nécessaire de verrouiller la distribution de token au grand public.
Pour éviter que le projet soit mis à mal voici quelques précautions à prendre:
 1- Les fondateurs se partagent les token et une partie est libéré pour les usager de la plate forme. Ensuite la libération de la quantité possédé par les fondateurs est effectuée au bout d’un prédéfini à l’avance entre eux. Les tokens sont partagés entre tous les utilisateurs du réseaux et une certaine quantité aux investisseurs.
 2- Ils est impératif d’exiger un système multisig afin de maintenir un consensus entre les créateurs du système pour éviter une décision unilatérale et éviter l’enrichissement et l’effondrement du système.
 
Modalités d’accès :
-Permettre l’accès aux usagers et aux participants au réseau. 
-Création des identifiants, mot de passe et login de tous les users du logiciel. 
-Utiliser un gestionnaire de mot de passe afin d’éviter la hacking puisque la création des identifiants se fait au travers du logiciel. Il est donc primordial de réaliser cette étape soit sur un hard externe  non connecté à internet.

Clé privée :
-Création de la clé privée pour les usagers devrait se faire à travers un seed afin d’augmenter la sécurité et la pseudonymisation.
-Réaliser cette démarche sur hard wallet. Donc en dehors de tout support informatique connecté à internet.



RGPD :
-Le système permet de fait d’avoir un accès à toutes les informations par tous et elle ne permet aucune modification ou suppression des informations enregistrées dans les registres de la BC. 
-Il faut donc intégrer un message sur la plateforme informant l’usager de l’immuabilité et l’immutabilité des informations et que chacun est donc responsable des informations transmises sur le réseau. 
-Seule une bonne pseudonymisation permet une protection des personnes qui réalisent des transactions.
-Informer des démarches de réalisations de la clé privé au travers d’un hard wallet.

Fondateur :
CEO et développeur : Abdelhali FANOUNI
https://www.linkedin.com/in/abdelhali-fanouni/