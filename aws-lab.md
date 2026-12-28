# Mise en place d'un HomeLab AWS

## Infra

Dans le cardre de nombre Lab, nous aurons besoin d'une vm de:
-  8 GB de RAM
-  2 interfaces réseaux ( une en NAT, et l'autre en Host-Only)
-  100 GB de stockage
- 4 vcpus
- d'un système server ubuntu 24.04 lts

### Mise en place de la vm

    cette partie concerne le déploiement de notre vm

    1. création de la vm
    2. installation du système

    3. prémière prise en main de la vm

    4. configuration manuelle de l'interface managment de la vm

###  mise à jour et mise à niveau des paquets du système


sudo apt-get update && sudo apt-get upgrade -y

### installation de paquets



   1. pour installer kvm sur ubuntu

   sudo apt update

sudo apt install -y \
    qemu-system-x86 \
    qemu-utils \
    qemu-kvm \
    libvirt-daemon-system \
    libvirt-clients \
    virtinst \
    bridge-utils


  2. installation des autres paquets suivants:

   2.1  docker
#### desinstaller les paquets docker existants

       sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc | cut -f1)

#### configurer le depot apt

#### Add Docker's official GPG key:
          sudo apt update
          sudo apt install ca-certificates curl
          sudo install -m 0755 -d /etc/apt/keyrings
          sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
          sudo chmod a+r /etc/apt/keyrings/docker.asc

#### Add the repository to Apt sources:
    sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
    Types: deb
    URIs: https://download.docker.com/linux/ubuntu
    Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
    Components: stable
    Architectures: $(dpkg --print-architecture)
    Signed-By: /etc/apt/keyrings/docker.asc
    EOF

    sudo apt update

#### installer docker

    sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

#### verifier que docker est bien installé

    sudo systemctl status docker

#### Post-installation pour utiliser docker sans toujours fournir le mot de pass root

 - ajouter votre utilisateur au groupe docker

        sudo groupadd docker

        sudo usermod -aG docker $USER

        newgrp docker

        docker run hello-world




2.2.  LocalStack

# Configuration initiale de LocalStack

## 1. Présentation

**LocalStack** est une plateforme permettant d'émuler localement plusieurs services AWS afin de développer, tester et expérimenter des architectures Cloud sans déployer systématiquement les ressources sur AWS réel.

L'installation nécessite un compte LocalStack et un jeton d'authentification (*Auth Token*).

## 2. Création du compte LocalStack

1. Accéder à https://app.localstack.cloud/
2. Créer un compte ou se connecter.
3. Accéder à **Settings → Auth Tokens**.
4. Récupérer le **Personal Auth Token**.

### Rôle de l'Auth Token

Le Personal Auth Token permet :
- D'authentifier LocalStack.
- D'activer l'émulateur.
- D'accéder aux fonctionnalités associées à la licence du compte.

**Sécurité :** ce jeton est confidentiel. Il ne doit pas être publié sur GitHub ou partagé publiquement.

## 3. Configuration des préférences d'utilisation

Lors de la première configuration, LocalStack propose plusieurs questions.

### 3.1. Type de migration

Question : *Are you upgrading from the Community edition of LocalStack for AWS?*

Choix :
- Yes : migration depuis une ancienne édition Community.
- No : nouvelle installation.

Pour un nouveau laboratoire, sélectionner **No**.

### 3.2. Outils Infrastructure as Code (IaC)

Question : *What IaC tool do you primarily plan to use with LocalStack?*

Outils proposés :
- AWS CloudFormation
- AWS CDK
- AWS SAM
- Terraform
- Pulumi
- Schemachange

**Choix retenu : Terraform**

Terraform permet de décrire, provisionner et gérer l'infrastructure Cloud à partir de fichiers déclaratifs.

### 3.3. Modes d'interaction avec LocalStack

Question : *How do you plan to run or interact with LocalStack?*

Options retenues :

- LocalStack CLI : administration depuis le terminal.
- LocalStack Web Console : exploration graphique des ressources.
- Docker : exécution de LocalStack en conteneur.
- Cloud SDKs or CLIs : utilisation d'outils comme AWS CLI, Terraform et Boto3.

### 3.4. Cas d'utilisation

Question : *For which use cases will you use LocalStack?*

Options retenues :

1. Developing new cloud-based applications locally.
2. Working on or maintaining existing cloud applications.
3. Running integration tests that require AWS resources.
4. Improving CI/CD pipelines.

Ces choix correspondent à :
- Développement d'applications Cloud.
- Maintenance d'applications existantes.
- Tests d'intégration.
- Automatisation des pipelines CI/CD.

## 4. Stack technique retenue

| Outil | Fonction |
|---|---|
| LocalStack | Émulation des services AWS |
| Docker | Conteneurisation |
| Docker Compose | Orchestration des conteneurs |
| Terraform | Infrastructure as Code |
| AWS CLI | Administration en ligne de commande |
| Boto3 | Automatisation AWS avec Python |
| Web Console | Interface graphique |

## 5. Architecture cible

```text
             LABORATOIRE AWS LOCAL
                      |
              Ubuntu Server 24.04
                      |
                Docker Engine
                      |
                 LocalStack
                      |
       +--------------+--------------+
       |              |              |
      S3             IAM          DynamoDB
       |              |              |
     SQS             SNS           Lambda
                      |
             Outils d'administration
                      |
        +-------------+-------------+
        |             |             |
     Terraform     AWS CLI        Boto3
```

## 6. Bonnes pratiques de sécurité

- Ne jamais exposer publiquement l'Auth Token.
- Stocker le jeton dans un fichier `.env`.
- Protéger ce fichier avec `chmod 600 .env`.
- Ajouter `.env` au `.gitignore`.
- Limiter l'accès réseau au laboratoire.
- Utiliser des identifiants AWS fictifs pour les tests locaux.

## 7. Conclusion

La configuration initiale permet de préparer LocalStack à une utilisation orientée Cloud, DevOps et automatisation.

L'environnement sera utilisé pour apprendre à gérer les ressources AWS, développer avec Python/Boto3, déployer avec Terraform et intégrer les tests dans GitHub Actions.

**Documentation officielle :** https://docs.localstack.cloud/
- création de notre compte pour l'obtention d'un token pour utiliser LocalStack

   url: https://docs.localstack.cloud/aws/getting-started/auth-token/

   si vous n'avez pas de compte, vous devez en créer un nouveau.

   copiez le token généré puis le coller dans un fichier .env si possible

  # 3. installation de localstack

    ## 3.1 création de l'environnement de travail

            mkdir -p ~/aws-lab/localstack/volume
            cd ~/aws-lab/localstack


## 3.2 création du fichier .env

    nano .env

## 3.3 ajouter le token
    LOCALSTACK_AUTH_TOKEN=TON_JETON_LOCALSTACK

## 3.4 sécuriser le fichier

    chmod 600 .env

## docker compose.yml

        services:
        localstack:
            container_name: localstack-main
            image: localstack/localstack:latest

            ports:
            - "4566:4566"
            - "4510-4559:4510-4559"

            environment:
            LOCALSTACK_AUTH_TOKEN: ${LOCALSTACK_AUTH_TOKEN:?Token requis}
            DEBUG: "0"
            PERSISTENCE: "1"

            volumes:
            - "./volume:/var/lib/localstack"
            - "/var/run/docker.sock:/var/run/docker.sock"

            restart: unless-stopped

            healthcheck:
            test:
                - CMD
                - python3
                - -c
                - "import urllib.request; urllib.request.urlopen('http://localhost:4566/_localstack/health', timeout=2)"
            interval: 5s
            timeout: 3s
            retries: 20
## Démarrer le localstack

        docker compose pull
        docker compose up -d

## verifier

        docker compose ps
        docker compose logs -f localstack
        curl -s http://localhost:4566/_localstack/health | jq



# 4 AWS CLI

 ## 4.1 installation des dépendances

        sudo apt update

        sudo apt install -y \
            curl \
            unzip \
            less \
            groff

## 4.2 installaer AWSClI

            curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" \
        -o awscliv2.zip

### 4.2.1 decompresser


    unzip awscliv2.zip

### 4.3 installer

    sudo ./aws/install

### 4.4 verifier

    aws  --version


### 4.5 création d'un profil


    aws configure --profile localstack

en exemple

    Tip: You can deliver temporary credentials to the AWS CLI using your AWS Console session by running the command 'aws login'.

    AWS Access Key ID [None]: test
    AWS Secret Access Key [None]: test
    Default region name [None]: us-east-1
    Default output format [None]: json

    Configure AWS skills and the AWS MCP server for your AI coding agent(s)? [y/n/never]: n

### 4.6 verifier les proils existants

    aws configure list-profiles

### 4.7 tester un service


    aws --profile localstack \
    --endpoint-url=http://x.x.x.x:4566 \
    s3 ls



# 5.  Terraform  pour l'IAC


### 5.1 installation avec mise

avec mise vous avez la possibilité d'utiliser des versions propres à chaques projets

        sudo apt install -y extrepo && sudo extrepo enable mise
        sudo apt update && sudo apt install -y mise
        echo 'eval "$(mise activate bash)"' >> ~/.bashrc
        source ~/.bashrc
### 5.2 installer terraform avec mise

        mise use --global terraform@1.17.2

### 5.3 verifier

    terraform version

### 5.4 épingler la version par projet

    mise use terraform@1.17.2

# 6. Installation et configuration de python et Boto3 (SDK de AWS)

## 6.1 Préparation de l'environnement de travail

        mkdir -p ~/aws-lab/boto3
        cd ~/aws-lab/boto3
## 6.2 Installation des outils nécessaire

        sudo apt update
        sudo apt install -y python3 python3-pip python3-venv

## 6.3 création de l'environnement virtuel

    python3 -m venv venv

## 6.4 activation de l'environnement virtuel

    source venv/bin/activate

## 6.5 installation de Boto3

    pip install --upgrade pip
    pip install boto3

## 6.6 Vérification de Boto3 et python

    pip show boto3
    python --version

