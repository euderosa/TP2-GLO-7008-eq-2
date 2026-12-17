# Description de la remise

### Nom complet: David Dionne-Pelletier
### NIP: 536 889 179
### Liste des codes et descriptions des fonctionnalités sélectionnées:
- (FA32) Prometheus ==> 5%
- (FA34) Grafana ==> 10%
- (FA41) ArgoCD ==> 15%

### Directives nécessaires à la correction
1. `kind create cluster --config cluster.yaml`
2. Installer le contrôleur ingress-nginx (manifest pour Kind).
3. `kubectl apply -f ./submission`
4. L'application répond sur http://localhost, :81 ou :82 selon le nœud où
   tourne le contrôleur ingress-nginx (voir cluster.yaml).
   - Frontend : `/`
   - API (api-gateway) : `/api/...` (ex. `/api/health`)
   - Admin (feedback-api) : `/admin/feedback`

### Commentaires généraux:
- Images publiques sur DockerHub : `davidace202/<service>:submission`.
- L'image logic-api a été reconstruite avec `Werkzeug==2.0.3` et `nltk==3.8.1` :
  le Dockerfile d'origine ne démarre plus (ImportError `url_quote` avec Werkzeug 3).
- feedback-api écoute sur le port 80 dans le conteneur. Sa base SQLite est
  persistée dans un PVC monté sur `/usr/db`.