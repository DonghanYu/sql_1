# sql_1

임시테이블 중간 정리(TS이슈 예방)

## 내용

OHDSI ATLAS가 만들어 주는 코호트 생성 SQL은 여러 임시테이블(`#Codesets`, `#qualified_events`, `#included_events`, `#cohort_rows`, `#final_cohort` 등)을 만들고, 기본 형태에서는 스크립트 끝에서 한꺼번에 지웁니다. 대용량 CDM에서 이 임시테이블이 끝까지 남아 있으면 임시 테이블스페이스(TS)가 부족해질 수 있습니다.

`sql_1.sql`은 각 임시테이블을 **다 쓴 직후** `TRUNCATE TABLE` → `DROP TABLE` 하도록 정리 위치를 옮긴 예시입니다.

## 주의

- `sql_1.sql`은 전체 SQL이 아닌 **발췌본**이라 그대로 실행되지 않습니다. 생략한 부분은 파일 안에 `중략` 주석으로 표시했습니다.
- `@cdm_database_schema`, `@target_database_schema` 같은 `@` 변수는 SqlRender가 실행 시 채우는 자리표시자입니다.
- 적용할 때는 ATLAS에서 받은 원본 SQL에서 각 임시테이블의 마지막 사용 지점 뒤로 `TRUNCATE`/`DROP` 문을 옮기면 됩니다.
