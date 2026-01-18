# Gestion de la présence / absence

- [Gestion de la présence / absence](#gestion-de-la-présence--absence)
  - [Configurer la présence (ou l'absence)](#configurer-la-présence-ou-labsence)
  - [Température d'absence générale](#température-dabsence-générale)
  - [Priorité des températures](#priorité-des-températures)

## Configurer la présence (ou l'absence)

Si cette fonction est sélectionnée, elle vous permet de modifier dynamiquement la température des préréglages du thermostat lorsqu'une présence (ou absence) est détectée. Pour cela, vous devez configurer la température qui sera utilisée pour chaque préréglage lorsque la présence est désactivée. Lorsque le capteur de présence s'éteint, ces températures seront utilisées. Lorsqu'il se rallume, la température "normale" configurée pour le préréglage est utilisée. Voir [gestion des préréglages](feature-presets.md).

Pour configurer la présence remplissez ce formulaire :

![image](images/config-presence.png)

Pour cela, vous devez simplement configurer un **capteur d'occupation** dont l'état doit être 'on' ou 'home' si quelqu'un est présent ou 'off' ou 'not_home' sinon,

Les températures sont configurées dans les entités de l'équipement correspondant à votre _VTherm_ (Paramètres/Intégration/Versatile Thermostat/le vtherm)

## Température d'absence générale

En plus des températures d'absence spécifiques aux préréglages (eco_away, comfort_away, etc.), vous pouvez configurer une **température d'absence générale** (`away_temp`) qui sert de solution de secours lorsqu'une absence est détectée mais qu'aucun préréglage n'est actif (mode manuel).

Ceci est particulièrement utile lorsque :
- Vous voulez une température cohérente pendant l'absence, quel que soit le préréglage actif
- Vous utilisez le contrôle manuel de la température mais souhaitez toujours des économies d'énergie en cas d'absence
- Vous voulez une température d'absence simple sans gérer plusieurs températures préréglage-absence

**Configuration :**
- Le paramètre `away_temp` peut être configuré lors de l'étape de configuration de la présence
- Il est optionnel - s'il n'est pas configuré, le thermostat maintiendra la température actuelle en cas d'absence en mode manuel
- La valeur peut être ajustée après la configuration via une entité number : `number.<nom_vtherm>_away_temp`

**Configuration centrale :**
- Si vous utilisez la configuration centrale de présence, le `away_temp` est configuré de manière centralisée et hérité par tous les thermostats
- Les thermostats individuels utilisant la configuration centrale n'auront pas leur propre entité number `away_temp`

## Priorité des températures

Lorsqu'une absence est détectée, le thermostat applique les températures dans l'ordre de priorité suivant :

1. **Température d'absence spécifique au préréglage** (priorité la plus élevée) : Si un préréglage est actif (eco, comfort, boost), la température préréglage-absence correspondante est utilisée (par exemple, `eco_away_temp`, `comfort_away_temp`)
2. **Température d'absence générale** : Si aucun préréglage n'est actif (mode manuel) et que `away_temp` est configuré, cette température est utilisée
3. **Température actuelle** (priorité la plus basse) : Si aucun préréglage n'est actif et que `away_temp` n'est pas configuré, la température cible actuelle est maintenue

**Exemples :**
- Thermostat en préréglage ECO + absence détectée → utilise `eco_away_temp` (16°C)
- Thermostat en mode manuel (22°C) + absence détectée + `away_temp` configuré (15°C) → utilise `away_temp` (15°C)
- Thermostat en mode manuel (22°C) + absence détectée + `away_temp` non configuré → conserve la température actuelle (22°C)

Ce système de priorité garantit que les températures spécifiques aux préréglages ont toujours la priorité, tandis que la température d'absence générale fournit une valeur par défaut raisonnable pour le mode manuel.

ATTENTION : les groupes de personnes ne fonctionnent pas en tant que capteur de présence. Ils ne sont pas reconnus comme un capteur de présence. Vous devez utiliser, un template comme décrit ici [Utilisation d'un groupe de personnes comme capteur de présence](troubleshooting.md#utilisation-dun-groupe-de-personnes-comme-capteur-de-présence).

> ![Astuce](images/tips.png) _*Notes*_
>
> 1. le changement de température est immédiat et se répercute sur le volet avant. Le calcul prendra en compte la nouvelle température cible au prochain calcul du cycle,
> 2. vous pouvez utiliser le capteur direct person.xxxx ou un groupe de capteurs de Home Assistant. Le capteur de présence gère les états ``on`` ou ``home`` comme présents et les états ``off`` ou ``not_home`` comme absents.
> 3. pour pré-chauffer votre logement alors que tout le monde est absent, vous pouvez ajouter une entité de type `input_boolean` dans votre groupe de personne. Si vous passez cet `input_boolean` sur 'On' alors le capteur de présence sera forcé sur 'On' et les presets avec présence seront utilisés. Vous pouvez aussi positionner cet `input_boolean` sur 'On' via une automatisation par exemple lorsque vous quittez une zone pour lancer le préchauffage de votre logement.
