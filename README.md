# Pergola IO (`pergolaio`) — Plugin Jeedom

Plugin Jeedom permettant de piloter en local (via l'API développeur HTTPS sur le port `8443` de la box Somfy TaHoma) l'orientation/ouverture des lames et l'éclairage LED d'une pergola io-homecontrol.

A noter que ce plugin peut permettre de tester tout simplement la connexion locale à une box TaHoma avant l'achat d'un plugin payant, voire de piloter des volets roulants Somfy IO. Je n'ai pas testé...

Mode Dark & mode Light

<img height="500" alt="image" src="https://philippemperso.github.io/pergolaio-docs/images/Template_dark.png" /> <img height="500" alt="image" src="https://philippemperso.github.io/pergolaio-docs/images/Template_light.png" />

## Configuration

Le mode développeur doit être activé sur la box TaHoma, et le token développeur doit être créé (voir documentation Somfy TaHoma sur le sujet).

Votre box TaHoma doit avoir une IP fixe sur votre réseau local. Le port local du démon ne doit être modifié uniquement si celui par défaut entre en conflit avec un autre démon.

<img height="500" alt="image" src="https://philippemperso.github.io/pergolaio-docs/images/Configuration.png" />

Une fois que vous avez saisi l'IP et le token développeur, vous pouvez tester la connexion avec la box.

Pensez à sauvegarder les modifications et à redémarrer le démon.

## Equipement

Le plugin est fourni avec un template que vous pouvez choisir de ne pas utiliser.

Vous allez devoir choisir les différents produits de votre pergola configurés dans la box TaHoma. Il est préférable d'identifier ces produits avec un nom pertinent afin de les retrouver simplement.

Cliquez sur le bouton "rafraichir" pour retrouver la liste de tous les produits.

<img height="500" alt="image" src="https://philippemperso.github.io/pergolaio-docs/images/Equipement.png" />

Il se peut que les commandes des lames de la pergola soient inversées dans la box TaHoma. Il suffit donc de choisir l'option "Inverser les lames" pour corriger ce défaut.
