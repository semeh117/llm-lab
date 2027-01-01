# RENDU : Évaluation LLM Lab

**Étudiant** : Semeh Mechi
**Dépôt** : https://github.com/semeh117/llm-lab
**Voie choisie (partie 6)** : voie B

Toutes les captures d'écran sont dans le dossier [`captures/`](captures/). Le début du nom de chaque fichier indique la partie concernée.

## Étape 1 : Repartir de zéro

# RENDU : Évaluation LLM Lab

**Étudiant** : Semeh Mechi
**Dépôt** : https://github.com/semeh117/llm-lab
**Voie choisie (partie 6)** : voie B

Toutes les captures d'écran sont dans le dossier [`captures/`](captures/). Le début du nom de chaque fichier indique la partie concernée.

## Étape 1 : Repartir de zéro

Sortie des trois commandes de 1.4 :

Compte : 711485597630. La sortie d'origine n'a pas été conservée ; la pile et le dépôt ECR ont été créés depuis. »

## Étape 2 : Lab 4, CloudFormation

Sortie de `describe-stacks` :

| OutputKey | OutputValue |
| --- | --- |
| InstanceId | `i-0648c5db27ff43ba3` |
| Url | `http://ec2-98-88-255-166.compute-1.amazonaws.com` |

L'adresse change à chaque redémarrage de l'instance.

## Étape 3 : Lab 5, pipeline CI/CD

Le commit `fddfa33` (limite passée à 400000) fait échouer `test_message_trop_long` : `test` est rouge et `deploy` est ignoré. Le commit `26cef57` remet la valeur 4000 et le pipeline repasse au vert.

## Étape 4 : Lab 6, modèle affiné

Rappels de la tâche 5 :

```
llama3.2:3b                  rappel moyen  40.7 % · réponses à plus de 80 % : 0/5 · 2.7 tokens/s · 163 s
eps-assistant                rappel moyen 100.0 % · réponses à plus de 80 % : 5/5 · 2.8 tokens/s · 97 s
```

## Étape 5 : Lab 7, RAG

Rappels mesurés sur 5 questions :

| Modèle | Sans RAG | Avec RAG |
| --- | --- | --- |
| `llama3.2:3b` | 26,6 % | 78,3 % |
| `eps-assistant` | 100,0 % | 98,9 % |

Le RAG aide beaucoup le modèle d'origine, qui ne connaissait pas l'école. Il n'apporte rien de mesurable au modèle affiné sur ces questions, car celui-ci a déjà appris les réponses. Il est aussi plus lent (36 s par réponse contre 14 s pour `eps-assistant`), parce que le prompt contient les passages en plus. L'échantillon est petit : 5 questions.

## Partie 1 : Registre S3

Sortie de `get-bucket-versioning` :

```
{
    "Status": "Enabled"
}
```

## Partie 2 : Version v1

Sortie de `aws s3 ls` :

```
2026-12-31 22:23:51    1.9 GiB eps-assistant/v1/model.gguf
```

## Partie 4 : Lecture du script

**1. Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ? Qu'est-ce que cela apporte pour un retour en arrière ?**

Le script regarde d'abord la sortie de `ollama list`. Si `NOM:VERSION` y figure, le modèle a déjà été téléchargé, vérifié et créé : recommencer ferait perdre du temps pour le même résultat. Pour un retour en arrière, il suffit donc de changer `MODEL` et `SYSTEM_PROMPT` dans `.env` et de redémarrer l'application, sans retélécharger 2 Go. Le retour est rapide et ne dépend pas de S3.

**2. Que se passe-t-il si `MODEL_SHA256` ne correspond pas au fichier téléchargé ? Le `.env` est-il modifié ?**

`sha256sum -c` échoue : le script supprime le fichier, affiche « Empreinte différente » et s'arrête avec `exit 1`. Le `.env` n'est pas modifié, car les commandes `sed` qui le changent viennent après cette vérification. L'étape du pipeline passe au rouge, les suivantes ne s'exécutent pas, et l'ancienne version de l'application continue de fonctionner avec l'ancien modèle.

**3. Pourquoi est-il utile de créer le modèle sous le nom `eps-assistant:v1`, et non `eps-assistant` ?**

L'étiquette permet de garder plusieurs versions côte à côte dans Ollama, par exemple `eps-assistant:v1` et `eps-assistant:v2`. Sans étiquette, Ollama utilise `latest` : chaque nouveau modèle remplacerait le précédent sous le même nom, et on ne pourrait plus revenir en arrière. On sait aussi exactement quelle version est en service, dans l'en-tête de l'interface et dans `/api/health`, et le pipeline peut le vérifier.

## Partie 5 : v1 déployée par le pipeline

Modèle `eps-assistant:v1` déployé par le commit `b2fd9e0`.

## Partie 6 : Version v2

Voie choisie : **voie B**, le modèle Colab de l'enseignant, publié sous le nom `mon-assistant`, version `v2`.

Sortie de `aws s3 ls` (deux modèles) :

```
2026-12-31 22:23:51    1.9 GiB eps-assistant/v1/model.gguf
2026-12-31 22:48:07    1.9 GiB mon-assistant/v2/model.gguf
```

## Partie 7 : Déploiement de v2 et retour arrière

Version v2 déployée par le commit `ea9a76c`. Retour à v1 en relançant l'exécution de `b2fd9e0`, puis retour à v2 en relançant celle de `ea9a76c`.

## Partie 8 : Interface

```
FAILED tests/test_api.py::test_page_accueil
1 failed, 11 passed
```

Le test vérifiait que la page contient « LLM Lab ». Le titre ayant été changé volontairement, j'ai mis à jour le test pour qu'il cherche « Assistant de ».

Modification personnelle (8.6) : thème sombre noir et rouge avec un dégradé, titre plus grand et plus gras, et pied de page avec mon nom.

## Partie 9 : Questions de synthèse

**1. Pourquoi le fichier du modèle n'est-il pas dans le dépôt Git ? Qu'est-ce qui y est à la place ?**

Le modèle pèse environ 2 Go. Git est fait pour du texte : il garderait chaque version entière dans l'historique, le clonage deviendrait très lent, et GitHub refuse les fichiers de plus de 100 Mo. Le fichier est donc dans S3. Le dépôt contient seulement sa description, `deploy/modele.env` : nom, version, emplacement S3, empreinte SHA-256 et prompt système. L'historique Git montre ainsi quel modèle a été déployé, et quand.

**2. À quoi sert l'empreinte SHA-256 ? Que se passerait-il si quelqu'un remplaçait le fichier dans S3 sans changer `deploy/modele.env` ?**

L'empreinte identifie le contenu exact du fichier : si un seul octet change, elle change. Elle détecte un téléchargement corrompu ou un fichier remplacé. Si quelqu'un remplaçait le fichier dans S3 sans changer `deploy/modele.env`, le prochain téléchargement donnerait une empreinte différente, et le déploiement serait annulé sans toucher à l'application. Une limite : si cette version est déjà dans Ollama, le script ne télécharge rien et ne vérifie donc rien. Le remplacement passerait inaperçu, mais le bon modèle, déjà vérifié, resterait en service.

**3. Pourquoi générer une URL d'envoi dans CloudShell, plutôt que de coller des identifiants AWS dans Colab ?**

Des identifiants AWS collés dans Colab donneraient accès à tout ce que permet mon compte Learner Lab, et ils pourraient fuiter avec le notebook, par exemple s'il est partagé ou déposé dans un dépôt public. L'URL d'envoi n'autorise qu'une action : déposer un fichier, à un seul emplacement, pendant une heure. Si elle fuite, les dégâts sont limités. C'est le principe du moindre privilège : Colab ne reçoit que le droit dont il a besoin.

**4. Le chemin S3 contient déjà la version (`v1`, `v2`). À quoi sert alors le versionnage du bucket ?**

Le chemin sépare les versions que je publie volontairement. Le versionnage du bucket protège contre les erreurs sur un même chemin : si j'écrase ou supprime `v1/model.gguf` par accident, S3 garde l'ancien contenu et je peux le récupérer. Le premier organise les versions, le second sert de filet de sécurité.

**5. Pourquoi le retour à v1 a-t-il été si rapide ? Que faudrait-il prévoir si l'on déployait 20 versions successives ?**

Le modèle v1 était encore dans Ollama, sur le disque de l'instance : le script a affiché « Déjà présent dans Ollama : rien à télécharger », et il a suffi de modifier `.env` et de redémarrer l'application. Avec 20 versions de 2 Go, il faudrait environ 40 Go, alors que le disque en fait 30. Il faudrait donc un nettoyage automatique : garder par exemple les 2 ou 3 dernières versions dans Ollama et supprimer les autres avec `ollama rm`. Les anciennes resteraient dans S3, et un retour à l'une d'elles demanderait seulement un nouveau téléchargement. Il faudrait aussi supprimer les vieilles images Docker, ou agrandir le disque.

## Partie 10 : Bonus A

Question posée aux deux modèles : « quel le frais d'inscrit? »

Les deux modèles ont reçu les trois mêmes passages, [31], [28] et [29], mais ils répondent différemment : v2 donne les frais de dossier, alors que v1 donne le coût annuel du cycle ingénieur. La recherche est identique ; c'est le modèle qui change la réponse. L'historique de la conversation peut aussi jouer, car il est renvoyé à chaque question.

**Quel modèle était en service après le dernier commit, et pourquoi ?**

`mon-assistant:v2` (_à confirmer après le test 10.5_). Le pipeline lit toujours `deploy/modele.env`, qui décrit v2 sur `main`. Il a donc redéployé v2, quelle que soit la bascule faite à la main sur l'instance : une bascule directe ne change que le `.env` du serveur, pas le dépôt.

**Pourquoi préfère-t-on, en production, la bascule par commit à la bascule directe ?**

Un commit laisse une trace : qui a changé le modèle, quand et pourquoi. Il passe par les tests et par la vérification finale du pipeline, et on peut revenir en arrière en relançant une ancienne exécution. Le dépôt décrit alors ce qui tourne vraiment. Une bascule directe est plus rapide, mais elle crée un écart entre le dépôt et le serveur, et le prochain déploiement l'efface sans prévenir. Elle convient à une démonstration ou à un test, pas à la production.

## Étape 2 : Lab 4, CloudFormation

Sortie de `describe-stacks` :

| OutputKey | OutputValue |
| --- | --- |
| InstanceId | `i-0648c5db27ff43ba3` |
| Url | `http://ec2-98-88-255-166.compute-1.amazonaws.com` |

L'adresse change à chaque redémarrage de l'instance.

## Étape 3 : Lab 5, pipeline CI/CD

Le commit `fddfa33` (limite passée à 400000) fait échouer `test_message_trop_long` : `test` est rouge et `deploy` est ignoré. Le commit `26cef57` remet la valeur 4000 et le pipeline repasse au vert.

## Étape 4 : Lab 6, modèle affiné

Rappels de la tâche 5 :

```
llama3.2:3b                  rappel moyen  40.7 % · réponses à plus de 80 % : 0/5 · 2.7 tokens/s · 163 s
eps-assistant                rappel moyen 100.0 % · réponses à plus de 80 % : 5/5 · 2.8 tokens/s · 97 s
```

## Étape 5 : Lab 7, RAG

Rappels mesurés sur 5 questions :

| Modèle | Sans RAG | Avec RAG |
| --- | --- | --- |
| `llama3.2:3b` | 26,6 % | 78,3 % |
| `eps-assistant` | 100,0 % | 98,9 % |

Le RAG aide beaucoup le modèle d'origine, qui ne connaissait pas l'école. Il n'apporte rien de mesurable au modèle affiné sur ces questions, car celui-ci a déjà appris les réponses. Il est aussi plus lent (36 s par réponse contre 14 s pour `eps-assistant`), parce que le prompt contient les passages en plus. L'échantillon est petit : 5 questions.

## Partie 1 : Registre S3

Sortie de `get-bucket-versioning` :

```
{
    "Status": "Enabled"
}
```

## Partie 2 : Version v1

Sortie de `aws s3 ls` :

```
2026-12-31 22:23:51    1.9 GiB eps-assistant/v1/model.gguf
```

## Partie 4 : Lecture du script

**1. Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ? Qu'est-ce que cela apporte pour un retour en arrière ?**

Le script regarde d'abord la sortie de `ollama list`. Si `NOM:VERSION` y figure, le modèle a déjà été téléchargé, vérifié et créé : recommencer ferait perdre du temps pour le même résultat. Pour un retour en arrière, il suffit donc de changer `MODEL` et `SYSTEM_PROMPT` dans `.env` et de redémarrer l'application, sans retélécharger 2 Go. Le retour est rapide et ne dépend pas de S3.

**2. Que se passe-t-il si `MODEL_SHA256` ne correspond pas au fichier téléchargé ? Le `.env` est-il modifié ?**

`sha256sum -c` échoue : le script supprime le fichier, affiche « Empreinte différente » et s'arrête avec `exit 1`. Le `.env` n'est pas modifié, car les commandes `sed` qui le changent viennent après cette vérification. L'étape du pipeline passe au rouge, les suivantes ne s'exécutent pas, et l'ancienne version de l'application continue de fonctionner avec l'ancien modèle.

**3. Pourquoi est-il utile de créer le modèle sous le nom `eps-assistant:v1`, et non `eps-assistant` ?**

L'étiquette permet de garder plusieurs versions côte à côte dans Ollama, par exemple `eps-assistant:v1` et `eps-assistant:v2`. Sans étiquette, Ollama utilise `latest` : chaque nouveau modèle remplacerait le précédent sous le même nom, et on ne pourrait plus revenir en arrière. On sait aussi exactement quelle version est en service, dans l'en-tête de l'interface et dans `/api/health`, et le pipeline peut le vérifier.

## Partie 5 : v1 déployée par le pipeline

Modèle `eps-assistant:v1` déployé par le commit `b2fd9e0`.

## Partie 6 : Version v2

Voie choisie : **voie B**, le modèle Colab de l'enseignant, publié sous le nom `mon-assistant`, version `v2`.

Sortie de `aws s3 ls` (deux modèles) :

```
2026-12-31 22:23:51    1.9 GiB eps-assistant/v1/model.gguf
2026-12-31 22:48:07    1.9 GiB mon-assistant/v2/model.gguf
```

## Partie 7 : Déploiement de v2 et retour arrière

Version v2 déployée par le commit `ea9a76c`. Retour à v1 en relançant l'exécution de `b2fd9e0`, puis retour à v2 en relançant celle de `ea9a76c`.

## Partie 8 : Interface

```
FAILED tests/test_api.py::test_page_accueil
1 failed, 11 passed
```

Le test vérifiait que la page contient « LLM Lab ». Le titre ayant été changé volontairement, j'ai mis à jour le test pour qu'il cherche « Assistant de ».

Modification personnelle (8.6) : thème sombre noir et rouge avec un dégradé, titre plus grand et plus gras, et pied de page avec mon nom.

## Partie 9 : Questions de synthèse

**1. Pourquoi le fichier du modèle n'est-il pas dans le dépôt Git ? Qu'est-ce qui y est à la place ?**

Le modèle pèse environ 2 Go. Git est fait pour du texte : il garderait chaque version entière dans l'historique, le clonage deviendrait très lent, et GitHub refuse les fichiers de plus de 100 Mo. Le fichier est donc dans S3. Le dépôt contient seulement sa description, `deploy/modele.env` : nom, version, emplacement S3, empreinte SHA-256 et prompt système. L'historique Git montre ainsi quel modèle a été déployé, et quand.

**2. À quoi sert l'empreinte SHA-256 ? Que se passerait-il si quelqu'un remplaçait le fichier dans S3 sans changer `deploy/modele.env` ?**

L'empreinte identifie le contenu exact du fichier : si un seul octet change, elle change. Elle détecte un téléchargement corrompu ou un fichier remplacé. Si quelqu'un remplaçait le fichier dans S3 sans changer `deploy/modele.env`, le prochain téléchargement donnerait une empreinte différente, et le déploiement serait annulé sans toucher à l'application. Une limite : si cette version est déjà dans Ollama, le script ne télécharge rien et ne vérifie donc rien. Le remplacement passerait inaperçu, mais le bon modèle, déjà vérifié, resterait en service.

**3. Pourquoi générer une URL d'envoi dans CloudShell, plutôt que de coller des identifiants AWS dans Colab ?**

Des identifiants AWS collés dans Colab donneraient accès à tout ce que permet mon compte Learner Lab, et ils pourraient fuiter avec le notebook, par exemple s'il est partagé ou déposé dans un dépôt public. L'URL d'envoi n'autorise qu'une action : déposer un fichier, à un seul emplacement, pendant une heure. Si elle fuite, les dégâts sont limités. C'est le principe du moindre privilège : Colab ne reçoit que le droit dont il a besoin.

**4. Le chemin S3 contient déjà la version (`v1`, `v2`). À quoi sert alors le versionnage du bucket ?**

Le chemin sépare les versions que je publie volontairement. Le versionnage du bucket protège contre les erreurs sur un même chemin : si j'écrase ou supprime `v1/model.gguf` par accident, S3 garde l'ancien contenu et je peux le récupérer. Le premier organise les versions, le second sert de filet de sécurité.

**5. Pourquoi le retour à v1 a-t-il été si rapide ? Que faudrait-il prévoir si l'on déployait 20 versions successives ?**

Le modèle v1 était encore dans Ollama, sur le disque de l'instance : le script a affiché « Déjà présent dans Ollama : rien à télécharger », et il a suffi de modifier `.env` et de redémarrer l'application. Avec 20 versions de 2 Go, il faudrait environ 40 Go, alors que le disque en fait 30. Il faudrait donc un nettoyage automatique : garder par exemple les 2 ou 3 dernières versions dans Ollama et supprimer les autres avec `ollama rm`. Les anciennes resteraient dans S3, et un retour à l'une d'elles demanderait seulement un nouveau téléchargement. Il faudrait aussi supprimer les vieilles images Docker, ou agrandir le disque.

## Partie 10 : Bonus A

Question posée aux deux modèles : « quel le frais d'inscrit? »

Les deux modèles ont reçu les trois mêmes passages, [31], [28] et [29], mais ils répondent différemment : v2 donne les frais de dossier, alors que v1 donne le coût annuel du cycle ingénieur. La recherche est identique ; c'est le modèle qui change la réponse. L'historique de la conversation peut aussi jouer, car il est renvoyé à chaque question.

**Quel modèle était en service après le dernier commit, et pourquoi ?**

`mon-assistant:v2` . Le pipeline lit toujours `deploy/modele.env`, qui décrit v2 sur `main`. Il a donc redéployé v2, quelle que soit la bascule faite à la main sur l'instance : une bascule directe ne change que le `.env` du serveur, pas le dépôt.

**Pourquoi préfère-t-on, en production, la bascule par commit à la bascule directe ?**

Un commit laisse une trace : qui a changé le modèle, quand et pourquoi. Il passe par les tests et par la vérification finale du pipeline, et on peut revenir en arrière en relançant une ancienne exécution. Le dépôt décrit alors ce qui tourne vraiment. Une bascule directe est plus rapide, mais elle crée un écart entre le dépôt et le serveur, et le prochain déploiement l'efface sans prévenir. Elle convient à une démonstration ou à un test, pas à la production.
