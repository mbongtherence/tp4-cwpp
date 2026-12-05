# TP4 – Du CSPM au CWPP : protéger un stockage infonuagique

## Partie A – Configuration de la sécurité

### Q1 – Configuration de Defender for Storage

J'ai créé un groupe de ressources nommé `rg-cwpp-tm` dans la région Canada Central. J'ai créé un compte de stockage Azure nommé `cwpptm2026` et un conteneur privé nommé `depot-fournisseurs`.

J'ai activé Microsoft Defender for Storage sur le compte de stockage uniquement. J'ai également activé l'analyse des logiciels malveillants lors du téléversement des fichiers (*On-upload malware scanning*).

La limite demandée était de 1 Go par mois. Toutefois, le portail Azure imposait un minimum de 10 Go. J'ai donc utilisé la valeur minimale autorisée de 10 Go.

![Capture Q1 – Configuration de Defender for Storage](Q1.png)
### Q2 – Portée de la protection

J'ai activé Defender for Storage sur une seule ressource, soit le compte de stockage `cwpptm2026`, et non sur tout l'abonnement Azure.

Pour une PME, une protection à l'échelle de l'abonnement pourrait être intéressante si plusieurs comptes de stockage contiennent des données importantes. Elle permettrait d'avoir une protection plus uniforme. Cependant, elle pourrait entraîner des coûts supplémentaires.

## Partie B – Test de détection

### Q3 – Résultat de l'analyse

J'ai créé et téléversé un fichier de test EICAR nommé `facture-fournisseur.txt` dans le conteneur `depot-fournisseurs`.

Après l'analyse, les métadonnées du fichier indiquaient :

- Malware Scanning scan result : **Malicious**
- Malware Scanning scan time UTC : **2026-12-05 00:04:20Z**

Le fichier EICAR a donc été détecté comme malveillant.

J'ai également téléversé un fichier normal nommé `facture-saine.txt`.

![Capture Q3 – Détection du fichier EICAR](Q3.png)

### Q4 – Alerte de sécurité

| Élément | Résultat |
|---|---|
| Nom de l'alerte | Malicious blob uploaded to storage account |
| Gravité | High |
| Ressource touchée | cwpptm2026 |
| Groupe de ressources | rg-cwpp-tm |
| Date et heure | 4 décembre 2026, vers 19 h 04 |
| Type de menace | Virus:DOS/EICAR_Test_File |
| Tactique MITRE ATT&CK | Lateral Movement |
| État observé | Active |

L'alerte a été générée par la fonctionnalité Malware Scanning de Defender for Storage.

Actions de sécurité à effectuer :
1. Supprimer le fichier malveillant.
2. Vérifier les autres fichiers du conteneur.
3. Examiner les journaux d'activité et l'origine du téléversement.
4. Vérifier les accès et les autorisations du compte de stockage.

### Q5 – Délai de détection

Le fichier a été téléversé vers 19 h 04 min 18 s (heure du Québec). L'analyse a été enregistrée à 00:04:20 UTC, soit 19 h 04 min 20 s au Québec (UTC−5). Le délai de détection était donc d'environ deux secondes.

L'alerte affichait une heure à la minute près. La détection semble donc avoir été très rapide. Ce délai est acceptable pour une PME qui reçoit régulièrement des fichiers de fournisseurs.

### Q6 – Actions supplémentaires

Après la détection d'un fichier malveillant, deux actions supplémentaires sont importantes :

1. Contacter le fournisseur pour l'informer du problème et lui demander de vérifier son appareil avant un nouvel envoi.
2. Mettre en place une procédure d'alerte pour prévenir rapidement le technicien et isoler ou supprimer les fichiers suspects.

## Partie C – Analyse des menaces

### Q7 – Technique MITRE ATT&CK

La technique associée est **Taint Shared Content (T1080)**, dans la tactique Lateral Movement.

Cette technique consiste à contaminer du contenu partagé afin qu'un autre utilisateur ou système puisse être exposé à une menace. Dans ce laboratoire, le fichier malveillant a été déposé dans un espace de stockage partagé.

### Q8 – Menace informatique récente

En 2025, la CISA a publié un rapport d'analyse de logiciels malveillants portant la référence **251132**, le 6 août 2025. Ce rapport traite de menaces associées à l'exploitation de vulnérabilités Microsoft SharePoint et à l'installation de webshells.

Cet exemple montre que les services infonuagiques peuvent être utilisés dans des attaques informatiques. Les organisations doivent donc maintenir leurs systèmes à jour, surveiller les fichiers et contrôler les accès.

**Source :** CISA, Malware Analysis Report 251132, 6 août 2025.

### Q9 – Limite de la détection par signatures

La détection basée sur les signatures peut ne pas reconnaître un logiciel malveillant nouveau ou modifié si sa signature n'est pas encore connue. Un attaquant peut donc modifier un fichier malveillant pour essayer d'éviter sa détection.

## Partie D – Comparaison et recommandation

### Q10 – Defender for Storage et ClamAV

| Critère | Microsoft Defender for Storage | ClamAV |
|---|---|---|
| Protection | Analyse des fichiers dans Azure Storage | Analyse antivirus des fichiers |
| Détection | Détection intégrée aux services Azure | Détection basée principalement sur les signatures |
| Coût | Service payant selon l'utilisation | Logiciel gratuit et ouvert |
| Installation | Intégration dans Azure | Installation et configuration nécessaires |
| Maintenance | Gestion largement intégrée à Azure | Mises à jour et maintenance à gérer |
| Compétences | Connaissances Azure | Connaissances Linux et antivirus |

ClamAV est une solution gratuite intéressante, mais elle demande davantage de configuration et de maintenance. Defender for Storage est mieux intégré à Azure et facilite la protection des fichiers téléversés dans les comptes de stockage.

### Q11 – Recommandation pour une PME

Pour une PME de 25 employés qui reçoit chaque semaine des fichiers de fournisseurs et qui dispose d'un seul technicien informatique, je recommande Microsoft Defender for Storage.

Cette solution est directement intégrée à Azure et permet d'analyser les fichiers lors de leur téléversement dans le compte de stockage. Le laboratoire a démontré son efficacité grâce à la détection du fichier de test EICAR, qui a été identifié comme malveillant et a généré une alerte de gravité élevée.

Cette solution demande moins de maintenance qu'une installation antivirus indépendante sur un serveur. Le technicien peut consulter les alertes dans Azure et intervenir lorsqu'un fichier suspect est détecté.

ClamAV pourrait représenter une solution complémentaire moins coûteuse en licence, mais son installation, ses mises à jour et sa surveillance demanderaient du temps au technicien.

Une limite de Defender for Storage est son coût, qui dépend notamment du service activé et du volume analysé. La PME devrait donc surveiller sa consommation et établir un budget mensuel.

En conclusion, Defender for Storage est un choix adapté à cette PME parce qu'il offre une protection intégrée, une détection automatisée et une gestion plus simple dans son environnement Azure.

## Partie E – Nettoyage des ressources

### Q12 – Nettoyage des ressources Azure

Après avoir terminé le laboratoire, j'ai supprimé le groupe de ressources `rg-cwpp-tm` dans Azure. Cette opération a supprimé les ressources qu'il contenait, notamment le compte de stockage et les ressources Event Grid associées.

J'ai ensuite vérifié dans la liste des groupes de ressources Azure que `rg-cwpp-tm` n'apparaissait plus. Cela confirme que le nettoyage des ressources du laboratoire a été effectué.

**Capture d'écran Q12 – Suppression du groupe de ressources**

![Capture Q12 – Liste des groupes de ressources après la suppression](Q12.png)

*Liste des groupes de ressources après la suppression.*

![Capture Q12 – Suppression du groupe de ressources](Q12.png) liste des groupes de ressources après la suppression.

## Sources

- Microsoft Learn – Documentation Microsoft Defender for Storage.
- MITRE ATT&CK – Taint Shared Content (T1080).
- CISA – Malware Analysis Report 251132, 6 août 2025.
- 
