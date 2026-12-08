# -Storcube-S1000-Pro---BMS
 Storcube S1000 Pro — BMS bloqué à 100 %, décharge impossible (retour d'expérience + procédure de réinitialisation)
Contexte
Appareil : Storcube S1000 Pro.
Installation : extérieur, température ambiante ~5 °C en hiver.
Symptôme apparu après une période froide.
Symptômes:
L'application affiche 100 % de charge en permanence.
Aucune décharge possible : la sortie DC ne débite pas, le micro-onduleur ne reçoit rien.
La télémétrie de puissance dans l'app reste à 0 W même quand une charge est branchée.
Aucun message d'erreur explicite dans l'application.
Redémarrages logiciels (app, bouton A/M) sans effet.
Cause probable
Protection basse température du BMS (LiFePO4 16S) qui reste verrouillée et ne se débloque pas automatiquement au retour à une température normale.
Le BMS semble bloqué dans un état "pleine charge / décharge inhibée", sans réveil automatique.
Procédure de réinitialisation qui a fonctionné
Remonter le pack à ~20 °C pendant une nuit (il était à ~5 °C dehors).
Ouvrir le capot supérieur (⚠️ hors garantie — à faire hors tension, PV et sortie DC déconnectés, attendre la décharge des condensateurs).
<img width="2268" height="4032" alt="PXL_20261208_114350855 MP" src="https://github.com/user-attachments/assets/1ce002cb-97b1-4ed4-ad51-64dc4d8e068e" />
Débrancher le connecteur de puissance en sortie du pack 16 cellules entre + et - (tension mesurée au multimètre : ~53 V pour 100%, cohérent avec un pack sain).
Appuyer sur le bouton de mise en marche A/M jusqu'à extinction des LEDs rouges sur la carte BMS (réinitialisation matérielle).
Rebrancher le connecteur de puissance.
Contrôler la tension de sortie au multimètre : ~53 V présent.
Décharge de contrôle avec une charge résistive (50 W ou 100W : par ex. 4 ampoules 12 V en série). La batterie descend sous 1000 Wh, configuré en sortie constante 100 W dans l'app 
pas d'indication de puissance dans l'app à ce stade (télémétrie pas encore recalée).
Reconnexion tel quel au microonduleur, attendre ~5 minutes : le débit de 100 W apparaît enfin dans l'app Android.
Remise en service complète (panneaux PV + MO) : charge et décharge OK.
Points à retenir
Ne pas se fier uniquement à l'app : elle peut afficher 100 % / 0 W alors que le pack est en protection.
La réinitialisation matérielle (coupure du connecteur de puissance + appui A/M) est nécessaire ; un simple redémarrage logiciel ne suffit pas.
Surveiller la température : en dessous de ~5–10 °C, le BMS LiFePO4 peut inhiber la décharge. Un caisson isolé ou un chauffage passif limite les blocages hivernaux.
La tension pack ~53 V (16S, ~3,3 V/cellule) confirme que le problème est logiciel/BMS, pas cellulaire.
Comportement du fabricant
StorCube ne documente pas cette procédure et, selon mon expérience, préfère rembourser le client plutôt que de corriger le firmware ou de publier une note technique.
Le défaut semble reproductible (lien avec la basse température, ruban chauffant HS?), ce qui plaide pour un correctif firmware simple : hystérésis de température + réveil automatique du BMS.
Appel à témoignages
Si vous avez rencontré le même blocage (100 % affiché, décharge impossible, surtout par temps froid) sur un S1000 / S1000 Pro, merci de le signaler ici : cela aidera à documenter le problème et, espérons-le, à obtenir une note technique ou un correctif de StorCube.
