

# Accéder à la console Web LocalStack depuis un PC hôte

## 1. Objectif

L'objectif est de pouvoir administrer et visualiser les ressources AWS simulées par LocalStack depuis le navigateur Web du PC hôte, alors que LocalStack est installé sur une machine virtuelle Ubuntu Server.

Cette architecture permet de séparer :
- Le serveur qui héberge les services LocalStack.
- Le poste de travail utilisé pour administrer le laboratoire.
- Les outils AWS CLI, Terraform et Boto3 utilisés pour interagir avec les services.

## 2. Architecture du laboratoire

| Élément | Configuration |
|---|---|
| Serveur | VM Ubuntu Server 24.04 |
| LocalStack | 2026.12.2 |
| Adresse IP de la VM | `x.x.x.x` |
| Port LocalStack | `4566` |
| Endpoint API | `http://x.x.x.x:4566` |
| PC hôte | Poste de travail Linux |
| Console Web | `https://app.localstack.cloud` |

Architecture logique :

```text
              PC HÔTE
       ┌───────────────────────┐
       │ Navigateur Web        │
       │ AWS CLI               │
       │ Terraform             │
       │ Boto3                 │
       └───────────┬───────────┘
                   │
                   │ Réseau local
                   │ HTTP : 4566
                   │
                   ▼
       ┌───────────────────────┐
       │ VM Ubuntu Server      │
       │ IP : x.x.x.x     │
       │                       │
       │ Docker                │
       │ └── LocalStack        │
       │     Port : 4566       │
       └───────────────────────┘
```

## 3. Accéder à la console Web

Ouvrir le navigateur du PC hôte et accéder à :

https://app.localstack.cloud

Se connecter avec le compte LocalStack utilisé pendant l'installation.

La console donne accès à plusieurs espaces :

- Overview : vue d'ensemble de l'instance.
- Status : état des services.
- Resource Browser : exploration des ressources AWS.
- State : gestion de l'état de l'environnement.
- App Inspector : inspection des applications.
- IAM Policy Stream : inspection des politiques IAM.

## 4. Configurer l'endpoint de l'instance distante

Par défaut, la console peut proposer une instance locale :

```text
localhost.localstack.cloud:4566
```

Cette adresse ne correspond pas à notre VM distante.

Il faut donc ajouter ou sélectionner une instance utilisant l'adresse IP de la VM.

Endpoint à utiliser :

```text
http://x.x.x.x:4566
```

Procédure :

1. Dans la console, sélectionner `New Instance` si nécessaire.
2. Configurer l'endpoint de l'instance.
3. Renseigner l'adresse de la VM.
4. Enregistrer la configuration.
5. Sélectionner l'instance créée.

L'instance doit maintenant apparaître dans la liste des instances LocalStack.

## 5. Vérifier la connectivité réseau

Avant de diagnostiquer la console Web, vérifier que le PC hôte peut joindre le serveur.

### 5.1 Tester le port 4566

Depuis le PC hôte :

```bash
curl -v http://x.x.x.x:4566
```

Une réponse HTTP `404 NOT FOUND` sur la racine `/` n'indique pas nécessairement un problème : cette route n'est pas une page d'accueil.

### 5.2 Vérifier l'état de LocalStack

```bash
curl -s \
  http://x.x.x.x:4566/_localstack/health | jq
```

Cette commande permet de consulter l'état des services LocalStack.

### 5.3 Vérifier le port depuis la VM

Sur Ubuntu Server :

```bash
docker ps
```

Puis :

```bash
sudo ss -lntp | grep 4566
```

Vérifier que le port 4566 est bien publié et accessible.

## 6. Problème HTTPS et HTTP

Un problème peut apparaître lorsque la console Web utilise HTTPS tandis que l'instance LocalStack distante utilise HTTP.

```text
Console Web :
https://app.localstack.cloud

Endpoint LocalStack :
http://x.x.x.x:4566
```

Le navigateur peut appliquer des restrictions de sécurité concernant les connexions depuis une page HTTPS vers un service HTTP situé sur le réseau local.

### Vérifications dans Chrome

1. Ouvrir `https://app.localstack.cloud`.
2. Cliquer sur l'icône à gauche de l'adresse Web.
3. Accéder aux paramètres du site.
4. Rechercher l'autorisation d'accès au réseau local, si elle est proposée.
5. Autoriser cet accès.
6. Recharger la console.

Cette autorisation ne garantit pas à elle seule que la connexion fonctionnera : il faut également vérifier les autres restrictions du navigateur et la configuration réseau.

### Solution alternative

Si le navigateur continue de bloquer la connexion, envisager un proxy TCP local ou une configuration HTTPS adaptée pour l'instance distante.

Ne pas exposer directement le port 4566 sur Internet.

## 7. Diagnostic des erreurs rencontrées

| Symptôme | Cause possible | Vérification |
|---|---|---|
| Instance inaccessible | Mauvais endpoint | Vérifier l'adresse IP |
| `404 NOT FOUND` sur `/` | Route racine non disponible | Tester `/_localstack/health` |
| `Could not connect to running LocalStack instance` | Blocage navigateur ou endpoint inaccessible | Tester avec curl et inspecter Chrome |
| `NoCredentials` avec AWS CLI | Identifiants absents | Configurer le profil AWS |
| Profil `localstack` introuvable | Profil non créé sur le PC hôte | Exécuter `aws configure --profile localstack` |

## 8. Bonnes pratiques de sécurité

- Ne jamais exposer le port 4566 directement sur Internet.
- Restreindre l'accès au port aux machines du réseau de laboratoire.
- Ne jamais publier le Personal Auth Token LocalStack.
- Ne pas utiliser de véritables identifiants AWS pour le laboratoire.
- Utiliser HTTPS lorsque l'environnement nécessite un accès distant sécurisé.
- Protéger le socket Docker monté dans LocalStack, car il donne des privilèges importants sur l'hôte.

## 9. État actuel du laboratoire

| Élément | État |
|---|---|
| Installation LocalStack | Effectuée |
| LocalStack démarré | À vérifier avec le health endpoint |
| AWS CLI v2 | Installée |
| Profil AWS `localstack` sur la VM | Configuré |
| Profil AWS `localstack` sur le PC hôte | À configurer séparément |
| Connectivité API depuis le PC hôte | Testée avec curl |
| Endpoint distant dans la console | Configuré |
| Connexion effective de la console Web | À résoudre |

## 10. Commandes essentielles à retenir

```bash
# Vérifier l'état de LocalStack
curl -s http://x.x.x.x:4566/_localstack/health | jq

# Vérifier les profils AWS
aws configure list-profiles

# Configurer le profil sur le PC hôte
aws configure --profile localstack

# Tester S3 depuis le PC hôte
aws --profile localstack \
  --endpoint-url=http://x.x.x.x:4566 \
  s3 ls

# Créer un bucket
aws --profile localstack \
  --endpoint-url=http://x.x.x.x:4566 \
  s3 mb s3://aws-lab-bucket
```

**Conclusion :** l'accès à LocalStack depuis le PC hôte repose sur deux éléments distincts : la connectivité réseau vers l'API LocalStack et la compatibilité du navigateur avec la connexion entre la console HTTPS et l'endpoint distant. Ces deux éléments doivent être validés indépendamment.

