
# RUNBOOK UPGRADE ELASTICSEARCH  
### Cluster 5 nœuds – 29 To – Upgrade 8.12 → 8.19.5  
**Mode : Rolling upgrade sans déplacement de shards**

## 0. Objectif
- Mettre à jour Elasticsearch 8.12.x → 8.19.5
- Sans relocation massive
- Continuité de service assurée
- Prépare le terrain pour séparation hot/warm ultérieure

## 1. Pré-requis

### 1.1. Santé du cluster
```bash
GET _cluster/health?pretty
GET _cat/shards?v
GET _cluster/settings?include_defaults=true
```

### 1.2. Snapshot (incrémental)
```bash
PUT _snapshot/upgrade_repo/pre-8.19.5?wait_for_completion=true
{
  "include_global_state": true
}
```

### 1.3. Réduction ingestion (optionnel)
- Throttle Logstash / Beats / Elastic Agent

---

## 2. Principes
- Pas de `cluster.routing.allocation.exclude`
- Rolling restart simple
- Recovery locale via `store` (pas réseau)
- Conserver `path.data`

---

## 3. Rolling Upgrade Node-by-Node

### Étape 0 – Flush global
```bash
POST _flush/synced
```

### Étape 1 – Réduire ingestion (optionnel)

### Étape 2 – Stopper le nœud
```bash
sudo systemctl stop elasticsearch
# ou
docker stop es-node-01
```

### Étape 3 – Upgrade binaire → 8.19.5
```bash
sudo apt-get update && sudo apt-get install elasticsearch=8.19.5
# ou
docker pull docker.elastic.co/elasticsearch/elasticsearch:8.19.5
```

### Étape 4 – Redémarrer
```bash
sudo systemctl start elasticsearch
# ou
docker start es-node-01
```

### Étape 5 – Vérifications
```bash
GET /
GET _cat/nodes?v
GET _cat/recovery?v
GET _cluster/health?pretty
```

Recovery attendue : `type = store`.

### Étape 6 – Procéder au nœud suivant
Répéter pour node-02 → node-05.

---

## 4. Réglages gros volume (29 To)

### Recovery speed
```bash
PUT _cluster/settings
{
  "persistent": {
    "indices.recovery.max_bytes_per_sec": "100mb"
  }
}
```

### Watermarks (si nœuds pleins)
```bash
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.disk.watermark.low": "85%",
    "cluster.routing.allocation.disk.watermark.high": "90%"
  }
}
```

---

## 5. Post-upgrade
```bash
GET _cat/nodes?v&h=name,ip,version,roles
```
Tous les nœuds doivent être en 8.19.5.

Surveiller : GC, latence, threadpools, recovery, allocation.

---

## 6. Séparation Hot/Warm
À faire ultérieurement.
Peut provoquer plusieurs To de déplacement → nécessite sa propre fenêtre.

---

## 7. Tableau de suivi
| Nœud | Arrêt OK | Upgrade OK | Recovery locale | Cluster GREEN | Validé |
|------|----------|------------|------------------|----------------|--------|
| node-01 | ☐ | ☐ | ☐ | ☐ | ☐ |
| node-02 | ☐ | ☐ | ☐ | ☐ | ☐ |
| node-03 | ☐ | ☐ | ☐ | ☐ | ☐ |
| node-04 | ☐ | ☐ | ☐ | ☐ | ☐ |
| node-05 | ☐ | ☐ | ☐ | ☐ | ☐ |
