# Retour d'expérience — Atelier Semaine 4

Cet atelier m'a permis d'articuler trois niveaux complémentaires sous Linux : les manifestes Kubernetes bruts, le templating avec Helm et la gestion d'infrastructure déclarative avec Terraform. L'observation de la chaîne `Deployment -> ReplicaSet -> Pods` lors du scaling et de la suppression volontaire d'un Pod a illustré concrètement la boucle de réconciliation qui assure le self-healing.

Les tests de mise à jour (`nginx:1.27-alpine`), de panne simulée (`ImagePullBackOff`) et de retour arrière (`kubectl rollout undo`) ont montré l'intérêt de combiner des sondes HTTP, des bornes CPU/mémoire et les commandes `describe`, `logs` et `events`. Enfin, Helm facilite le paramétrage par valeurs et le suivi des révisions d'une release, tandis que Terraform impose de relire systématiquement `terraform plan` avant `apply` ou `destroy` sans jamais versionner le fichier d'état ni le `kubeconfig`.
EOF
