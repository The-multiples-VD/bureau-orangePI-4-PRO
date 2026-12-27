# bureau-orangePI-4-PRO

PROJET  MISE EN ROUTE DU ORANGE PI 4 PRO


Contexte :
Je voulais une alternative beaucoup moins cher que les raperbery pi pour plus au moins les meme performance. J’ai alors trouver l’orange pi 4 pro sur aliexpress pour 60€ environ.
Il a 6Go de ram drr 5 un npu et un gpu, cela dit, l’os proposer par le vendeur ne profite pas de l’acélération graphique sur le bureau ni dans les application, en revanche le npu lui fonctionne.

J’ai tester la version « blluseye »,  « bookwom », et « trixie » en 1.0.8 mais cela ne régler pas les problème de fluidité.
Je peut également relever les température relativement élever sur les composent tel que la ram le cpu le npu et le gpu. 65°C en moyenne sur bureaux sans utiliser de dissipation thermique passive ou active, la carte est toujours a nue. De plus les redémarages font planter les distribution au chargement.

Celon chat gpt sa serait du au manque des driver nécessaire au bon fonctionnement du gpu alors c’est le cpu qui prend le relais pour générée l’environnement graphique.


Alors mon attention se porte vers les projet communautaire pour avoir mon environnement graphique, il se trouve sur git hub.

Matérielle :
    • orange pi 4 pro 6Go V1.3.2
    • carte sd 128Go U3
    • chargeur samsung de 25W en type C

Les amélioration prévue :
    • modéliser un boîtier pour accueillir l’orange PI 4 PRO et un ventilateur de 40mm avec des dissipateurs passif. 
    • Utiliser un module emmc de 64Go pour remplacer la carte sd  

But intermédiaire :
    • avoir un micro ordinateur fluide pour de la bureautique 

But final :
    • faire tourner une ia locale capable de nous répondre oralement et d’interagir sur les appareil du réseau dans les mesure de la puissance de calcule disponible 
