# Runbook de diagnostic Kubernetes

- **Pod `Pending`** : exécuter `kubectl describe pod <pod> -n devops-s4` et `kubectl get events -n devops-s4 --sort-by=.lastTimestamp` pour vérifier les ressources CPU/RAM (`requests`) et l'état du nœud.
- **`ErrImagePull` / `ImagePullBackOff`** : contrôler le nom et le tag d'image dans `kubectl describe pod <pod> -n devops-s4`, puis restaurer avec `kubectl rollout undo deployment/nginx-deployment -n devops-s4`.
- **`CrashLoopBackOff`** : inspecter `kubectl logs <pod> -n devops-s4`, `kubectl logs <pod> --previous -n devops-s4` et les sondes `livenessProbe` / `readinessProbe`.
- **Service sans Endpoints** : vérifier `kubectl get endpoints -n devops-s4` et comparer `spec.selector` du Service avec `kubectl get pods --show-labels -n devops-s4`.