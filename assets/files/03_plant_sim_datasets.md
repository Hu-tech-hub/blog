# Plant Simulation 생산 흐름 모델링용 공개 데이터셋 조사

조사일: 2026-12-03

## 읽기 전에

- **SMT2020은 내려받은 파일로 확인했습니다(6절).** 다른 데이터셋은 파일을 열지 않았고, 필드는 데이터 설명 페이지에서 확인한 것입니다. 2차 자료는 따로 표시했습니다.
- "미확인"은 읽은 페이지에 없었다는 뜻이며, 파일에 없다는 뜻은 아닙니다.
- "실측(추정)"은 현장 수집으로 설명되지만 페이지에 실측이라고 명시되지는 않은 경우입니다.
- 한 데이터셋으로 공정 순서, 시작·종료 시각, 설비 수, 교대, 정지 이력을 모두 갖춘 **실측** 자료는 찾지 못했습니다.

분류: ① 공정 이벤트 로그 ② 공정별 처리시간 ③ 투입·완료 실적 ④ 설비·인력 운영

## 1. 주요 후보 (적합도 순)

| 순위 | 데이터셋 / 원본 | 다운로드·접근 | 실측/합성 | 분류 | 확인된 주요 필드 | 한 행의 단위 | 타임스탬프 정의 | 사용 조건 | Plant Simulation 활용 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | [Production Analysis with Process Mining Technology (D. Levy, 2014)](https://data.4tu.nl/articles/dataset/Production_Analysis_with_Process_Mining_Technology/12697997/1) | [data.zip 1.4 MB](https://data.4tu.nl/file/67d71073-7ece-4455-9840-9d48ee480160/68a909ed-ea0c-4e30-841a-4bce336e8e8c), 공개 | 실측(추정). 설명은 "생산 공정의 데이터" | ①②③ | 원본 설명: case, activity, resource, timestamp. 2차 자료(†): Case ID, Activity, Resource, Start Timestamp, Complete Timestamp, Span, Work Order Qty, Part Desc., Worker ID, Report Type, Qty Completed, Qty Rejected, Qty for MRB, Rework | 원본 미확인. †에서는 생산오더의 작업 1건, 4,543행 | 원본 미확인. †는 처리 시작·종료로 설명 | [4TU General Terms of Use](https://doi.org/10.4121/resource:terms_of_use) (CC 라이선스 아님) | 품목별 공정 순서, 처리시간 분포, 투입 일정, 불량·재작업률, 설비·작업자 배정 |
| 2 | [SMT2020 반도체 팹 테스트베드](https://p2schedgen.fernuni-hagen.de/index.php/downloads/simulation) | [SMT2020.zip](https://p2schedgen.fernuni-hagen.de/fileadmin/ess/uploads_p2schedgen/SMT2020/SMT2020.zip). 헤더 확인은 [GitHub 사본](https://github.com/prosysscience/PySCFabSim-release/tree/master/datasets/SMT2020_HVLM) | 합성(시뮬레이션 테스트베드) | ②③④ | route: ROUTE, STEP, STNFAM, PDIST, PTIME, PTIME2, PTUNITS, PTPER, BATCHMN, BATCHMX, SETUP, STIME, REWORK 등 / order: LOT, PART, PIECES, START, REPEAT, DUE / tool: STNFAM, STN, RULE, STNQTY / downcal: MTTF, MTTR 분포 / pmcal: MTBPM, MTTR | 파일별: 공정 단계, 로트 투입 규칙, 설비, 고장·PM 규칙 | 이력 아님. START·DUE는 계획 값 | 원본 페이지에 라이선스 없음. GitHub 저장소는 MIT(데이터 적용 여부 미확인) | 라우팅, 처리시간, 설비 대수, 배치, 셋업, 고장, PM, 투입 규칙을 한 번에 구성. 교대·작업자는 읽은 파일에 없음 |
| 3 | [IoT-Enriched Event Log, Fischertechnik 스마트팩토리 (Malburg 외)](https://doi.org/10.6084/m9.figshare.20130794) · [설명 논문](https://arxiv.org/html/2209.02702) | figshare. 자동 조회는 403이라 브라우저 확인 필요. 압축 파일 약 1 GB(미검증) | 실측이나 **교육용 축소 모형 공장** | ①②④ | XES: Concept, Time, Lifecycle(assigned, inProgress, success/failure), SubProcessID, 센서 확장. 주 로그 9,471 이벤트, 301 케이스, 활동 21, 자원 15 | 이벤트(상태 전이) 1건 | 활동의 시작·종료 시각을 기록(논문). [후속 논문](https://arxiv.org/html/2611.27483)은 scheduled→start→complete 사용 | 데이터 라이선스 미검증(CC BY 4.0으로 요약됨) | 대기시간(start−scheduled)과 처리시간 분리, 병렬 자원, 예외 처리. 시간 규모(중앙값 34–36초)는 실제 공장과 다름 |
| 4 | [Small and medium-sized bakery production data (Babor & Hitzmann, 2022)](https://data.mendeley.com/datasets/dhgbssb8ns/2) | xlsx 2개(BK15, BK50), 공개 | 실측 기반, 일부 수정 | ②④ | machine_id, machine_name, machine_category, employee_id, shift_start, shift_end, product_id, product_name, pr_group, batches, stage_name, duration_PT, bowl_time_WT, machines_employees_ME | 미확인(설명은 파라미터 목록) | shift_start/end는 작업자 교대 시작·종료(분). 작업 이력 시각 없음 | CC BY 4.0 | 설비와 **인력을 공유**하는 다품종 흐름. WorkerPool, ShiftCalendar, 무대기(no-wait) 제약 |
| 5 | [PIADE 포장설비 데이터 (Tosato 외, 2022)](https://zenodo.org/records/7071747) | CSV 2개(원자료 49 MB, 1시간 집계 12 MB), 공개 | 실측(추정), 설비 5대 | ④ | interval_start, equipment_ID, alarm, type(idle, production, downtime, performance_loss, scheduled_downtime), start, end, elapsed, pi, po, speed | 설비의 상태 구간 1건(429,394행) | start/end는 **설비 상태 구간**의 시작·종료(작업 시각 아님) | CC BY 4.0 | 고장 간격·수리시간 분포, 가용률, 경미 정지, 계획 정지 |
| 6 | [Heavy Clay 라인 OEE·정지 데이터 (Ntoas, 2026)](https://zenodo.org/records/24553268) | CSV 6개 + README, 공개 | 실측(추정), Evocon 수집 | ③④ | 정지: Date, Product Code, Stop Reason, Stop Type, Stop Location, Extra Text(그리스어), Stop start time, Stop end Time, Stop duration (min) / OEE: Shift Date, OEE, Availability, Performance, Quality, 양품·총수량, 계획·비계획 정지(초) | 정지 파일 행 단위는 명시 없음(정지 기록). OEE는 교대별 라인 | 정지 시작·종료 시각. 시간대 미확인 | CC BY 4.0 | 압출~포장 직렬 라인의 위치별 정지 분포, 교대별 산출 검증 |
| 7 | [음료 충전 라인 시계열 (David 외, 2026)](https://zenodo.org/records/18146866) | [xlsx 128 kB](https://zenodo.org/records/18146866/files/production_raw.xlsx?download=1), 공개 | 실측(2022-07~2023-02) | ③④ | date, hour_start, hour_end, production_gallons, product_type_l, production_units, production_start_time, production_end_time, downtime_h, downtime_start_time, downtime_end_time | 시트별: 시간, 일, 정지 1건 | 일별 생산 시작·종료, 정지 시작·종료 | CC BY 4.0 | 시간대별 산출 패턴, 정지 모델, 결과 검증. 설비 1대라 흐름 구성에는 부족 |
| 8 | [섬유 병렬설비 스케줄링 (Eroglu, 2025)](https://zenodo.org/records/15487235) | [Dataset.rar 11.5 kB](https://zenodo.org/records/15487235/files/Dataset.rar?download=1), 공개 | (100,5,10)은 실제 산업 시나리오, 나머지는 확장 시나리오 | ②③④ | job_id, family, weight, due_date, 제품군별 processing_time, setup 행렬, 설비 ID·capacity (설명의 예시 필드) | 파일별: 작업, 제품군, 설비 | 납기만 있음 | CC BY 4.0 | 병렬설비, 순서의존 셋업, 디스패칭. 다공정 흐름 아님 |
| 9 | [배터리 기판 재진입 하이브리드 흐름생산 (Ma 외, 2026)](https://data.mendeley.com/datasets/x9sssz7jy4/1) | docx 1개, 공개 | 실제 데이터를 비식별·재구성한 벤치마크 | ②④ | 7공정, 병렬설비 (2,2,2,3,1,2,1), 제품군 4, 경로 12, 셋업 행렬, 작업별 처리시간·납기 (파일 내부 열 이름 미확인) | 표별 상이 | 이력 아님 | CC BY 4.0 | 병목(소둔로), 재진입, 배치 공정 모델의 틀 |
| 10 | [Bosch Production Line Performance (Kaggle, 2016)](https://www.kaggle.com/c/bosch-production-line-performance/data) | Kaggle 계정·대회 규칙 동의가 필요할 수 있음(페이지 열람 실패) | 실측, 익명화 | ① | 2차 자료: 라인 L, 스테이션 S, 특성 F, 시각 D 형태의 익명 열 | 2차 자료: 부품 1개 | 익명 시각. 시작/종료 구분과 단위 미확인 | 대회 규칙, 미확인 | 부품별 스테이션 방문 순서, 경로 다양성. 처리시간 산출은 어려움 |

† 2차 자료: [포르투갈어 강의 노트북](https://alexandrechecoli.github.io/2-mindados/AulasNotebook/Aula%204%20-%20NumPy%20e%20Pandas%20I.html)의 `Production_Data.csv`. 이 노트북은 4TU를 출처로 밝히지 않으므로 같은 파일인지는 내려받아 대조해야 합니다.

## 2. 보조 자료

| 자료 | 실측/합성 | 확인 내용 | 한 행 | 시각 | 조건 | 쓰임 / 한계 |
|---|---|---|---|---|---|---|
| [FJSS Cell 벤치마크](https://data.mendeley.com/datasets/rtzby7pv7m/1) · [논문](https://pmc.ncbi.nlm.nih.gov/articles/PMC10751839/) | 데이터 페이지는 합성. 논문은 43번이 실제 철도차량 공장 사례라고 설명 | CSV 43개: 작업·설비·셀 수, 작업별 공정, 처리·이동·셋업 시간, 납기 | 인스턴스별 행렬 | 이력 없음 | CC BY 4.0 | 셀 간 이동, 셋업. 파일 목록은 페이지에 표시되지 않음 |
| [합성 Job Shop JS_DS_01](https://zenodo.org/records/5741483) | 합성 | 부품 1,000, 설비 200의 경로·셋업·처리시간 (검색 결과로만 확인) | 부품×설비 행렬 | 없음 | 미확인 | 대규모 부하 시험 |
| [CoMoPI 포장설비](https://zenodo.org/records/7572501) | 실측(추정), 익명화 | _serial, _time, 센서, AL_1–AL_123, WR_1–WR_358 | 설비×10분 | 10분 집계 시각 | CC BY 4.0 | 알람 빈도. 정지 시작·종료 없음 |
| [ALPI 알람 로그](https://data.mendeley.com/datasets/4nhx2x67cd/1) | 실측(추정), 설비 20대 | 알람 코드 154종 순서 (열 이름 미확인) | 미확인 | 2019-02~2020-06, 정의 미확인 | CC BY 4.0 | 알람 발생 패턴 |
| [MOVER 수술실](https://academic.oup.com/jamiaopen/article/6/4/ooad084/7320357) | 실측, 비식별 | 수술실 입·퇴실, 마취 시작·종료 시각 등 (IN_OR_DTTM, OUT_OR_DTTM은 검색 결과로 확인) | 테이블별 | 날짜가 환자별로 무작위 이동 | 데이터 이용 동의(DUA) 필요 | 공유 자원·처리시간 분포. 날짜 이동 때문에 동시 부하 재현 불가 |

## 3. 국내 자료

| 자료 | 실측/합성 | 확인된 필드 | 한 행 | 시각 | 조건 | 쓰임 / 한계 |
|---|---|---|---|---|---|---|
| [동백정밀 생산관리 실습 데이터](https://github.com/twommlab/dongbaek-practice) | 합성(가상 회사) | 일자, 라인, 설비, 조(주간·야간), 품번, 계획·생산·양품·불량수량, 작업시간(분), 비가동시간(분), 작업자수, 정지사유, 이론CT(초). 별도 파일에 6개 공정×10회 사이클 관측 | 일자×라인×조×설비×품번 | 날짜만 | 라이선스 미확인 | **보조(일 단위)**. 교대·비가동 입력 구조 참고 |
| [산단공 자동차부품 생산공정 합성데이터](https://www.data.go.kr/data/15151075/fileData.do) (550행) | 합성 | 공장관리번호, 업종차수, 업종코드, 공정도명, 공정도설명, 공정순서, 공정명, 공정설명 | 공정 단계로 보임(명시 없음) | 없음 | 이용허락범위 제한 없음, 무료 | 공정 순서 템플릿. 시간 정보 없음 |
| [AI-Hub SMT 공정 개선 멀티모달](https://aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&dataSetSn=71900) | 직접 수집 | timestamp, temperature, humidity, vibration, acceleration, noise, defect_detected | 이미지 1장과 센서 시계열 | 센서 기록 시각 | 승인 필요, 내국인만 신청 | 흐름 모델에는 부적합. 불량률 참고 정도 |
| [KAMP 제조AI 데이터셋](https://www.kamp-ai.kr/aidataList) (50종) | 데이터셋별 상이 | 목록 1쪽(전체 6쪽)에서 작업지시·생산실적·비가동 설명은 못 찾음 | 미확인 | 미확인 | 회원가입·이용약관 | 2~6쪽은 확인하지 못함 |

data.go.kr에서 `비가동`, `작업지시`, `공정시간`으로 검색한 결과에서는 제조 작업의 시작·종료 이력 파일을 찾지 못했습니다.

## 4. 확인하지 못했거나 제외한 자료

- [RFID 엔진밸브 공장 사례](https://arxiv.org/html/2608.16626): 필드(BatchMainID, UserID, ProcCode, ProcSeqnum, Quantity, Good Number, Time=공정 완료 시각, Location)가 잘 맞지만 원자료 링크가 없습니다. 저자 문의 대상입니다.
- Figshare의 [다설비 실제 제조 데이터](https://figshare.com/articles/dataset/final-dataset-parsed-and-polished_csv/12681983)와 [Scientific Data 정제 공정 논문](https://www.nature.com/articles/s41597-022-01203-x): 페이지를 읽지 못했습니다.
- [제조 데이터셋 리뷰 (ETFA 2024)](https://elib.dlr.de/211380/): 본문을 읽지 못했습니다.

## 5. 조합 방안

| 조합 | 공정 순서·처리시간 | 투입 일정 | 설비 정지 | 설비 수·인력·교대 | 적합한 목적 |
|---|---|---|---|---|---|
| A. 실측 중심 | 4TU | 4TU 케이스의 첫 시작 시각, Work Order Qty | PIADE 또는 Heavy Clay 분포 차용 | 4TU의 Resource·Worker ID에서 추정, 교대는 가정 | 현장형 합성 이력 생성 (권장) |
| B. 파라미터 완비형 | SMT2020 route | SMT2020 order | SMT2020 downcal·pmcal | SMT2020 tool. 교대·작업자는 가정 | 복잡 흐름, 재진입, 모델 성능 시험 |
| C. 인력 공유형 | bakery | batches 기반 가정 | PIADE 분포 차용 | bakery의 교대·인원 | 작업자 배정과 교대 실험 |
| D. 검증용 | – | – | 음료 라인 / Heavy Clay | – | 시간대·교대별 산출과 정지 패턴 비교 |

서로 다른 업종의 정지 분포를 차용하면 절대값은 의미가 없습니다. 가정값으로 표시하고 민감도 분석을 하세요.

### Plant Simulation 매핑 (조합 A 기준)

| 데이터 항목 | 객체·설정 |
|---|---|
| Case ID, 첫 Start Timestamp, Work Order Qty, Part Desc. | Source의 Delivery Table, MU 속성 |
| 품목별 Activity 순서 | 라우팅 TableFile |
| Resource | Station / ParallelStation, 앞에 Buffer |
| (Complete − Start), 수량 | 품목×공정별 처리시간 (경험분포 또는 DataFit 적합) |
| Qty Rejected, Rework | 분기 확률, 재작업 루프 |
| Worker ID | Worker, WorkerPool, Broker |
| 정지 구간 | Station의 Failures(간격·지속시간 분포), ShiftCalendar |

### 4TU 로그를 쓸 때 주의

- Complete − Start에는 야간, 휴식, 중단 시간이 섞일 수 있습니다. 셋업과 가공이 별도 행인지도 확인해야 합니다.
- 다음 공정 Start − 이전 공정 Complete를 곧바로 대기시간으로 쓰지 마세요. 비근무 시간이 섞이고, 수량 분할로 공정이 겹칠 수 있습니다.
- 대기시간은 모델의 **출력**으로 두고, 로그에서 계산한 값은 검증에 쓰는 편이 안전합니다.

## 6. SMT2020 내려받은 파일 확인 결과

위치: `제조 데이터 분석/SMT2020/SMT_2020 - Final`

### 구성

- `General Data`: 도구와 무관한 Excel 4개와 설명서. **Plant Simulation에는 이쪽을 쓰는 것이 편합니다.**
- `AutoSched`: AutoSched AP 모델(UTF-16 탭 구분 텍스트), 설명서, 결과 보고서(`*.rep`)
- 두 docx 설명서에서 라이선스·인용 조건 문구는 검색되지 않았습니다. PDF와 Excel은 확인하지 않았습니다.

### 데이터셋 비교

| 항목 | 1 HVLM | 2 LVHM | 3 HVLM_E | 4 LVHM_E |
|---|---|---|---|---|
| 양산 제품 경로 | 2 (제품 3, 4) | 10 | 2 | 10 |
| 엔지니어링 경로 | 0 | 0 | 1 | 3 |
| 설비군 / 영역 | 106 / 12 | 106 / 12 | 106 / 12 | 106 / 12 |
| 설비 대수 합계(지연용 가상 설비 포함 가능) | 1,443 | 1,313 | 1,535 | 1,468 |
| 경로당 공정 수 | 343, 583 | 242–583 | 343–583 | 242–583 |
| 초기 WIP 로트 | 2,256 | 2,156 | 2,489 | 2,697 |
| `lot.rep` 행 / 완료 로트 | 85,772 / 83,501 | 169,285 / 83,388 | 102,965 / 91,893 | 203,744 / 100,125 |

- 데이터셋 1의 설비 합계에는 지연 처리용 `Delay_32` 400대가 들어 있어, 이를 빼면 1,043대입니다.
- 데이터셋 1의 경로 3, 4는 Excel과 AutoSched 텍스트의 공정 수, 설비군, 평균 처리시간이 일치했습니다.

### 확인된 시트와 필드 (데이터셋 1 기준)

| 시트 | 행 수 | 주요 필드 | Plant Simulation |
|---|---|---|---|
| Toolgroups | 106 | AREA, TOOLGROUP, NUMBER OF TOOLS, 로딩·언로딩 시간, DISPATCHING, Ranking 1–3 | ParallelStation, Buffer 정렬 규칙 |
| Route_Product_3/4 | 583 / 343 | STEP, TOOLGROUP, PROCESSING UNIT, MEAN, OFFSET, CASCADING INTERVAL, BATCH MIN/MAX, SETUP, 재작업·샘플링 확률, CQT | 라우팅 TableFile, 처리시간, 배치, 셋업 |
| Lotrelease | 5 | PRIORITY, WAFERS PER LOT, START DATE, RELEASE INTERVAL, DUE DATE | Source |
| Breakdown | 11 | MTTF, MTTR(지수분포) | Failures |
| PM | 292 | MTBeforePM(시간 또는 웨이퍼 수), 수리시간 | 계획 정지 |
| Setups | 13 | CURRENT SETUP, NEW SETUP, SETUP TIME | 셋업 행렬 |
| Transport | 1 | 균등분포, 평균 7.5분 ±2.5분 | 이송 지연 |

### `lot.rep`: 로트 단위 합성 이력

AutoSched AP로 실행한 결과 파일입니다. 어떤 실행 조건에서 나왔는지는 확인하지 않았습니다.

- 필드: PART, LOT, STARTDATE, COMPDATE, DUEDATE, CYCLEMAX, STEPCOMPS, PROC%, SETUP%, LOAD%, UNLOAD%, TRAN%, WTSTN%, WTOTHER% 등
- 한 행: 로트 1개. 타임스탬프는 로트 투입·완료 시각(시뮬레이션 시각)
- 완료 시각 범위: 2018-01 ~ 2021-12
- 용도: Plant Simulation 모델의 리드타임·산출량 검증 기준
- **공정별 시작·종료 기록은 없습니다.** `EVENT_TRACE_ON`이 N입니다. 공정 이력은 Plant Simulation에서 직접 기록해 생성해야 합니다.

### 없는 것

- 작업자: `OPERATOR_FILES`가 none입니다.
- 교대: 설명서와 시트에서 교대표를 보지 못했습니다.

### 모델링할 때 주의

- 균등분포의 OFFSET은 반폭입니다. Plant Simulation에는 [MEAN−OFFSET, MEAN+OFFSET]으로 넣습니다.
- 처리시간 단위가 Wafer / Lot / Batch로 섞여 있습니다. Wafer는 로트당 웨이퍼 수를 반영해야 하고, cascading 설비는 CASCADING INTERVAL을 따로 처리해야 합니다.
- 로딩·언로딩 시간은 처리시간에 포함되지 않습니다.
- 공정 순서는 STEP 번호가 아니라 행 순서를 따릅니다(설명서).
- 데이터셋 1은 FIFO, 2는 Critical Ratio가 기본 디스패칭입니다.
- 설명서는 첫해를 워밍업으로 둡니다.

### 권장 순서

1. 데이터셋 1, 제품 3 하나로 처리시간·설비 대수·투입만 구현
2. 제품 4, 배치, 셋업, 고장·PM 추가
3. 재작업, 샘플링, cascading, 핫로트 추가
4. `lot.rep`의 리드타임 분포와 비교 (같은 기능을 켠 상태에서만 비교 의미가 있음)
5. 공정별 이벤트(로트, 공정, 설비, 도착·시작·종료)를 TableFile에 기록해 합성 이력 생성

## 7. 데이터셋 1의 공정 구성 가능성 점검

Plant Simulation 모델을 만든 것이 아니라, 입력 데이터의 정합성과 정적 부하를 계산한 결과입니다.

### 참조 점검 (제품 3, 4)

- 경로의 모든 설비군이 Toolgroups에 있음. 평균 처리시간·단위 누락 없음
- 재작업·전용설비·CQT가 가리키는 공정 번호가 모두 존재
- 고장·PM 대상이 모두 존재. 셋업 시간이 어디에도 없는 공정 없음

### 계산값과 AutoSched 결과 보고서 비교

| 항목 | 결과 |
|---|---|
| 로트당 가공+로딩 시간, 제품 3 | 계산 35,568분 / `lot.rep` 35,546분 |
| 로트당 가공+로딩 시간, 제품 4 | 계산 20,863분 / `lot.rep` 20,862분 |
| 설비 가동 비율, 비cascading 설비군 60개 | 차이 중앙값 0.11%p, 50개가 5%p 이내, 최대 16%p |
| 설비 가동 비율, cascading 설비군 45개 | 차이 중앙값 4.95%p, 23개가 5%p 이내, 최대 27%p |
| 고장 비율, PM 비율 | 105개 설비군 모두 차이 1%p 이내 |

- 계산: 투입률 × 방문 확률(샘플링·재작업) × 점유시간 / 설비 대수. 셋업 제외, 배치는 최대 크기 기준. 보고서 값은 Period 1–3 평균의 PROC+LOAD+UNLOAD
- cascading 점유시간은 단순 근사입니다. 차이의 원인은 검증하지 않았습니다. 배치 설비는 배치 크기 가정에 따라 값이 달라집니다.
- 계산 부하에 고장·PM·셋업을 더하면 한 설비군이 100.6%였습니다(원인 미확인).
- 병목 후보: LithoMet, Litho 설비군 (약 83–89%)
- 비교는 두 제품을 함께 투입한 조건입니다. 제품 3만 투입하면 설비 부하가 재현되지 않습니다.

### 타당성의 범위

- 말할 수 있는 것: 모델이 SMT2020 사양대로 구현됐는지 (`stnfam.rep`, `lot.rep`와 대조)
- 말할 수 없는 것: 실제 공장을 재현하는지. SMT2020과 보고서 모두 합성입니다.
- 작업자·교대를 추가하면 가정값이며, 그 상태의 결과는 위 보고서와 직접 비교할 수 없습니다.

## 8. SMT2020 활용 연구

**8건 모두 SMT2020을 사용했습니다.** 아래 열은 SMT2020 안의 어느 데이터셋인지를 뜻합니다.

| 주제 | 연구 | 사용한 SMT2020 모델 | 한 일 | 보고된 결과 | 확인 범위 |
|---|---|---|---|---|---|
| 대기시간 제한(CQT) | [Kopp 외, WSC 2020](https://informs-sim.org/wsc20papers/194.pdf) | 데이터셋 2 (LV/HM) | CQT 고려 디스패칭 2종과 투입 중지(lot stopping) | 사이클타임·처리량을 크게 해치지 않고 위반 감소 | 초록·결론 |
| 디스패칭(강화학습) | [Tassel 외, 2023](https://arxiv.org/html/2302.07162) | 데이터셋 1, 2 (HV/LM, LV/HM) | 학습한 정책을 CR·FIFO 계층 규칙과 비교 | HV/LM 비용 16.68% 감소, 일반 로트 사이클타임 CR 대비 26.21% 감소 | 본문 일부 |
| 디스패칭 확장성 | [Stöckermann 외, 2025](https://arxiv.org/html/2505.11135) | SMT2020 (어느 데이터셋인지 미확인) | 진화전략과 PPO 비교. SMT2020 외에 Minifab, 산업 데이터도 사용 | 진화전략은 납기지연·처리량 개선, PPO는 SMT2020에서 개선 없음 | 본문 일부 |
| 생산능력 계획 | [Andelfinger 외, 2025](https://arxiv.org/abs/2509.15767) | 데이터셋 2 (LV/HM), 투입 25% 증가 | 설비 가동시간·효율·전용 변경을 학습으로 선택 | 처리량·사이클타임 약 1.8% 개선 | 본문 일부 |
| 고장 민감도 | [Andelfinger 외, WSC](https://www.informs-sim.org/wsc25papers/inv153.pdf) | 데이터셋 2 (LV/HM) | 평균고장간격을 168→42시간으로 줄여 취약 설비군 분석 (PM 우선순위 목적, CR 디스패칭) | 대기시간·가동률·처리시간이 예측력 높은 특징 | 본문 일부 |
| 역방향 시뮬레이션 | [Leißau·Laroque, WSC 2023](https://informs-sim.org/wsc23papers/170.pdf) | 데이터셋 2 (LV/HM) | 납기 준수용 역방향 시뮬레이션 실험 자동화 | 미확인 | 초록 |
| 모델 동기화·대량 실험 | [Leißau·Laroque, WSC 2024](https://informs-sim.org/wsc24papers/inv107.pdf) | 데이터셋 2 (LV/HM) | 도구 간 모델 구조 동기화, 분산 실행 | 미확인 | 초록·결론 |
| 시뮬레이터 개발(국내) | [한국시뮬레이션학회 논문지 35(3), 2026](https://scholar.kyobobook.co.kr/article/detail/4010073225910) | 어느 데이터셋인지 미확인 | 자체 시뮬레이터를 FabSim과 비교 | 완료 로트·사이클타임은 유사, 평균 WIP는 편차 큼 | 초록 |

### 8-1. 연구별 시뮬레이터

| 주제 | 연구 | 시뮬레이터 | 확인 범위 |
|---|---|---|---|
| 대기시간 제한(CQT) | [Kopp 외, WSC 2020](https://informs-sim.org/wsc20papers/194.pdf) | AutoSched AP 11.3.0 (상용), C++ 확장 | 본문 |
| 디스패칭(강화학습) | [Tassel 외, 2023](https://arxiv.org/html/2302.07162) | 공개 이벤트 기반 팹 시뮬레이터 (Kovács 외 2022, PySCFabSim 논문) | 본문 |
| 디스패칭 확장성 | [Stöckermann 외, 2025](https://arxiv.org/html/2505.11135) | D-SIMCON Forecaster (상용) | 본문 |
| 생산능력 계획 | [Andelfinger 외, 2025](https://arxiv.org/abs/2509.15767) | 산업용 시뮬레이션 SW, 제품명 미확인 (저자 일부가 D-SIMLAB 소속) | 본문 검색 |
| 고장 민감도 | [Andelfinger 외, WSC](https://www.informs-sim.org/wsc25papers/inv153.pdf) | PySCFabSim (공개, Python, PyPy 지원) | 본문 |
| 역방향 시뮬레이션 | [Leißau·Laroque, WSC 2023](https://informs-sim.org/wsc23papers/170.pdf) | AutoSched AP (상용) + KNIME | 본문 일부 |
| 모델 동기화·대량 실험 | [Leißau·Laroque, WSC 2024](https://informs-sim.org/wsc24papers/inv107.pdf) | AutoSched AP 모델을 AnyLogic(상용)으로 이전, KNIME | 본문 일부 |
| 시뮬레이터 개발(국내) | [한국시뮬레이션학회 논문지 35(3), 2026](https://scholar.kyobobook.co.kr/article/detail/4010073225910) | 자체 시뮬레이터 HM-SFS, FabSim과 비교 | 초록 |

**사용 도구 결정 (2026-12-03):** PySCFabSim과 Plant Simulation을 둘 다 사용합니다. 두 도구 모두 아직 설치·실행 전이며, Plant Simulation은 학생판입니다. Siemens [학생판 다운로드 페이지](https://resources.sw.siemens.com/en-US/download-tecnomatix-plant-simulation-student-software) 기준 객체 한도는 80개입니다(검색 결과로 확인, MU가 포함되는지는 미확인). 제품 3·4 경로는 설비군 106개를 써서 설비군당 객체 1개로 만들면 전체 팹은 들어가지 않습니다. Litho(11개)+Litho_Met(4개) 구간만 만드는 안을 검토합니다.

논문 PDF 7건은 `SMT2020_논문` 폴더에 있습니다. 국내 논문은 받지 않았습니다.
