Liste des messages d'erreur

| Code  | Message | Description |
| ------------- | ------------- | ------------- |
| 0xA001 | Impossible de traiter les messages avec le topic 'XXX'. | Le topic attendu est 'd2l_update' et sa charge utile doit être les données envoyés par le D2L via une node tcp in. |
| 0xA002 | L'ID du D2L ne correspond pas, reçu 'XXXX' and attendu 'YYYY'. | L'ID YYYY as été configuré mais le D2L s'est annoncé avec l'ID XXXX. Vérifiez qu'il ne manque pas un 0 au début de l'ID. |
| 0xA003 | Impossible de lire les données, la somme de contrôle est invalide. Veuillez vérifier les clés. | Vérifiez que vous utilisez bien les clés 'cle_communication_applicative (hex)' et 'iv (hex)' |
| 0xA004 | Type de charge utile inconnue, reçu 'XXXX' et attend '3' ou '5'. Merci d'ouvrir une issue sur GitHub. | Il existe aussi le type 1, voir [#1](https://github.com/Zehir/node-red-contrib-eesmart-d2l/issues/1). Il existe probablement d'autres valeurs non documentés. |
| 0xA005 | Impossible de lire la charge utile, il doit être au format 'Buffer' ou 'Base64 String'. | La charge utile doit être au format buffer ou une chaine de caractère en base 64. |
| 0xA006 | Impossible de lire les données, une partie des données est manquante. Essayez d'ajouter un noeud 'join' entre ce noeud et le noeud 'tcp in' pour créer un 'Buffer joining using an empty buffer with a timeout of 0.5 second'. | Le paquet était surement trop gros pour être envoyé en une seule fois et il as été découpé en 2 messages ou plus. Dans ce cas un noeud 'join' peut être utilisé pour les recollés. |
| 0xA007 | Le D2L fait une demande de mise à jour logicielle. eeSmart ne nous as pas donné la documentation pour traiter ces demandes. Voir [#1](https://github.com/Zehir/node-red-contrib-eesmart-d2l/issues/1). | La seule alternative actuellement est de connecter le D2L sur leurs serveur consoSpy pour qu'il récupère sa mise à jour. |
| 0xB001 | Impossible de lire la charge utile. | Une erreur inconnue s'est produite. |
| 0xB002 | Impossible de décoder le format JSON | La charge utile n'était pas au format JSON. |
| 0xB003 | Impossible de lire la charge utile, sa taille est de 0. | Il n'y as pas de données à lire. |
| 0xC001 | Le mode par défaut n'est pas supporté pour la TIC STANDARD, veuillez utiliser le mode 'Raw data array'. | Un support est prévu prochainement. |
| 0xFFFF | Impossible de traiter les messages de type réponse. Merci d'ouvrir une issue sur GitHub si ce message as été envoyé par le D2L. | Ceci ne devrait pas arriver. |
