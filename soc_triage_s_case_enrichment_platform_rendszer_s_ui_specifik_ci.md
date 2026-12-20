# SOC Triage & Case Enrichment Platform — Rendszer- és UI-specifikáció

## 1. Cél és hatókör
Egy olyan webalapú **Analyst Workbench** megtervezése, amely a **Tier 1 SOC triage**, az **IOC/Case enrichment** és a **CVE/KEV radar** feladatait fogja össze, miközben a **DFIR / Malware / Mobile (GMOB)** irányhoz is illeszkedik (strukturált riportok és bizonyíték-naplózás importálásával, nem saját sandbox üzemeltetésével).

### Tervezett architektúra
- **Frontend:** Vue.js (SPA) — operátori munkafelület, szűrők, timeline, IOC-dúsítási nézet, riport-export.
- **Külső API-aggregáció:** GraphQL — incidensek, observable-ök, CVE-k és ticket-állapotok egyetlen lekérdezésben történő összefűzése.
- **Belső / gépek közötti réteg:** gRPC — ingest/worker szolgáltatások, hash/audit-stream, Redisből kiszolgált külső API-lekérdezők.
- **Aszinkron feldolgozás:** Háttér-queue (cache, rate-limit, retry) a külső threat-intel és CVE API-k tehermentesítésére.
- **Cache:** Redis — enrichment TTL cache, rate-limit számlálók, queue/retry állapot, rövid életű session/lookup adatok.
- **Adatbázis:** MongoDB — riasztások, case-ek, observable-ök, CVE/KEV rekordok, connector-konfiguráció és audit/chain-of-custody napló tartós tárolása.
- **Futtatás:** Redis, MongoDB és az alkalmazás-szolgáltatások Dockerben; a szolgáltatások `docker-compose` fájlban, az alkalmazás-image-ek `Dockerfile`-ban.

---

## 2. Weboldal felépítése és nézetek (Vue.js)

### 2.1 Felső sáv (Global Header)
- **Környezet- és kapcsolatjelző:** API/gRPC/Queue/Redis/MongoDB állapot (pl. `Degraded`, `Rate-Limited`, `Healthy`).
- **Gyors IOC/CVE kereső:** azonnali ugrás IP, domain, SHA-256 hash vagy `CVE-YYYY-NNNN` alapján.
- **Időablak- és súlyosságszűrő:** `15m`, `1h`, `24h`, `7d` + `Critical`, `High`, `Medium`, `Low`.
- **Elemző profil / szerepkör:** `Analyst`, `Senior/DFIR`, `Read-Only` (auditált műveletekhez).

### 2.2 Bal oldali navigáció
1. **Alert Queue (Triage)** — bejövő riasztások előszűrése.
2. **Cases (Incidents)** — eszkalált ügyek, timeline, bizonyíték-napló.
3. **IOC & Enrichment Explorer** — observable-ök keresése, Redis cache-állapot, manuális frissítés.
4. **CVE & KEV Radar** — friss sebezhetőségek és érintett eszközök/csomagok.
5. **Connectors & Integrations** — webhook/ticket adapterek, API-kvóták, sandbox-riport import.
6. **Audit & Chain of Custody** — hitelesített műveleti és letöltési/elemzési napló.

---

## 3. Részletes funkcionális követelmények nézetenként

### 3.1 Alert Queue (Triage)
- **Lista / táblázat:** ID, beérkezési idő, forrás (SIEM/EDR/Webhook), súlyosság, státusz (`New`, `Triaging`, `Escalated`, `False Positive`, `Closed`), hozzárendelt elemző, kapcsolódó IOC-szám.
- **Gyors műveletek:** státuszváltás, saját magra assignment, `Enrich now` (háttér-feladat indítása), `Promote to Case`.
- **Tömeges műveletek:** azonos szabály-ID-jú *False Positive* riasztások lezárása indoklással.

### 3.2 Case Workspace (Incidents)
- **Összefoglaló kártya:** leírás, MITRE ATT&CK tagek (opcionális), érintett hostok/mobil eszközök, külső ticket-kulcs (pl. Jira/ServiceNow/TheHive mock).
- **Idővonal (Timeline):** riasztások, elemzői jegyzetek, státuszváltások, dúsítási találatok kronologikusan.
- **Observable-ök (IOC) tábla:** típus (`IP`, `Domain`, `URL`, `SHA-256`, `Package`), érték, reputációs összegzés, utolsó frissítés, cache TTL.
- **Külső elemzési riportok csatolása:** statikus/dinamikus sandbox vagy mobil (GMOB) elemzés JSON/SARIF/markdown összefoglalójának beemelése.
- **Export:** egy kattintásos **Markdown / JSON incidens-riport** generálás (konferencia-esettanulmány vagy átadás alapjához).

### 3.3 IOC & Enrichment Explorer
- **Dúsítási kártyák (cache-tudatos):**
  - IP/Domain: reputáció, ASN/ország, kapcsolódó aktív riasztások.
  - Hash (SHA-256): ismert malware-család/címke (ha külső forrásból elérhető), fájlméret/típus.
  - Csomag/függőség: ismert sebezhetőségek.
- **Átláthatóság:** egyértelmű jelzés, hogy az adat friss lekérés vagy cache-elt (`Cached`, `Stale`, `Quota Exceeded`), manuális `Force Refresh` gombbal.

### 3.4 CVE & KEV Radar
- **Források:** NIST NVD CVE API 2.0 (paginált szinkron) + CISA KEV jelölés + opcionálisan OSV.dev csomag-korreláció.
- **Szűrők:** CVSS küszöb, `KEV only`, publikálás dátuma, kulcsszó/CPE.
- **Asset-kapcsolat:** egyszerű eszköz-/szoftverleltárral való összevetés („érintheti a környezetet”).

### 3.5 Connectors & Integrations
- **Ticket / Alert Ingest:** webhook végpont + mock adapter (új incidens létrehozása, státusz-visszaírás).
- **API-kulcsok és kvóták:** maszkelt kulcs-státusz, Redis rate-limit számlálók, hibás hívások naplója.

### 3.6 Audit & Chain of Custody
- **Immutable-jellegű eseménynapló:** ki, mikor, melyik `Case`/`IOC`/`Artifact` felett végzett műveletet (megtekintés, export, státuszváltás, hash-ellenőrzés).
- **Bizonyíték-kezelés (alap):** fájl/riport SHA-256 lenyomatának rögzítése és ellenőrzése.

---

## 4. Backend- és adatáramlási szerződések (vázlat)

### 4.1 Adattárolás és cache
- **Redis (cache és rövid életű állapot):**
  - IOC/CVE enrichment eredmények TTL-lel (`Cached` / `Stale` jelzéshez).
  - Külső API rate-limit számlálók és kvótaállapot.
  - Háttér-queue, retry és worker lockok.
  - Gyors lookup kulcsok (pl. `observable:{type}:{value}`), amelyek lejárat után újra a MongoDB-ből vagy külső API-ból töltődnek.
- **MongoDB (tartós adat):**
  - `alerts`, `cases`, `observables`, `cves`, `connectors`, `audit_events`, `users` / RBAC.
  - Case timeline, bizonyíték-hash-ek, importált sandbox/GMOB riport-metaadatok.
  - A cache miss vagy `Force Refresh` után a friss enrichment eredmény ide is visszakerül, hogy a UI és az audit tartós maradjon.
- **Adatáramlás:** GraphQL / gRPC → Redis (ha van érvényes cache) → MongoDB (tartós rekord) → külső API (csak miss, stale vagy force refresh esetén).

### 4.2 gRPC szolgáltatások (belső)
- `IngestService`: `SubmitAlert(AlertEvent)` -> `IngestAck`
- `EnrichmentWorkerService`: `EnqueueEnrichment(ObservableRef)` -> `JobStatus`, `StreamUpdates(CaseId)` -> `stream EnrichmentResult`
- `CveSyncService`: `TriggerSync(SyncParams)` -> `SyncSummary`
- `CustodyService`: `RecordEvent(CustodyEvent)` -> `CustodyReceipt`

### 4.3 GraphQL réteg (UI felé)
- **Query-k:** `alerts(...)`, `case(id)`, `observable(type, value)`, `cves(filter)`, `auditLogs(caseId)`.
- **Mutation-ök:** `triageAlert(...)`, `createCaseFromAlert(...)`, `requestEnrichment(...)`, `exportCaseReport(...)`.
- **Subscription-ök (opcionális):** `caseUpdated(id)` a valós idejű enrichment és státuszfrissítésekhez.

---

## 5. Biztonsági alapelvek (portfólió- és interjúszint)
- **Auth & RBAC:** hitelesítés és jogosultság-ellenőrzés a GraphQL és gRPC rétegen is.
- **SSRF-védelem:** külső URL/IOC feldolgozásnál strict allowlist/schema-ellenőrzés, belső IP-tartományok tiltása.
- **Titokkezelés:** API-kulcsok, Redis- és MongoDB-kapcsolati adatok környezeti változóban / secret store-ban, soha nem a frontendben.
- **Input-validáció & rate limit:** GraphQL query-mélység/bonyolultság korlát, ingest payload méretlimit; a rate-limit számlálók Redisben élnek.
- **Adatréteg-hozzáférés:** MongoDB és Redis csak a belső hálózaton, Docker Compose service-néven érhető el; a frontend közvetlenül nem kapcsolódik hozzájuk.

---

## 6. Docker és helyi futtatás
- **`docker-compose.yml`:** Redis, MongoDB, backend (GraphQL + gRPC), worker és Vue frontend szolgáltatások egy stackben.
- **`Dockerfile`:** alkalmazás-image-ek (backend, worker, frontend build).
- **Hálózat és volume:** belső Docker-hálózat; MongoDB és Redis tartós volume a helyi fejlesztéshez.
- **Környezeti változók:** `REDIS_URL`, `MONGODB_URI` és a külső API-kulcsok compose / `.env` fájlból.
- **Egészség:** a Global Header `Healthy` / `Degraded` jelzése Redis, MongoDB, API és queue állapotából számolódik.

---

## 7. Javasolt MVP-sorrend
1. **1. hét:** Docker Compose (Redis + MongoDB), Auth/RBAC alap, Alert Queue + Case Workspace váz, GraphQL olvasási réteg, mock ingest.
2. **2. hét:** gRPC enrichment worker + Redis queue + Redis TTL cache (IP/hash/domain) + MongoDB tartós IOC rekordok + Vue dúsítási panel.
3. **3. hét:** NVD CVE 2.0 + KEV szinkron MongoDB-be és CVE Radar nézet + ticket webhook/státusz-visszaírás.
4. **4. hét:** Audit/Chain-of-Custody napló MongoDB-ben, sandbox/GMOB riport-import, Markdown/JSON export, SSRF/validációs tesztek.