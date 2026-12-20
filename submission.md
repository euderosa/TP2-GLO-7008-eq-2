# Description de la remise

### Nom complet: David Dionne-Pelletier et Adote Fabrice Tossou
### NIP: 536 889 179 et 536 957 629
### Liste des codes et descriptions des fonctionnalités sélectionnées:
- (FA32) Monitoring des ressources (CPU, mémoire) avec Prometheus (cAdvisor) ==> 5%
- (FA34) Visualisation avec Grafana : source Prometheus et tableau de bord provisionnés automatiquement ==> 10%
- (FA41) Déploiement continu avec ArgoCD (synchronisation automatique, prune et self-heal) ==> 15%

### Directives nécessaires à la correction
1. `kind create cluster --config cluster.yaml`
2. Installer le contrôleur ingress-nginx sur le control-plane :
   kubectl label node kind-control-plane ingress-ready=true
   kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.15.1/deploy/static/provider/kind/deploy.yaml
   kubectl wait -n ingress-nginx --for=condition=ready pod -l app.kubernetes.io/component=controller --timeout=180s
3. Installer ArgoCD (requis pour FA41, avant l'étape 4) :
   kubectl create namespace argocd
   kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
   kubectl wait --for condition=established crd/applications.argoproj.io --timeout=120s
4. `kubectl apply -f ./submission`
5. L'application répond sur http://localhost :
   - Frontend : `/`
   - API (api-gateway) : `/api/...`
   - Admin (feedback-api) : `/admin/feedback`
   - Grafana : `/admin/grafana` (admin / glo4008), tableau de bord « TP2 - Ressources »
6. Prometheus : `kubectl -n monitoring port-forward svc/prometheus 9090:9090`, puis http://localhost:9090/targets
7. ArgoCD : `kubectl -n argocd port-forward svc/argocd-server 8443:443`, puis https://localhost:8443
   (utilisateur admin, mot de passe dans le secret `argocd-initial-admin-secret`).
   L'Application `sentence-analyzer` synchronise `submission/` depuis https://github.com/euderosa/TP2-GLO-7008-eq-2 (branche main).
8. Si `/admin/grafana` affiche le frontend dans le navigateur, c'est le service worker du
   frontend : faire Ctrl+Shift+R ou utiliser une fenêtre privée.

### Commentaires généraux:
- Images publiques sur DockerHub : `davidace202/<service>:submission`.
- L'image logic-api a été reconstruite avec `Werkzeug==2.0.3` et `nltk==3.8.1` :
  le Dockerfile d'origine ne démarre plus (ImportError `url_quote` avec Werkzeug 3).
- feedback-api écoute sur le port 80 dans le conteneur. Sa base SQLite est
  persistée dans un PVC monté sur `/usr/db`.
- Sans ArgoCD installé, seul `argocd.yaml` échoue : le reste de l'application se déploie normalement.