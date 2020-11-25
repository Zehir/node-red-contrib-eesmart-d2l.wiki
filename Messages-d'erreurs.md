Liste des messages d'erreur

| Code  | Message | Description |
| ------------- | ------------- | ------------- |
| 0xA001 | Impossible de traiter les messages avec le topic 'XXX'. | Le topic attendu est 'd2l_update' et sa charge utile doit être les données envoyés par le D2L via une node tcp in. |
| 0xA002 |  |  |
| 0xA003 | L'ID du D2L ne correspond pas, reçu 'XXXX' and attendu 'YYYY'. | L'ID YYYY as été configuré mais le D2L s'est annoncé avec l'ID XXXX. Vérifiez qu'il ne manque pas un 0 au début de l'ID. |
| 0xA004 |  |  |
| 0xA005 | Impossible de lire la charge utile, il doit être au format 'Buffer' ou 'Base64 String'. | La charge utile doit être au format buffer ou une chaine de caractère en base 64. |
| 0xA006 | Impossible de lire les données, une partie des données est manquante. Essayez d'ajouter un noeud 'join' entre ce noeud et le noeud 'tcp in' pour créer un 'Buffer joining using an empty buffer with a timeout of 0.5 second'. | Le paquet était surement trop gros pour être envoyé en une seule fois et il as été découpé en 2 messages ou plus. Dans ce cas un noeud 'join' peut être utilisé pour les recollés. |
| 0xA007 |  |  |
| 0xB001 | Impossible de lire la charge utile. | Une erreur inconnue s'est produite. |
| 0xB002 | Impossible de décoder le format JSON | La charge utile n'était pas au format JSON. |
| 0xB003 | Impossible de lire la charge utile, sa taille est de 0. | Il n'y as pas de données à lire. |
| 0xC001 | Le mode par défaut n'est pas supporté pour la TIC STANDARD, veuillez utiliser le mode 'Raw data array'. | Un support est prévu prochainement. |
| 0xFFFF |  |  |
