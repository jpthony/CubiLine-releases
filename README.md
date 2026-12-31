# CubiLine

<p align="center"><img src="docs/cubi.png" width="230" alt="Cubi, le cube compagnon bleu, avec le badge Écran 1 et une bulle : « 3 h 12 actives aujourd'hui. En ce moment : Visual Studio Code »"></p>

Feuille de temps automatique pour Windows : CubiLine relève la fenêtre active, trace ta journée sur une frise et la découpe en tâches avec l'IA. Avec Cubi, un cube compagnon qui se transforme en bille.

## Télécharger

👉 **[Dernière version](https://github.com/jpthony/CubiLine-releases/releases/latest)** : télécharge `CubiLine-Setup-x.y.z.exe` et lance-le.

L'application n'est pas signée : si Windows affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires** puis **Exécuter quand même**.

## Aperçu

**La journée sur une frise**, écran par écran, avec le temps passé par application.

![Frise de la journée : 7 h 43 actives de 08:32 à 17:38, réparties sur l'écran 1 et l'écran 2, avec les totaux par application](docs/journee.png)

**Les tâches du jour**, proposées par l'IA à partir de ta journée, modifiables à la main.

![Tableau des tâches du jour avec projet, horaires, minutes et détail, total 7 h 43](docs/taches.png)

**Le rapport** sur la semaine ou le mois, par projet, exportable en CSV ou en PDF.

![Rapport de novembre : 177 h 48 sur 21 jours, réparties par projet avec leur part](docs/rapport.png)

## Brancher une IA (facultatif)

L'IA sert à découper la journée en tâches et à répondre aux questions posées à Cubi. Sans elle, tout le reste fonctionne. Au choix, dans **Réglages → IA & projets** :

- **Claude Code** (par défaut, avec un compte Claude) : s'il n'est pas installé ou pas connecté, CubiLine le détecte et te propose de lancer l'installateur officiel puis la connexion, sans droits administrateur.
- **Une API compatible OpenAI** : Ollama ou LM Studio en local, OpenAI, Mistral…

![Réglages, onglet IA & projets : « Claude Code n'est pas installé » et le bouton Installer Claude Code](docs/reglages-ia.png)

Pour l'analyse, les noms des applications et les titres des fenêtres de la journée sont envoyés à l'IA choisie. Avec un modèle local, rien ne sort du PC.

## Mises à jour

CubiLine vérifie toute seule les nouvelles versions publiées ici (au démarrage puis toutes les 6 heures), les télécharge et propose de redémarrer pour les installer. Vérification manuelle : clic droit sur l'icône CubiLine de la zone de notification, puis **Vérifier les mises à jour**.

Ce dépôt ne contient que les versions publiées, pas le code source.

---

<p align="center">Conçu et développé par <b>JiPé</b> · © 2026 JiPé<br><br><a href="https://buymeacoffee.com/jpthony"><img src="docs/bmc-button.png" alt="Buy Me a Coffee" height="40"></a></p>
