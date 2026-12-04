## Exercice 5 : Création d'alertes avancées

Nous avons mis en place Alertmanager avec MailHog et créé différentes équipes.

Nous voulons maintenant créer plusieurs alertes dans nos nouveaux fichiers de règles, afin de superviser les ressources système, les conteneurs et le fonctionnement de notre application.

### 1. Alertes système (`system.yml`)

Créez deux alertes qui alertent la team Ops :

- **HostHighCPUUsage** : utilisation moyenne du CPU supérieure à 80 % pendant 1 minute.
- **HostHighMemoryUsage** : utilisation de la RAM supérieure à 80 % pendant 1 minute.

Ces deux alertes doivent avoir une sévérité `warning`.

### 2. Alertes conteneurs (`containers.yml`)

Créez deux alertes qui alertent la team Ops :

- **CadvisorDown** : cAdvisor est inaccessible depuis au moins 30 secondes. Sévérité `critical`.
- **ContainerHighCPUUsage** : un service Docker Compose utilise plus de 80 % d'un cœur logique pendant 1 minute. Sévérité `warning`.

### 3. Alertes applicatives (`application.yml`)

Ajoutez deux alertes qui alertent la team Dev :

- **HighPaymentFailureRate** : plus de 20 % des paiements échouent pendant au moins 30 secondes. Sévérité `critical`.
- **DemoAppHighLatency** : le p95 de latence d'une route HTTP dépasse 1 seconde pendant au moins 30 secondes. Sévérité `warning`.

### 4. Contraintes

Chaque alerte doit contenir :

- une expression PromQL adaptée ;
- une durée minimale (`for`) ;
- un label `severity` ;
- un label `team` ;
- un label `categorie` ;
- un résumé et une description explicites.

Utilisez les annotations dynamiques (`$labels` et `$value`) lorsque cela est pertinent.

### 5. Validation

Vérifiez la syntaxe de vos fichiers avec `promtool`, rechargez Prometheus et vérifiez que les nouvelles alertes sont correctement chargées.

Testez vos alertes en simulant des incidents ou en modifiant temporairement leurs seuils.

Vérifiez que les notifications sont envoyées aux bonnes équipes dans MailHog et que la résolution des incidents est correctement notifiée.

Rétablissez les seuils initiaux après vos tests.