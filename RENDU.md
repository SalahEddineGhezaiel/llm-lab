# Rendu — Salah Eddine Ghezaiel

Évaluation LLM Lab, École Polytechnique de Sousse.

## Étape 1 — Repartir de zéro

Compte Learner Lab neuf : il n'y a ni pile `llm-lab`, ni dépôt d'images.

![Compte propre](captures/01-compte-propre.png)

## Étape 2 — Lab 4 : CloudFormation

Sortie de `describe-stacks` :

![Pile CloudFormation](captures/02-pile-cloudformation.png)

L'interface répond, avec le modèle d'origine. L'adresse donnée est fausse (inventée).

![Interface avant le fine-tuning](captures/03-interface-avant-fine-tuning.png)

## Étape 3 — Lab 5 : le pipeline CI/CD

Historique des exécutions, avec l'exécution rouge de la tâche 4 :

![Historique Actions](captures/04-historique-actions.jpg)

Le test échoue et `deploy` est ignoré :

![Test en échec](captures/05-test-echoue-deploy-ignore.jpg)

## Étape 4 — Lab 6 : le modèle affiné

![Interface eps-assistant](captures/06-interface-eps-assistant.png)

L'adresse est maintenant correcte. Par contre, le modèle invente une réponse sur l'internat.

![Rappels de la tâche 5](captures/07-rappel-llama-vs-eps-assistant.png)

| Modèle | Rappel moyen (5 questions) |
| --- | --- |
| `llama3.2:3b` | 40,7 % |
| `eps-assistant` | 100 % |

## Étape 5 — Lab 7 : le RAG

Réponses avec la ligne « Sources » :

![RAG avec sources](captures/08-interface-rag-sources.png)

![Quatre rappels](captures/11-rappels-avec-sans-rag.png)

| Modèle | Sans RAG | Avec RAG |
| --- | --- | --- |
| `llama3.2:3b` (origine) | 35,2 % | 81,1 % |
| `eps-assistant` (affiné) | 100 % | 100 % |

Réponse sur la session TEF, après la modification de `connaissances.md` :

![Session TEF](captures/12-rag-session-tef.png)

## Partie 1 — Registre S3

![Versionnage activé](captures/13-registre-versionnage.png)

## Partie 2 — Version v1

![v1 dans le registre](captures/14-registre-v1.png)

## Partie 4 — Questions sur le script

**Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ?**
Parce que le modèle est déjà sur l'instance. Pour revenir en arrière, il suffit de changer le nom du modèle : c'est très rapide.

**Que se passe-t-il si `MODEL_SHA256` ne correspond pas ?**
Le script supprime le fichier et s'arrête avec une erreur. Le `.env` n'est pas modifié, car il est changé seulement à la fin. L'ancien modèle reste en service.

**Pourquoi le nom `eps-assistant:v1` et non `eps-assistant` ?**
Pour garder plusieurs versions en même temps, et savoir laquelle est en service.

## Partie 5 — Le pipeline déploie v1

![Déployer le modèle v1](captures/15-pipeline-deploie-v1.jpg)

En-tête de l'interface :

![Interface v1](captures/16-interface-v1.jpg)

## Partie 6 — Version v2

Voie choisie : **voie B** (le modèle Colab de l'enseignant).

![v1 et v2 dans le registre](captures/17-registre-v1-et-v2.png)

## Partie 7 — Déployer v2, puis revenir en arrière

Premier déploiement de v2 (44 s pour l'étape du modèle) :

![Déployer le modèle v2](captures/18-pipeline-deploie-v2.jpg)

Retour à v1, sans téléchargement (0 s) :

![Retour à v1](captures/20-retour-v1-sans-telechargement.jpg)

L'interface avec v2 :

![Interface v2](captures/21-interface-avant-partie8.png)

## Partie 8 — Interface personnalisée

Avant :

![Avant](captures/21-interface-avant-partie8.png)

Après (couleur verte, bandeau, bulles, message d'accueil, titre) :

![Après](captures/23-interface-apres-partie8.png)

Ma modification personnelle : un pied de page avec mon nom.

Le test en échec de 8.5, car il cherchait encore « LLM Lab » :

![Test du titre en échec](captures/22-test-titre-echoue.jpg)

## Partie 9 — Questions de synthèse

**1. Pourquoi le modèle n'est-il pas dans Git ?**
Il est trop lourd (2 Go). Dans Git, il y a seulement sa description, `deploy/modele.env` : nom, version, adresse S3, empreinte et prompt.

**2. À quoi sert l'empreinte SHA-256 ?**
Elle vérifie que le fichier est le bon et qu'il n'est pas abîmé. Si quelqu'un remplace le fichier dans S3, l'empreinte est différente et le déploiement s'arrête. Mais si la version est déjà dans Ollama, le script ne télécharge rien et garde l'ancien modèle.

**3. Pourquoi une URL d'envoi plutôt que des identifiants AWS dans Colab ?**
L'URL permet d'envoyer un seul fichier, à un seul endroit, pendant une heure. Des identifiants AWS donnent accès à presque tout le compte : s'ils fuitent, c'est dangereux.

**4. À quoi sert le versionnage du bucket ?**
Il protège des erreurs. Si on écrase ou supprime `v1/model.gguf`, l'ancien fichier est gardé et on peut le récupérer.

**5. Pourquoi le retour à v1 a-t-il été si rapide ?**
v1 était encore dans Ollama, donc il n'y avait rien à télécharger. Avec 20 versions, il faudrait 40 Go, mais le disque fait 30 Go. Il faut donc supprimer les vieilles versions de l'instance et les garder dans S3.

## Partie 10 (bonus A) — Basculer en direct entre v1 et v2

La même question, avec v1 puis avec v2 (le nom du modèle est sous chaque réponse) :

![Bascule v1 puis v2](captures/24-bascule-v1-v2.png)

**Quel modèle était en service après le dernier commit, et pourquoi ?**
`mon-assistant:v2`, parce que le pipeline lit toujours `deploy/modele.env`, et ce fichier demande v2. Même après une bascule directe sur v1, un nouveau commit remettrait v2.

**Pourquoi préfère-t-on la bascule par commit en production ?**
Avec un commit, on sait qui a changé quoi et quand, les tests sont lancés, et on peut revenir en arrière. Une bascule directe ne laisse pas de trace, et le prochain commit l'efface.
