# Stratégie de réindexation GV Cluster ELK post-upgrade

## 1. Analyse préalable

### Inventaire des index

```bash
# Mapping des index par taille et criticité
GET _cat/indices?v&s=store.size:desc&h=index,docs.count,store.size,pri,rep

# Identifier les index avec mappings incompatibles
GET _all/_mapping?filter_path=**.properties
```

**Points de décision** : quels index nécessitent vraiment une réindexation vs un simple upgrade in-place ? Les index en lecture seule (logs historiques) peuvent souvent rester tels quels si la version source/cible le permet.

---

## 2. Stratégie de priorisation

| Priorité | Type d'index | Approche |
|----------|--------------|----------|
| P0 | Index actifs (ingestion en cours) | Réindex avec alias rolling |
| P1 | Index critiques métier (< 6 mois) | Réindex par batch nocturne |
| P2 | Archives (> 6 mois) | Snapshot/restore ou réindex différé |
| P3 | Index obsolètes | Purge ou archivage cold/frozen |

---

## 3. Architecture de réindexation

### Option A : Réindexation intra-cluster

Si capacité disque suffisante (environ 70 To libres minimum).

```json
POST _reindex?wait_for_completion=false&slices=auto
{
  "source": { 
    "index": "logs-2024.*", 
    "size": 5000 
  },
  "dest": { 
    "index": "logs-v2-2024" 
  },
  "script": { 
    "source": "/* transformations mapping */" 
  }
}
```

### Option B : Remote reindex (cluster staging temporaire)

1. Provisionner un cluster transitoire
2. Réindexer par segments avec throttling
3. Basculer les alias en fin de migration

```json
POST _reindex
{
  "source": {
    "remote": {
      "host": "https://old-cluster:9200",
      "username": "user",
      "password": "pass"
    },
    "index": "logs-*"
  },
  "dest": {
    "index": "logs-v2"
  }
}
```

---

## 4. Paramétrage performance

### Optimisation des index destination

```json
PUT logs-v2-*/_settings
{
  "index.refresh_interval": "-1",
  "index.number_of_replicas": 0,
  "index.translog.durability": "async"
}
```

### Throttling pour préserver la production

```json
POST _reindex?requests_per_second=5000
```

### Calcul de durée estimée

- Débit : 5000 docs/s avec documents moyens de 2 Ko
- Volume : 34 To
- **Durée estimée : 3-4 jours**

Ajuster selon la charge cluster et les ressources disponibles.

---

## 5. Orchestration et monitoring

### Suivi des tasks en cours

```bash
GET _tasks?detailed=true&actions=*reindex
```

### Dashboard de progression

```bash
GET _cat/indices/logs-v2-*?v&s=index
```

### Points de contrôle

- **Heap JVM** : ne pas dépasser 75%
- **Thread pools** : write/search
- **Disk watermarks** : surveiller les nœuds data
- **CPU/IO** : éviter la saturation

### Métriques clés à monitorer

```bash
# Santé cluster
GET _cluster/health

# Stats nœuds
GET _nodes/stats/jvm,thread_pool,fs

# Pending tasks
GET _cluster/pending_tasks
```

---

## 6. Plan de rollback

1. **Conserver les index source** jusqu'à validation complète
2. **Snapshots incrémentaux** avant chaque batch
3. **Alias** permettant le switch instantané

### Configuration des alias

```json
POST _aliases
{
  "actions": [
    { "remove": { "index": "logs-old", "alias": "logs" }},
    { "add": { "index": "logs-v2", "alias": "logs" }}
  ]
}
```

GET _cat/indices?v&h=index,pri,rep,store.size,pri.store.size,docs.count&s=pri.store.size:asc

---

## 7. Checklist pré-migration

- [ ] Backup/snapshot complet du cluster
- [ ] Validation des mappings cibles
- [ ] Estimation espace disque disponible
- [ ] Fenêtre de maintenance définie
- [ ] Alerting configuré (Prometheus/Grafana)
- [ ] Runbook rollback documenté
- [ ] Communication équipes métier

---

## 8. Post-migration

- [ ] Réactiver refresh_interval (30s ou 1s selon usage)
- [ ] Remonter les réplicas
- [ ] Valider les counts documents
- [ ] Tests fonctionnels dashboards Kibana
- [ ] Supprimer les index source après validation
- [ ] Documenter les changements de mapping

---

## Questions à clarifier

- Version source → version cible ?
- Transformations de mapping à appliquer (champs, types) ?
- Contrainte de downtime acceptable pour l'ingestion ?
- Budget infrastructure pour cluster transitoire ?


