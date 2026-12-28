# test d'utilisation de Boto3 dans un script python


## 1. Configurer la connexion à LocalStack


    Nous allons utiliser les paramètres suivants :

    Paramètre	Valeur

    Endpoint	http://x.x.x.x:4566

    Access Key	test

    Secret Key	test

    Région	us-east-1


## 2. création du fichier du script

    nano test_s3.py

## 3. script de test


        import boto3

        # Connexion à LocalStack
        s3 = boto3.client(
            "s3",
            endpoint_url="http://x.x.x.x:4566",
            aws_access_key_id="test",
            aws_secret_access_key="test",
            region_name="us-east-1"
        )

        # Lister les buckets
        response = s3.list_buckets()

        print("Buckets disponibles :")

        for bucket in response["Buckets"]:
            print(f"- {bucket['Name']}")


## 4. Exécuter le script

    python test_s3.py

Si tout fonctionne, tu verras les buckets existants dans ton instance LocalStack.

## 5. Création de bucket avec Boto3



dans un autre fichier test_2_s3.py


    import boto3

    s3 = boto3.client(
        "s3",
        endpoint_url="http://x.x.x.x:4566",
        aws_access_key_id="test",
        aws_secret_access_key="test",
        region_name="us-east-1"
    )

    bucket_name = "bucket-python-lab"

    # Création du bucket
    s3.create_bucket(Bucket=bucket_name)

    print(f"Bucket {bucket_name} créé avec succès.")

    # Vérification
    response = s3.list_buckets()

    for bucket in response["Buckets"]:
        print(bucket["Name"])


### 5.1 Exécuter le script

    python test_2_s3.py

### 5.2 Envoyer un fichier dans S3

Crée un fichier de test :

    echo "Bienvenue dans mon laboratoire AWS avec Boto3" > fichier.txt


Ajoute ensuite cette instruction à ton script :

    s3.upload_file(
        "fichier.txt",
        "bucket-python-lab",
        "fichier.txt"
    )

    print("Fichier envoyé dans S3.")


Pour vérifier :

    aws --profile localstack \
    --endpoint-url=http://x.x.x.x:4566 \
    s3 ls s3://bucket-python-lab
