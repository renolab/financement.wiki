## Principes clés

### Définition du projet

Un Guichet unique de financement est un **service public ou public/privé** qui centralise les demandes de financement effectuées par les **tiers de confiance agréés** pour le compte des **bénéficiaires**. Le Guichet unique propose un **parcours unique d'instruction** des demandes de financement qui garantit leur **cohérence** au regard des doctrines réglementaires en vigueur (CEE/MPR) et de la **lutte contre la fraude**.

Le Guichet unique est donc une **couche d'abstraction** qui absorbe le complexité technique, administrative et réglementaire des mécanismes de financement à la rénovation énergétique, pour répondre aux **besoins des usagers** pour:

1. Réduire le reste à charge par l'obtention de primes
2. Financer le reste à charge

### Publics concernés

Le Guichet unique s'adresse à l'ensemble des intervenants du parcours de financement des travaux:
- Usagers maître d'ouvrage
- Professionnels
- Accompagnateurs
- Financeurs

### Pourquoi un Guichet unique du financement ?

Prenons l'exemple d'un usager qui effectue une demande de financement par l'intermédiaire d'un tiers de confiance (un accompagnateur). En fonction de la nature de ses travaux, le parcours de financement suppose l'intervention de l'ensemble des financeurs de la rénovation énergétique - opérateurs CEE en concurrence, Anah et le cas échéant, la collectivité locale.

**Un parcours « spaghetti » de financement**

````mermaid
flowchart TD
    tiers_confiance_A["👋 Tiers de confiance A"]
    tiers_confiance_B["👋 Tiers de confiance B"]
    tiers_confiance_C["👋 Tiers de confiance C"]
    operateur_cee_A["🪙 Opérateur CEE A"]
    operateur_cee_B["🪙 Opérateur CEE B"]
    operateur_cee_C["🪙 Opérateur CEE C"]
    anah["🪙 Anah"]
    usager["🤔 Usager"]

    usager -.-> tiers_confiance_A
    usager -.-> tiers_confiance_B
    usager -.-> tiers_confiance_C

    tiers_confiance_A -.-> operateur_cee_A
    tiers_confiance_A -.-> operateur_cee_B
    tiers_confiance_A -.-> operateur_cee_C
    tiers_confiance_B -.-> operateur_cee_A
    tiers_confiance_B -.-> operateur_cee_B
    tiers_confiance_B -.-> operateur_cee_C
    tiers_confiance_C -.-> operateur_cee_A
    tiers_confiance_C -.-> operateur_cee_B
    tiers_confiance_C -.-> operateur_cee_C

    tiers_confiance_A --> anah
    tiers_confiance_B --> anah
    tiers_confiance_C --> anah
````

**Un parcours « unique » de financement**

````mermaid
flowchart TD
    tiers_confiance_A["👋 Tiers de confiance A"]
    tiers_confiance_B["👋 Tiers de confiance B"]
    tiers_confiance_C["👋 Tiers de confiance C"]
    operateur_cee_A["🪙 Opérateur CEE A"]
    operateur_cee_B["🪙 Opérateur CEE B"]
    operateur_cee_C["🪙 Opérateur CEE C"]
    anah["🪙 Anah"]
    Guichet_unique["🏛️ Guichet unique"]
    usager["🤔 Usager"]

    usager -.-> tiers_confiance_A
    usager -.-> tiers_confiance_B
    usager -.-> tiers_confiance_C
    tiers_confiance_A <--> Guichet_unique
    tiers_confiance_B <--> Guichet_unique
    tiers_confiance_C <--> Guichet_unique
    Guichet_unique <--> operateur_cee_A
    Guichet_unique <--> operateur_cee_B
    Guichet_unique <--> operateur_cee_C
    Guichet_unique <--> anah
````

### Quels services ?

- Élaboration d'un plan de financement intégrant:
    - Une estimation haute et basse du coût des travaux
    - Une estimation des aides par catégorie de ménage
    - Une estimation de reste à charge
- Instruction d'une demande d'aide au financement

D'autres services de financement du reste à charge sont à l'étude.

### Comment ça marche(rait) ?

Un parcours de financement doit répondre aux besoins métiers suivants:

- Identifier et authentifier le bénéficiaire
- Identifier et authentifier le professionnel assurant la réalisation des travaux
- Vérifier l'éligibilité du bénéficiaire, y compris au regard de sa situation fiscale
- Vérifier l'éligibilité du professionnel assurant la réalisation des travaux
- Vérifier l'éligibilité des travaux envisagés
- Vérifier la conformité des travaux réalisés
- Certifier et garantir le montant des aides financières
- Centraliser les informations permettant de suivre et contrôler une demande

Dans le cadre d'une demande **d'aide au financement**, voici une syhtèse des échanges entre les parties prenantes.

```mermaid
sequenceDiagram
    Usager->>Tiers de confiance: Comment financer ma rénovation énergétique ?
    Tiers de confiance->>Usager: Je m'en occupe
    Tiers de confiance->>Guichet unique: Voici un projet de travaux, quel serait le montant des aides disponibles ?
    Guichet unique->>Tiers de confiance: Sur la base des informations transmises, voici un plan de financement comprenant le montant des aides disponibles
    Tiers de confiance->>Usager: Voici un plan de financement retravaillé
    Usager->>Tiers de confiance: On y va
    Tiers de confiance->>Guichet unique: Je veux créer un nouveau dossier d'aide financière
    Guichet unique->>Tiers de confiance: OK, votre dossier est sauvegardé
    Tiers de confiance->>Guichet unique: Mon client est d'accord, je demande une aide au financement
    Guichet unique->>Tiers de confiance: OK, votre client a été informé d'une demande d'aide au financement
    Guichet unique->>Usager: Nous avons reçu une demande d'aide au financement, donnez-vous votre accord ?
    Usager->>Guichet unique: Oui
    Guichet unique->>Usager: Merci, pouvez-vous également confirmer la situation fiscale de votre foyer ?
    Usager->>Guichet unique: Oui, voici les informations fiscales de mon foyer
    Guichet unique->>Usager: Merci, voici votre plan de financement à jour
    Guichet unique->>Financeur: Nous avons une demande d'aide au financement, acceptez-vous cette demande ?
    Financeur->>Guichet unique: Oui
    Guichet unique->>Usager: Votre dossier a été accepté
    Guichet unique->>Tiers de confiance: Votre dossier a été accepté, vous pouvez décrire les travaux engagés
    Tiers de confiance->>Guichet unique: Voici la description des travaux engagés
    Guichet unique->>Usager: Pouvez-vous nous confirmer les travaux engagés ?
    Usager->>Guichet unique: Je confirme que ces travaux ont bien été engagés
    Guichet unique->>Professionnel: Pouvez-vous nous confirmer les travaux engagés ?
    Professionnel->>Guichet unique: Je confirme que ces travaux ont bien été engagés
    Guichet unique->>Tiers de confiance: Votre dossier est en attente de réception des travaux
    Tiers de confiance->>Guichet unique: Voici la description des travaux réalisés
    Guichet unique->>Usager: Pouvez-vous nous confirmer les travaux réalisés ?
    Usager->>Guichet unique: Je confirme que ces travaux ont bien été réalisés
    Guichet unique->>Professionnel: Pouvez-vous nous confirmer les travaux réalisés ?
    Professionnel->>Guichet unique: Je confirme que ces travaux ont bien été réalisés
    Guichet unique->>Tiers de confiance: Votre dossier est en attente de demande de paiement
    Tiers de confiance->>Guichet unique: Je demande de versement des aides au financement
    Guichet unique->>Financeur: Le dossier peut être payé
    Financeur->>Guichet unique: OK, le paiement des aides a été effectué
    Guichet unique->>Tiers de confiance: Vos aides ont été versées
```

### Textes de référence

**MaPrimeRénov'**

- [Arrêté du 14 janvier 2020 relatif à la prime de transition énergétique](https://www.legifrance.gouv.fr/loda/id/JORFTEXT000041400376)
- [Arrêté du 24 mai 2013 relatif aux plafonds de ressources applicables à certains bénéficiaires des subventions de l'Agence nationale de l'habitat](https://www.legifrance.gouv.fr/loda/id/JORFTEXT000027481142/)
- [Arrêté du 17 novembre 2020 relatif aux caractéristiques techniques et modalités de réalisation des travaux et prestations dont les dépenses sont éligibles à la prime de transition énergétique](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000042532442)
- [Décret n° 2020-26 du 14 janvier 2020 relatif à la prime de transition énergétique](https://www.legifrance.gouv.fr/loda/id/JORFTEXT000041400291)
- [Site internet de l'Agence nationale de l'habitat](https://www.anah.fr/proprietaires/proprietaires-occupants/les-conditions-de-ressources/)
- [Site internet de l'ANAH](https://www.anah.fr/proprietaires/proprietaires-occupants/etre-mieux-chauffe-avec-maprimerenov/)

**Certificats d'Economies d'Energie**

- [Arrêté du 29 décembre 2014 relatif aux modalités d'application du dispositif des certificats d'économies d'énergie](https://www.legifrance.gouv.fr/loda/id/JORFTEXT000030001603/)
- [Arrêté du 22 décembre 2014 définissant les opérations standardisées d'économies d'énergie](https://www.legifrance.gouv.fr/loda/id/JORFTEXT000029953752/)

**Eco-prêt à taux zéro**

- [Code de la construction et de l'habitation : Chapitre IX : Avance remboursable sans intérêt destinée au financement de travaux de rénovation afin d'améliorer la performance énergétique des logements anciens](https://www.legifrance.gouv.fr/codes/section_lc/LEGITEXT000006074096/LEGISCTA000020460912)
- [Arrêté du 30 mars 2009 relatif aux conditions d'application de dispositions concernant les avances remboursables sans intérêt destinées au financement de travaux de rénovation afin d'améliorer la performance énergétique des logements anciens](https://www.legifrance.gouv.fr/loda/id/JORFTEXT000020459597/)

## Partis pris

### La cuillère n'existe pas

Nos premières réflexions sur la définition de ce projet ont essayé de composer avec l'existant. Cette approche à révélé des incompatibilités majeurs entre les doctrines réglementaires et techniques des mécanismes de financement de la rénovation énergétique, et les objectifs poursuivis par le projet d'un Guichet unique:

- Un parcours standardisé d'instruction des demandes de financement est rapidement polué par les redondances et spécificités des réglementations sous-jacentes (défaut d'hamronisation des doctrines réglementaires)

- Une partie du financement des travaux étant distribuée par des acteurs privés - délégataires et obligés des CEE - l'objectif de centralisation des flux financiers ne peut être atteint

- Les aides publiques étant distribuées par l'Anah, un Guichet unique ne peut voir le jour qu'avec son concours actif

- Une partie de la complexité de l'instruction des demandes de financement relève de mécanismes externes comme le contrôle des opérations ou leur valorisation au titre du dispositif des CEE

Pour contourner ces contraintes et limites, nous avons simplement fait le choix de ne pas les prendre en considération en phase de conception afin de proposer un service le plus cohérent possible avec les objectifs fixés. Les incompatibilité avec l'existant sont cependant recensées, et des propositions d'adaptation seront formulées pour permettre le déploiement du projet.

### Une aide est une aide

Pour les usagers - bénéficiaire, accompagnateur ou professionnel - différencier les aides financières n'apporte aucune valeur ajoutée. MaPrimeRénov', Prime CEE, Prime locale, Habiter mieux sont des termes techniques qui visent à identifier le contexte réglementaire des différentes aides.

Si un Guichet unique de financement se doit d'intégrer les différentes complexités reglementaires qui encadrent les services dont il à recours, l'information transmise aux usagers est simplifiée pour répondre au besoin d'usage. Dans un contexte usager, on parlera par conséquent d'instruction des demandes d'aides au financement, de plan de financement ou de synthèse d'aide au financement.
