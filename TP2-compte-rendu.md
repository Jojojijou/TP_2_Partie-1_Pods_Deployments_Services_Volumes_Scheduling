# TP2 partie1 - Joseph DEBRAND compte rendu :
## Partie 0.1 :
On crée le cluster à plusieurs noeuds comme ceci : 

![](./screens/0_1_minikube_create.png)

Puis on récupère les pods comme ceci : 

![](./screens/0_1_minikube_get_pod_system.png)

J'identifie les différents pods kube-system comme ceci :
* Le pod etcf-tp2 est la base etcd ou est stocké, notament l'état de chaque pod.
* Le pod kube-apiserver-tp2 est celui qui est relatif au déploiement de l'API Rest du cluster.
* Le kube-scheduler-tp2 représente le pod qui déploie le service scheduler qui orchestre les pods sur les 2 noeuds.
* les deux pods kube-proxy-dp4sw et kube-proxy-s9vcv, sont les deux loadbalancers des 2 noeuds.
* Le pod kube-controller-manager-tp2 est nécessaire pour le noeud master pour manager ses workers.
* Le storage-provisioner sert à créer des volumes et à les attribuer à des pods.

Le pod kindnet-xxxx correspond au plugin réseau. Il tourne sur chaque noeud pour configurer le réseau des pods sur ceux-ci.

Le pod "kubelet" n'est pas déployé, il est présent directement sur un noeud

## Partie 0.2 :

On met le contexte "tp2" pour observer et créer directement les resources dans le profil (namespace) tp2 :

![](./screens/0_2_set_context.png)

Le contexte par défaut est stocké dans le fichier ~/.kube/config

## Partie 1.1 :

On génére les fichiers comme ceci 
![](./screens/1_1_generate_deployment.png)

![](./screens/1_1_generate_pod.png)

## Partie 1.2 :

* Après avoir recréé le pod de manière de impérative, la commande pour générer un fichier est en erreur :
"Error from server (AlreadyExists): pods "web" already exists"
* L'approche déclarative est recommandée en production car elle permet de mieux controller ces pods, car si les pods créés de manière impérative sont en échecs ils sont perdus car ils ne sont pas controllé par le replicaset.

## Partie 2.1 :

On peut observer les logs des deux pods writer et web comme ceci :

![](./screens/2_1_writer_web_logs.png)

Et s'y connecter en shell pour vérifier l'application et les ports comme ceci : 

![](./screens/writer_shell_ports.png)
![](./screens/writer_shell_connection.png)

* Le port est visible depuis le writer car tous les conteneurs d'un même pod partagent le même conteneur réseau.
* Une seule IP est partagée par tous les conteneurs du pod
* Si deux containers veulent le même port d'ouvert, cela crée un conflit car ils partagent le même namespace
* Quatre conteneurs nginx provoquerait un conflit de port comme ils sont dans le même namespace réseau. La règle à respecter pour chaque pod est 1 conteneur par pod (car cela risquerait des )

## Partie 2.2 : 

On crée l'init container avec une commande qui fonctionne : 

![](./screens/2_2_web-init_created.png)

Puis on en crée un autre avec une erreur attendue : 

![](./screens/2_2_web-init_created_failed.png)

* Dans le premier cas, le initContainer est créé puis le container "web" est créé. Alors que dans le deuxième cas, on voit une "Init:error" qui montre que le container init n'a pas pû être créé et le pod se met en erreur sans créer le conteneur web.
* Le container n'est pas démarré si le init container échoue.

## Partie 3.1 :

Après avoir créé les pods avec la commande ```kubectl run <pod> --image=nginx:1.27 --labels="<labels>"```.On utilise les commandes suivantes pour afficher les pods selon les labels :
![](./screens/3.1_kubectl_get_pods_label.png)
![](./screens/3.1_kubectl_get_pods_labels_or.png)
![](./screens/3.1_kubectl_get_pods_labels_not.png)
![](./screens/3.1_kubectl_get_pods_labels_columns.png)


* Les requetes 1 et 3 sont equality based, et les requetes 2 et 4 sont set-based

Puis on les supprime :
![](./screens/3.1_kubectl_delete_allpods_labels.png)

## Partie 3.2 :

On crée le replicaset en appliquant le manifest ```05-portal-rs.yaml```. On peut vérifier la création de la manière suivante :
![](./screens/3.2_replicaset.png)

Et on réalise les tests suivants (création impérative et suppression de label) : 
![](./screens/3.2_replicaset_create_and_unlabel.png)

* Le controller manager va regarder les pods qui matchent le "selector" du fichier deployment du replicaset. Hors, retirer le label app fait que le pod ne matche plus le label demandé et le controller manager en recréé un pour en avoir 3.
* Le pod sans label app ne fait plus partie du replicaset et n'est plus controllé. Cela est utile en production car cela permet d'isoler un pod pour l'analyser.
* On ne crée presque jamais de replicaset car il est créé automatiquement et géré par le deployment.

## Partie 4.1 :

Les pods sont créés et on peut les observer comme ceci : 

![](./screens/4.1_created_pods.png)

* "Max surge: 1" indique que kubernetes va créer un pod supplémentaire au dessus du nombre de pod du replica pendant le déploiement. Et "maxUnavailable: 0" veut dire que kubernetes attende que pendant le déploiement le pod soit Ready avant de continuer.
* Car elles peuvent prendre plus de ressources que disponible en cas de montée de charge trop fortes et mettre en échec le noeud.


## Partie 4.2 :

On annote les changements puis on met à jour l'image des conteneurs : 

![](./screens/4.2_annotate_update.png)

Et ensuite on observer avec ```kubectl get pods -w``` et ```kubectl rollout history```

![](./screens/4.2_get_pods_updating.png)
![](./screens/4.2_rollout_history.png)

* Deux ReplicaSets sont normalement visibles après une première mise à jour. L'ancien ReplicaSet est conservé pour permettre le rollback à la version d'avant.
* Kubernetes crée progressivement de nouveaux Pods avec la nouvelle image. Puis, il attend qu'ils soient disponibles. Et il supprime progressivement les anciens Pods. À la fin, seuls les nouveaux Pods restent actifs.

## Partie 4.3 

On met à jour l'annotation et on update avec l'image inexistante :

![](./screens/4.3_annotate_update.png)

Puis on peut voir qu'il y a un pod en Erreur: ErrImagePull : 

![](./screens/4.3_get_pods_updating.png)
![](./screens/4.3_rollout_history.png)

Mais l'application est toujours disponible, grace au "maxUnnavailable:0". Le pod supplémentaire est en erreur mais les autres pods ne sont pas affectés par la mise à jour qui a été annulée.


* "maxUnnavailable:0" fait que kubernetes attende le status ready du nouveau pod avant de mettre à jour les autres. Ce qui a sauvé la production ici car le nouveau pod avec la mauvaise image n'atteindra jamais le status Ready.
* La stratégie "Recreate" aurait recréé les pods en erreur ce qui aurait mis en péril l'application.

## Partie 4.4 :

Comme prévu après la mise à jour l'application est indisponible : 

![](./screens/4.4_get_pods_updating_error.png)

## Partie 5.1 :

Après création du service on peut voir que les ip des pods sont différentes de celle du clusterIP :

![](./screens/5.1_get_endpoint_comparaison.png)

On peut voir qu'a chaque appel les ip resolues sont différentes, ce qui prouve que le loadbalancing est actif :
![](./screens/5.1_appel_web-service.png)

Avec les pods en 6 replicas les ips des endpoints changent : 

![](./screens/5.1_get_endpoint_replicas6.png)


* Comme les IP changent à chaque appel par le test-pod, le loadbalancing est effectif. C'est le deployment/replicaset qui le met en place.
* L'IP est fixé automatiquement à sa création et n'est pas sensé bougé, celle des pods change car ils sont plus éphemere.

## Partie 5.2 :

La config du dns du pod test-pod est la suivante : 
![](./screens/5.2_get_dns_conf.png)

Pour trouver le fqdn on utilise la commande nslookup :
![](./screens/5.2_get_fqdn_api.png)

Et quand on le résoud, on nous renvoie ça :
![](./screens/5.2_resolv_fqdn_api.png)

* Le fqdn complet de api est : "api.svc.cluster.local".

## Partie 5.3 :
Le ping vers l'api n'est pas possible depuis le pod-test :

![](./screens/5.3_ping_api.png)

On affiche les règles NAT du noeud minikube comme ceci : 

![](./screens/5.3nat_node_api.png)


Les dernières règles "KUBE-SEP-*" correspondent aux règles pour que le noeud accède aux IP des conteneurs.

* Le Ping à échoué car la règle nat du noeud ne permet de contacter les containers du pod que sur le port 80 (http)
* Si on scale à 2, le node mettra à jour ses règles iptables pour n'en avoir que 2 avec l'ip correspondant à celles des pods
* Le type de NAT de kubernetes est le DNAT

## Partie 5.4

Après avoir remplacé le label du selector, tous les endpoints du service ont disparus, et il n'y a plus de règles dans l'iptable du noeud :
![](./screens/5.4_endpoints_faute.png)
![](./screens/5.4_iptables_faute.png)

Et l'appel depuis le pod de test est KO :
![](./screens/5.4_appel_faute.png)

* La première chose à vérifier est l'état des endpoints du service en cas de panne (kubectl describe).

## Partie 5.5 :



## Partie 6.1 

On crée les deux namespaces env et prod, puis on applique le même manifest dans les deux. Le apply fonctionne alors que les resources sont les mêmes : 

![](./screens/6.1_apply_namespace.png)

* C'est possible d'avoir 2 resources avec le même nom, car elles sont créées dans 2 namespaces différents.
* Pour empecher cette situation, il faut rajouter un champ ```namespace: <nom du namespace>``` pour ne permettre le déploiement du manifest que dans ce namespace précis. 

## Partie 6.2 :

Quand on déploie un pod sur l'environnement de dev, c'est un pod de dev qui répond : 
![](./screens/6.2_wget_api_dev.png)

On peut également appeler l'api de prod depuis un pod de dev :
![](./screens/6.2_wget_api_prod.png)

* Pour joindre un service d'un autre namespace il faut utiliser le fqdn du service.
* Les namespaces n'isolent pas le réseau par défaut. Le test d'appel à l'api de prod ci dessus en atteste. Un pod de dev peut bien joindre un service de prod. On peut cependant isoler les namespaces avec des cgroups.

## Partie 6.3 :

On peut lister toutes les ressources du namespace dev de cette manière : 
![](./screens/6.3_get_all_dev.png)

Si on supprime le namespace directement sans commencer par les ressources : Tous les deployments, pods et services se retrouvent migrés dans le namespace par défaut :

![](./screens/6.3_delete_namespace_dev.png)

* Les deployments, pods et services ont été migrés dans le namespace par défaut, le service reste joignable malgrès la volonté de suppression.

## Partie 7.1 :

On rajoute une phrase dans le index.html du nginx : 
![](./screens/7.1_before_delete.png)

Puis on supprime le pod et on le recrée. Le fichier index.html est remis à zero :
![](./screens/7.1_after_delete.png)

* Le fichier n'a visiblement pas survécu. La durée de vie d'un emptyDir est lié au pod.

