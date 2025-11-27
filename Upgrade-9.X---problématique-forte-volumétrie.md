# Upgrade Elasticsearch 8.19 → 9.2 (34 To)  
## Stratégie complète sans cluster parallèle (Rolling Upgrade In-Place)

---

##  1. Contexte et contraintes

Ce plan couvre un upgrade **in-place** du cluster Elasticsearch **8.19 → 9.2** avec **34 To** de données, **sans cluster parallèle** (pas de Blue/Green), en minimisant les risques de downtime.

Avec une telle volumétrie, l’upgrade repose essentiellement sur :

- une **préparation stricte** (80 % du succès),
- un **rolling upgrade chirurgical** node par node,
- une **gestion maîtrisée du rebalancing**,
- une **stabilisation post-upgrade** rigoureuse.

---

##  2. Risques majeurs d’un upgrade in-place (34 To)

- Rebalancing massif (heures/jours)
- Surutilisation réseau / I/O
- Indices incompatibles 9.x → cluster bloqué en yellow/red
- Pipelines ingest cassés (deprecated processors)
- Dashboards Kibana brisés
- Ingestion ralentie ou stoppée temporairement
- Recovery très lent sur hot/warm/cold tiers

---

##  3. Stratégie globale en 3 phases

### ✔ Phase 1 — Préparation (7 jours)  
### ✔ Phase 2 — Rolling upgrade node par node (1 à 2 jours)  
### ✔ Phase 3 — Stabilisation complète (3 à 10 jours)

---

#  PHASE 1 — PRÉPARATION (OBLIGATOIRE)

## 1.1. Analyse des dépréciations (bloquant)

Exporter en CSV, corriger toutes les incompatibilités 9.x :

- analyzers legacy  
- mappings `_type` résiduels  
- deprecated ingest processors  
- index templates non composables  
- ILM legacy  

**Aucune ligne critique ne doit rester.**

---

## 1.2. Normalisation des shards (critique)

Objectif avant upgrade :
- **shards hot = 30–60 Go**
- **shards warm = 60–120 Go**
- **pas de shard < 10 Go**
- **pas de réallocation en cours**

Actions possibles :
- shrink  
- split  
- forcemerge  
- rollover  

---

## 1.3. Réduction de la charge avant upgrade

- réduire ingestion de 30–40 %  
- désactiver reindexing lourd  
- suspendre jobs ML  
- limiter ingest enrich/geoIP/fingerprint  
- pause sur pipelines coûteux

---

## 1.4. Snapshot full (obligatoire)
Vérifier checksums + restore test minimal.

---

## 1.5. Mises à jour préalables
- Templates → 100% en “Composable Index Templates”  
- ILM → politique uniformisée et compatible 9.x  
- Pipelines ingest mis à jour  
- Kibana → préparer artefacts et plugins

---

#  PHASE 2 — ROLLING UPGRADE NODE PAR NODE

Durée typique : 1 à 2 jours  
Ordre conseillé :

1. Coordinating nodes  
2. Master nodes  
3. Ingest nodes  
4. Hot nodes  
5. Warm nodes  
6. Cold/Frozen nodes  

---

## 2.1. Préparation du node avant upgrade

### Désactiver relocalisation :
PUT /_cluster/settings
{
"transient": {
"cluster.routing.allocation.enable": "primaries"
}
}

### Arrêter ingestion vers ce node :
Couper outputs Logstash / Beats / OTEL Collector.

---

## 2.2. Upgrade du node

1. `systemctl stop elasticsearch`  
2. Installer paquet ES 9.2 (RPM/DEB/TAR)  
3. `systemctl start elasticsearch`  

Attendre :
GET /_cat/health
> Node = GREEN / cluster = YELLOW tolérable / pas de shards “initializing” prolongés.

---

## 2.3. Réactiver réallocation
PUT /_cluster/settings
{
"transient": {
"cluster.routing.allocation.enable": "all"
}
}

### Attendre stabilisation complète :
- plus de relocating shards  
- heap < 70 %  
- I/O disque stabilisé  
- pas de GC longs  

Seulement ensuite → passer au node suivant.

---

# PHASE 3 — STABILISATION POST-UPGRADE (3 à 10 jours)

## 3.1. Rebalancing contrôlé
Ajuster :
cluster.routing.allocation.cluster_concurrent_rebalance=1
cluster.routing.allocation.node_concurrent_recoveries=2


## 3.2. Monitoring intensif
Surveiller :
- heap  
- GC (ZGC optimisé)  
- temps de merge/refresh  
- latences ingest  
- erreurs pipelines ingest  
- performances OTEL (logs/metrics/traces)  

---

## 3.3. Réactiver ingestion, ML & pipelines

- Remettre ingestion normal progressivement  
- Réactiver jobs ML  
- Tester Watcher / Rules / Alerts  
- Vérifier dashboards Kibana 1 par 1  

---

#  GO / NO-GO UPGRADE CHECKLIST

### ✔ Cluster GREEN depuis 48h  
### ✔ Aucun indice “unassigned”  
### ✔ Aucune dépréciation critique  
### ✔ Snapshot complet validé  
### ✔ Shards normalisés  
### ✔ ILM & templates conformes 9.x  
### ✔ Ingestion réduite pendant la fenêtre  
### ✔ Tiers cold/frozen stables  
### ✔ Aucun reindex massif en cours  

Si un seul point est KO → **NO-GO**.

---

#  Durées réalistes

| Étape | Durée |
|------|--------|
| Préparation | 1 semaine |
| Rolling upgrade | 1–2 jours |
| Stabilisation | 3–10 jours |


---

#  Résumé 

Le passage de **8.19 → 9.2** avec **34 To** et **sans cluster parallèle** repose sur une stratégie **in-place en rolling upgrade**.  
La préparation représente 80 % du succès : shards, pipelines, ILM, templates, dépréciations.  
Le rolling upgrade doit être strict, séquentiel et surveillé.  
La stabilisation est longue à cause du volume et du rebalancing.  
Cette approche permet une migration **sans downtime** (quelques minutes côté Kibana), tout en limitant les risques opérationnels.



