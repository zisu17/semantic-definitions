# GraphDB 계보와 배포

[메타데이터와 지표 계보를 위한 GraphDB 설계](https://zisu17.github.io/data/text2sql-metadata-lineage-graph-design/)의 노드·관계 계약을 따릅니다.

## 그래프 범위

정의 노드는 `Model`, `Dataset`, `Field`, `Metric`입니다. 모두 `Definition` 라벨을 함께 가집니다. 물리 카탈로그는 `Table`, `Column`입니다. 운영 노드는 `ActiveVersion`, `LoadRun`, `CatalogRun`을 사용합니다. 온톨로지와 매핑 파일은 이 그래프에 적재하지 않습니다.

| 관계 | 시작 → 종료 | 의미 |
|---|---|---|
| `HAS` | Model→Dataset, Dataset→Field, Model/Dataset→Metric, Table→Column | 소속 |
| `DERIVED_FROM` | Dataset→Table, Field→Column, Metric→Field | 데이터 소스와 지표 계보 |
| `JOINS` | Dataset→Dataset | Ossie에 선언된 조인 규칙 |
| `REFERENCES` | Table→Table | DB에 선언된 외래키 |
| `BUILT_FROM` | Table→Table, Column→Column | dbt 계보. 이 테이블·컬럼을 저 테이블·컬럼으로 만든다(`--lineage`를 줄 때만). Table 관계의 `via`는 만드는 dbt 모델, Column 관계의 `transform`은 계산이 끼었는지다 |

SQL 조회문을 `source`로 쓰는 데이터셋은 단일 물리 테이블을 소스로 갖지 않으므로 Dataset→Table을 만들지 않습니다. 조회문의 출력 필드는 실제 입력 Column에 연결하고 고정 JOIN 키는 해당 데이터셋의 Metric→Field 계보에 `join` 역할로 연결합니다. Metric→Field 관계의 `roles`에는 그 필드가 지표에서 맡는 역할(`measure`·`condition`·`join`)이 모두 들어가고, `role`은 예전 독자를 위해 대표 값 하나(measure > condition > join)를 둡니다.

데이터셋 `source`가 `[catalog.][schema.]table` 식별자이면 테이블, 아니면 조회문으로 봅니다(플러그인 `t2s`와 같은 규칙). JOINS의 `n_to_1`은 `to_columns`가 대상 데이터셋의 기본키나 고유 키와 집합으로 같으면 참입니다. 키 컬럼의 순서는 보지 않습니다.

현재 Olist 정의는 글 작성 당시보다 커졌습니다. 2026-11-24 기준(정의 번호 11) 계획에는 Model 1, Dataset 10, Field 61, Metric 28, Table 8, Column 47로 총 155개 노드가 있습니다. 운영 노드가 처음 게시되면 ActiveVersion·LoadRun·CatalogRun이 각각 하나씩 추가됩니다. 관계는 `HAS` 146, `DERIVED_FROM` 148, `JOINS` 9로 총 303개입니다. 따라서 블로그에 기록된 과거 데이터의 118개 노드·181개 관계와 수치가 같지 않습니다.

## 게시

`DATABASE_URL`로 원본 DB에 접속할 수 있어야 실제 테이블·컬럼과 외래키를 확인할 수 있습니다.

```bash
python -m pip install -e .
export DATABASE_URL='sqlite:////절대/경로/olist.db'
semantic-graph plan definitions/olist/sales.ossie.yaml --tenant olist --source-id olist
```

`diagnostics`가 비었는지 확인한 뒤 `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD`를 설정합니다.

```bash
semantic-graph publish definitions/olist/sales.ossie.yaml --tenant olist --source-id olist
```

### Databricks와 dbt 계보

창고가 Databricks면 `DATABASE_URL`을 읽기 전용 토큰 주소로 주고, 정의의 `source`가 가리키는 스키마를 `--catalog`·`--schema`로 맞춥니다. 드라이버는 `pip install ".[databricks]"`로 함께 설치합니다.

```bash
export DATABASE_URL='databricks://token:<읽기 전용 토큰>@<호스트>?http_path=<창고 경로>&catalog=olist&schema=silver'
semantic-graph plan definitions/olist/sales.ossie.yaml --tenant olist_dbx --source-id databricks \
  --catalog olist --schema silver --lineage lineage.json
```

`--lineage`는 dbt 계보 JSON입니다. Data Mates의 `GET /api/v1/lineage` 응답(표의 `phys`, `modelEdges`, `columnEdges`)을 그대로 저장해 줍니다. 계보에 나온 표(Bronze·Gold 포함)를 Table·Column으로 만들고 `BUILT_FROM`을 더합니다. 계보가 가리키는 표나 컬럼이 창고에 없으면 `diagnostics`가 되어 게시를 막습니다. 정의 버전은 바뀌지 않습니다.

- `--lineage`를 주고 게시하면 그 원천(`source_id`)의 `BUILT_FROM`을 통째로 바꿉니다. 없어진 의존이 남지 않습니다.
- `--lineage` 없이 게시하면(정의만 바뀐 경우) `BUILT_FROM`은 그대로 둡니다.
- 창고에서 사라진 컬럼은 지우지 않고 `removed_at`을 찍습니다. 다시 나타나면 지웁니다. Graph MCP의 영향도 조회가 이 값을 함께 돌려줍니다.
- Table·Column에는 창고의 설명(`comment`)도 실립니다.

`version`은 Ossie 파일의 바이트 내용 해시입니다. 새 정의를 복합 키로 적재하고 `ActiveVersion.commit`을 전환한 뒤 이전 정의 노드를 제거합니다. 이 과정은 한 트랜잭션에서 실행합니다. Table·Column은 물리 복합 키로 재사용합니다. `LoadRun`과 `CatalogRun`은 게시할 때마다 하나씩 기록합니다.

정의는 `(tenant, model, version, id)`, Table은 `(tenant, source_id, catalog, schema, name)`, Column은 `(tenant, source_id, catalog, schema, table, name)`으로 식별합니다. 게시기는 이 세 복합 유일 제약과 `ActiveVersion(tenant, model)`, `CatalogLock(tenant, source_id)` 제약을 생성합니다. 현재 게시기는 CatalogLock 노드를 만들지 않습니다.

게시기는 정의 검색용 전문 검색 인덱스 `definition_text`도 만듭니다. `Definition` 노드의 `ref`, `name`, `description`, `synonyms`를 Lucene 전문 검색으로 색인하고, Graph MCP의 `graph_search_definitions`가 이 인덱스의 관련도 점수(Lucene 기본 BM25)로 결과를 정렬합니다. 분석기는 `cjk`입니다. 한글을 두 글자씩 잘라 색인하므로 `매출`로 `매출액`도 찾습니다. 인덱스는 `IF NOT EXISTS`로 만들기 때문에 필드나 분석기를 바꾸려면 `DROP INDEX definition_text`를 실행한 뒤 다시 게시합니다. 인덱스가 아직 없는 그래프에서는 Graph MCP가 예전 부분 일치 검색을 씁니다.

## CI

두 워크플로가 있습니다. 둘 다 GitHub의 일반 러너(`ubuntu-latest`)에서 돕니다. Databricks와 Neo4j AuraDB가 인터넷에서 닿기 때문입니다.

| 워크플로 | 언제 | 하는 일 |
|---|---|---|
| `checks.yml` | PR | 단위 테스트, ① `t2s check --static` ② `t2s check`(창고에서 담당자 예상값 대조) ③ `semantic-graph plan`의 `diagnostics`가 비었는지. ②③은 `GRAPH_DATABASE_URL`이 있을 때만 |
| `graphdb.yml` | `main` 반영 | 계획 확인 후 게시. 저장소 변수 `GRAPHDB_DEPLOY_ENABLED=true`일 때만 |

GitHub Secrets: `GRAPH_DATABASE_URL`(읽기 전용 토큰의 Databricks 주소), `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD`.
GitHub Variables: `NEO4J_DATABASE`(AuraDB 데이터베이스 이름. 최근 인스턴스는 `neo4j`가 아니라 인스턴스 ID다), `GRAPH_TENANT`, `GRAPH_SOURCE_ID`, `GRAPH_CATALOG`, `GRAPH_SCHEMA`(Databricks Olist는 `olist_dbx`, `databricks`, `olist`, `silver`), `T2S_REF`(설치할 text2sql-plugin 브랜치나 태그, 기본 `main`).

게시 작업은 정의만 게시합니다. `BUILT_FROM`은 Data Mates 쪽에서 `--lineage`로 게시한 것이 그대로 남습니다.
