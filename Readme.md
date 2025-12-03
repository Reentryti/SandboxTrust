# SecureJS Box - Extension navigateur de sandbox pour scripts web malveillants.

SecureJS Box est une extension de sécurité qui intercepte les scripts JS chargés dans les pages web et les exécute dans un sandbox locale isolé afin de détecter tout comportement suspect avant leur exécution dans la page. 
Cela permettre d'apporter une analyse comportementale en temps réel côté client.

## Objectifs
- Intercepter toute exécution de scripts JS dans le navigateur
- Exécuter les scripts dans un sandbox
- Observer leur comportement
- Appliquer des règles pour déterminer un score de criticité
- Bloquer, autoriser ou exécuter en mode restreint selon le verdict
- Offrir une analyse locale et compléte sans fuite de données

## Fonctionnalités 

## Architecture
- Content Script : interception compléte des scripts et requêtes d'exécution
- Backend Service Worker : orchestre l'analyse, décide du verdict
- Module Sandbox : environnement répliqué pour l'exécution des scripts 
- Analyse statique par patterns dangereux
- Analyse dynamique par tracking d'événements
- Verdict Engine
- Interface utilisateur:
    - Popup : rapport instantané 
    - Page d'options : logs, traces, règles
- Stockage par indexation
