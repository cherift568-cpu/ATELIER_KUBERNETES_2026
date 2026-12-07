# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :**
**Groupe :**

---


## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > La commande liste 3 nœuds, tous `Ready`. `k3d-lab-server-0` porte le rôle control-plane : c'est le cerveau du cluster (API server, scheduler, contrôleurs, stockage de l'état). Les deux agents, `k3d-lab-agent-0` et `k3d-lab-agent-1`, sont les nœuds de travail sur lesquels tournent les conteneurs des applications.

2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > On y voit les conteneurs qui composent le cluster : le server, les deux agents et `k3d-lab-serverlb`, qui sert de point d'entrée (load balancer) vers le cluster. Un nœud k3d est donc simplement un conteneur Docker qui exécute k3s, une distribution légère de Kubernetes : on simule plusieurs machines sur un seul hôte.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > `kubectl get all` montre une chaîne de trois objets : le Deployment `web`, le ReplicaSet qu'il gère, et le Pod nginx créé par ce ReplicaSet. Le Service `web` (ClusterIP, port 80) vient lui de la commande `kubectl expose`.

4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Le pod a été remplacé presque immédiatement par un autre portant un nouveau nom. Kubernetes fonctionne par état désiré : le ReplicaSet doit maintenir 1 pod, il constate qu'il en manque un et en relance un nouveau automatiquement.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, la page d'origine de nginx est revenue. Le changement n'existait que dans la couche modifiable du conteneur supprimé ; le nouveau pod repart de l'image intacte. Un conteneur est jetable : les données à conserver doivent venir d'une ConfigMap, d'un volume ou de l'image elle-même.

6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Le port-forward est attaché à un pod donné au moment où on le lance. Ce pod supprimé, la connexion se rompt, et le pod de remplacement (nouveau nom, nouvelle IP) n'est pas repris automatiquement. Il faut relancer la commande, ou passer par un Service / Ingress.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > Avec `create`, on donne un ordre ponctuel : « crée cet objet », et la commande échoue si l'objet existe déjà. Avec `apply`, on fournit un fichier qui décrit l'état voulu, et Kubernetes fait ce qu'il faut (création ou mise à jour) pour l'atteindre. `apply` est rejouable et permet de garder la configuration dans Git.

8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le `selector` est le filtre de labels qui détermine les pods derrière le Service (ici ceux qui ont `app: site`). Sans pod correspondant, la liste des endpoints est vide : le Service a bien une IP, mais aucune requête ne peut être servie.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
__PODS__
   ```
   > Les pods sont répartis entre les nœuds par le scheduler (voir la colonne NODE).

10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod restait bloqué en `ErrImagePull`, puis en `ImagePullBackOff`. `kubectl describe pod -l app=site` donne la raison dans les Events : la version 9.99 de nginx n'existe pas sur Docker Hub, donc l'image ne peut pas être téléchargée.

11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui, le site répondait toujours. Le rolling update remplace les pods progressivement et attend qu'un nouveau pod soit prêt avant de supprimer un ancien. Comme le pod 9.99 n'a jamais été prêt, les anciens pods sont restés en service derrière le Service. `kubectl rollout undo deploy/site` a ensuite rétabli la version précédente.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > __URL__

13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > `kubectl get deploy mario` le retrouve bien. Les deux outils passent par le même point d'entrée : l'API server (`kube-apiserver`) du control-plane. Portainer n'est qu'une interface graphique au-dessus de cette API, tout comme `kubectl` en est une en ligne de commande.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > A : Ingress Traefik vers le Service `site`, accessible sur le port 8081, qui reste joignable quand on supprime des pods. B : readinessProbe HTTP sur `/`, et requests/limits de CPU et de mémoire sur le conteneur nginx.


---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
