# 공개 제조 데이터 정리 (KAMP 포함, 조사일: 2026-12-01)

## ★ 직접 찾을 때 쓰는 종합 사이트

### 국내
| 사이트 | 특징 |
|---|---|
| [KAMP 무료 제조AI데이터셋](https://www.kamp-ai.kr/aidataList) | 제조 전용 50개. 업종·목적·파일 유형 필터 |
| [KAMP 유료 데이터(제조데이터 라이브러리)](https://mdata.kamp-ai.kr) | 내용 미확인. KAMP에는 [실증](https://www.kamp-ai.kr/proveDataList)·[지역](https://www.kamp-ai.kr/regionDataList) 데이터셋 메뉴도 있음(미확인) |
| [AI Hub 제조 분야](https://www.aihub.or.kr/aihubdata/data/list.do?currMenu=115&topMenu=100&srchDataRealmCode=REALM012) | 제조 필터 17건. 다른 분야에 분류된 제조 관련 데이터도 있어 키워드 검색 병행 |
| [공공데이터포털](https://www.data.go.kr/) | 공공데이터 통합 포털. 제조 필터는 확인하지 못함 |
| [DataON](https://dataon.kisti.re.kr/) | KISTI 연구데이터 플랫폼. 제조 전용 분류는 확인하지 못함('기계' 분류 있음) |

### 해외: 제조·산업 특화
| 사이트 | 특징 |
|---|---|
| [awesome-industrial-datasets](https://github.com/jonathanwvd/awesome-industrial-datasets) | **처음 볼 곳으로 추천.** 398건 표기. 분야·설비·형태·작업·라이선스 열이 있고 Manufacturing 분야 포함 |
| [IEEE IES Industrial AI Hub](https://ieee-ies-industrial-ai-lab.github.io/industrial-ai-hub/datasets) | 예지보전·스마트제조 벤치마크 데이터 안내 |
| [NASA PCoE 저장소](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/) | 고장예지·수명예측 데이터 |
| [PHM Society](https://phmsociety.org/) | 예지보전 학회. [데이터 페이지](https://data.phmsociety.org)는 미확인 |

### 해외: 범용 (영어 키워드로 검색)
| 사이트 | 특징 |
|---|---|
| [Kaggle Datasets](https://www.kaggle.com/datasets) | 경진대회·사용자 공유 데이터. 이번 도구로는 본문 확인 불가 |
| [Hugging Face Datasets](https://huggingface.co/datasets) | 형태(표·이미지·시계열) 필터. 재업로드본은 원 라이선스 확인 필요 |
| [UCI ML Repository](https://archive.ics.uci.edu/datasets) | 표 데이터 중심. 데이터 유형·분야 필터 |
| [Zenodo](https://zenodo.org/search?q=manufacturing&f=resource_type%3Adataset) | 연구 데이터. 링크는 manufacturing 데이터셋 검색(결과는 미확인) |
| [Mendeley Data](https://data.mendeley.com/research-data/?search=manufacturing) | 연구 데이터. 검색 결과에 무관한 항목이 섞임 |
| [IEEE DataPort](https://ieee-dataport.org/) | Open Access 외에는 구독 필요 |
| [Google Dataset Search](https://datasetsearch.research.google.com/) | 데이터셋 검색엔진(검색 결과는 미확인) |
| [Roboflow Universe](https://universe.roboflow.com/) | 비전 데이터 공유 사이트. 접속 확인 실패(403) |

영어 검색어 예: `defect detection`, `predictive maintenance`, `tool wear`, `injection molding`, `welding`, `die casting`, `process monitoring`

## KAMP (kamp-ai.kr): 무료 제조AI데이터셋 50개 전체

- KAMP는 중소벤처기업부 주관 제조 AI 플랫폼입니다. [이용안내](https://www.kamp-ai.kr/userguide)는 데이터셋·분석 알고리즘·가이드북을 무료로 공개한다고 설명합니다.
- 상세 페이지 사용조건은 **"콘텐츠 변경허용"**입니다. 확인한 [이용약관](https://www.kamp-ai.kr/agreement)과 이용안내에서는 상업 이용·재배포·출처표시 조항을 찾지 못했습니다. 허용된다는 뜻은 아니므로 상업 활용 전에 문의하세요.
- **출처 표기(정정):** 로그인 후 4번 데이터의 다운로드·가이드북 안내창에는 연구·공식 사용 시 KAMP 출처를 남기라고 적혀 있습니다. 인용한 내용과 문서는 kamp@kaist.ac.kr로 보내 달라고 요청합니다. 양식: `중소벤처기업부, Korea AI Manufacturing Platform(KAMP), 제조AI데이터셋 제목, 제공기관(수행기관), 데이터셋등록일, KAMP URL`
- **4번 데이터 크기:** 상세 페이지는 886,227개·35.2MB로 표기하지만, 분석도구의 `labeled_data.csv`는 7,996행(`Y` 7,925, `N` 71)입니다. 차이의 이유는 전체 파일을 확인하지 않아 알 수 없습니다.
- **전처리·라벨:** 목록에는 표시가 없습니다. 아래 "가이드북 알고리즘"은 상세 페이지에 적힌 분석 방법이며, 이것만으로 라벨 유무를 판단할 수 없습니다. 직접 본 예로는 사출성형기(4)에 `PassOrFail` 열과 표준화된 것으로 보이는 미리보기 값이 있고, X-ray(12)에는 bbox XML, 주조 품질보증(55)에는 양품/불량 이력이 있다고 적혀 있습니다.
- **데이터 개수:** 행×열(셀 수)을 "개수"로 적은 데이터가 많습니다. 학습 표본 수는 행 수를 확인하세요. 아래 표는 페이지에 행 수가 있으면 행을 우선 적었습니다.
- 염색 데이터 62번과 90번은 개수·용량 표기가 같습니다(파일이 같은지는 미확인).
- 번호를 누르면 상세 페이지로 이동합니다. 다운로드는 해보지 않아 로그인 필요 여부는 확인하지 못했습니다.

### 가공·성형·사출·주조
| 번호 | 데이터셋 | 적용공정 / 목적 | 형식·규모 | 가이드북 알고리즘 |
|---|---|---|---|---|
| [3](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=3) | CNC 머신 | CNC 가공 / 공정 최적화 | csv, 96,169개, 14.62MB | DNN |
| [44](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=44) | 정밀가공 자원최적화 | 레이저 가공 | csv, 104,080행 | LSTM Autoencoder |
| [50](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=50) | 정밀가공 품질보증 | CNC 정밀가공 | csv, 1,085행×43열 | DNN |
| [30](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=30) | 생산계획 최적화 | NC 공정 | csv, 150,403개, 1.4MB | 유전 알고리즘 |
| [4](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=4) | 사출성형기 | 사출 / 품질 | csv, 886,227개, 35.2MB | 오토인코더·SVM·DNN |
| [6](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=6) | 머신비전 | 외관검사(사출) | 목록은 csv(설명은 열화상), 1,674개, 450MB | 비선형 SVM |
| [56](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=56) | 사출성형 예지보전 | 사출성형 | csv, 1,030,635행×26열, 136MB | 오토인코더 |
| [28](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=28) | 생산공정 최적화(콘택트렌즈) | 사출성형 | csv, 175,102행×19열 | 연관규칙·XGBoost |
| [40](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=40) | 사출성형 공급망 최적화 | 생산계획 | csv, 34,617행×20열 | 1D CNN |
| [7](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=7) | 프레스기 | 프레스 / 공정 최적화 | csv, 125,526행 | 가우시안 혼합모델 |
| [29](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=29) | 제조현장 안전관리 | 프레스 작업장 안전 | bmp, 영상 7,648 + 라벨 7,648, 5.45GB | 지도학습 |
| [46](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=46) | 소성가공 자원최적화 | 프레스 에너지 | csv, 717,774개 | 회귀 |
| [48](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=48) | 소성가공 예지보전 | 파인블랭킹 프레스 | csv, 정상 20,000행 + 이상 600행 | LSTM-AE |
| [49](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=49) | 소성가공 품질보증 | 압출성형(소성가공) | csv, 17,280행×20열 | 트리 계열 |
| [59](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=59) | 기계부품 품질보증 | 냉간단조 | csv, 579,297행×57열 | XGBoost |
| [53](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=53) | 주조 공정최적화 | 다이캐스팅 | csv, 73,612행×23열 | 트리·부스팅 |
| [54](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=54) | 주조 설비 예지보전 | 다이캐스팅 | csv, 5,161행×17열 | 랜덤포레스트 |
| [55](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=55) | 주조 품질보증 | 다이캐스팅 | csv, 7,535행×57열 | XGBoost |

### 용접·열처리·표면처리
| 번호 | 데이터셋 | 적용공정 / 목적 | 형식·규모 | 가이드북 알고리즘 |
|---|---|---|---|---|
| [5](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=5) | 용접기 | 로봇용접 / 불량 | csv, 23,901행 | 오토인코더 |
| [45](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=45) | 로봇용접 예지보전 | 용접 | csv, 9,358,120개(진동·전류) | Convolutional AE |
| [51](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=51) | 용접 예지보전 | 용접 | csv, 정상 81,775행 + 이상 18,225행 | LSTM-AE |
| [52](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=52) | 용접 공정최적화 | 용접 | csv, 739,888행×7열 | 트리·부스팅 |
| [43](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=43) | 열처리 예지보전 | 열처리 | csv, 원본 2,889,195행 + data 345,390행 | 오토인코더 |
| [60](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=60) | 열처리 품질보증 | 열처리 | csv, 2,939,722행 + 품질 136행 | XGBoost |
| [61](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=61) | 열처리 공정최적화 | 열처리 | csv, 2,939,722행 + label 136행 | 선형회귀 |
| [37](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=37) | 열처리 공급망 최적화 | 출고량 예측 | csv, 688행×6열 | 베이지안 신경망 |
| [19](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=19) | 공정운영 최적화 | 산제 전처리 | csv, 252,648개 | 의사결정나무 |
| [20](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=20) | 품질 이상탐지(전해탈지) | 전해탈지 | csv, 300,696개 | autoKeras 회귀 |
| [21](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=21) | 품질 이상탐지(도금욕) | 도금 | csv, 350,757개 | 의사결정나무·회귀 |
| [23](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=23) | 장비이상 조기탐지 | 열풍건조(센서+소리) | 목록은 csv, 307,083개, 1.8GB | 의사결정나무·LSTM |
| [25](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=25) | 품질 이상탐지(크로메이트) | 크로메이트(공정+이미지) | jpg 등, 302,115개, 911MB | 의사결정나무·CNN |
| [36](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=36) | 표면처리 공급망 최적화 | 도금 생산량 | csv, 177행×26열 | 유전 알고리즘 |
| [41](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=41) | 표면처리 자원 최적화 | 도금 인력 | csv, 24,479행×9열 | 랜덤포레스트 |

### 식품·화장품·의류
| 번호 | 데이터셋 | 적용공정 / 목적 | 형식·규모 | 가이드북 알고리즘 |
|---|---|---|---|---|
| [8](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=8) | 용해탱크 | 용해 / 품질 | csv, 835,200건 | LSTM |
| [9](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=9) | 교반구동장치 | 용해 설비 / 예지보전 | csv(진동), 351,232개 | K-NN 회귀 |
| [10](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=10) | 살균기 | 살균 / 품질 | csv, 210,794건 | 의사결정나무 |
| [11](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=11) | 건조구동장치 | 건조 / 예지보전 | csv(진동), 3,418,112개 | PCA |
| [12](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=12) | X-ray 검사장비 | 포장 / 이물 검출 | 이미지 3,919 + txt 530, 419MB | YOLOv3 |
| [42](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=42) | 화장품 품질보증 | 혼합 | csv, 공정 59,233행 + QC 22행 | DNN |
| [62](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=62) | 의류 품질보증 | 염색 | csv, 31,813,751개, 157MB | XGBoost 회귀 |
| [90](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=90) | 의류 공정최적화 | 염색 | csv, 31,813,751개, 157MB | 랜덤포레스트·유전 알고리즘 |

### 전자부품·검사·설비·기타
| 번호 | 데이터셋 | 적용공정 / 목적 | 형식·규모 | 가이드북 알고리즘 |
|---|---|---|---|---|
| [1](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=1) | 제조 현장용 OCR | 제관 / 중량 자동기록 | jpg, 27,237개, 76.1MB | 딥러닝 이미지 분류 |
| [16](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=16) | Scene-Text Recognition | 제관 충진 / 문자 인식 | jpg, 3,896개, 2.99GB | Scene-Text 스포팅 |
| [2](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=2) | Ford 엔진 진동 | 검사 / 모터 이상탐지 | txt, 4,921개, 30MB | XGBoost·CNN·RNN 등 |
| [18](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=18) | 회전기계 고장유형 | 회전설비 진동 | csv, 약 150만 개 | DNN·CNN·RNN |
| [47](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=47) | 음향기기 품질보증 | 출하검사(음향) | wav, 348개, 1.14GB | LSTM |
| [57](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=57) | 배터리팩 예지보전 | 배터리 레이저용접 | csv, 1,268,865개 | N-HiTS·Z-score |
| [58](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=58) | 배터리팩 품질보증 | 충·방전 시험 | csv, 116,939,945개, 630MB | MTadGAN |
| [26](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=26) | 공급망 최적화 | VMI 발주량 | csv, 17,364행×84열 | LSTM |
| [27](https://www.kamp-ai.kr/aidataDetail?DATASET_SEQ=27) | 자원 최적화 | 전 제조공정 전력 | csv, 111,024개 | 랜덤포레스트·DNN |

## 표시 읽는 법 (AI Hub·해외 표)

| 표시 | 뜻 |
|---|---|
| **라벨+분할** | 라벨이 있고 학습/검증/시험 분할(또는 분할 비율)이 페이지에 적혀 있음 |
| **라벨** | 라벨은 있으나 분할은 확인하지 못함 |
| **원본** | 원시 데이터에 가까워 전처리가 필요함 |
| (검색) | 검색 결과 요약만 확인했고 원문 페이지는 확인하지 않음 |

- "라벨+분할"이어도 결측치, 클래스 불균형, 포맷 변환까지 끝났다는 뜻은 아닙니다. AI Hub 페이지 대부분은 전처리 절차를 적지 않았습니다.
- 데이터 파일은 내려받지 않았습니다. 수치는 웹페이지 설명 기준이며 실제 파일과 대조하지 않았습니다.
- AI Hub와 해외 데이터는 대표적인 것을 골랐으며 전체 목록이 아닙니다(KAMP는 무료 50개 전체).

## 1. 국내: AI Hub (aihub.or.kr)

### 1-1. 이용 조건 ([이용정책](https://aihub.or.kr/intrcn/guid/usagepolicy.do))
- 확인한 상세 페이지에는 **내국인만 신청 가능**하다고 적혀 있고, 승인 후 내려받습니다.
- 일반 조항은 영리·비영리 **연구개발** 활용을 허용합니다. 데이터셋 판매 등의 상업적 이용은 수행기관과 별도 협의가 필요합니다.
- 승인 없는 제3자 제공·대여·판매는 불가합니다. 국외 이용과 국외 반출은 별도 합의가 필요합니다.
- AI 학습모델 학습용으로만 쓸 수 있고, NIA 사업 결과임을 표기해야 합니다.
- 데이터셋별 추가 조건이 있을 수 있습니다. 제품에 적용하기 전에 원문을 확인하세요.

### 1-2. 데이터셋

`번호`는 상세 페이지 주소 `https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=번호`의 값입니다.

| 번호 | 데이터명 (구축연도) | 공정·대상 | 형태 / 규모 | 라벨 | 상태 |
|---|---|---|---|---|---|
| [71900](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=71900) | SMT 공정 개선 멀티모달 (2025) | 전자부품 실장·납땜 | 이미지 51,355 + 센서(온습도·진동·가속도·소리) 51,355 | bbox, 센서 불량 0/1, 32라벨(정상 16·불량 16) | 라벨 |
| [71927](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=71927) | 에어 피팅 조립 상태 (2025) | 조립 검사 | 이미지 224,056, 어노테이션 678,523 | bbox·태깅·캡션. 피팅 8종, 체결 상태 4종 | 라벨 |
| [71918](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=71918) | 배터리 열폭주 제어 (2025) | 배터리 안전 시험(생산 공정 아님) | 열화상 + 센서 각 242,580 | 열폭주 1~6단계 | 라벨+분할 (80/10/10) |
| [71869](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=71869) | 연구개발용 리튬 이차전지 (2024) | 소재·셀 연구(논문에서 추출) | CSV 16,325,872건 | 잔류 방전 용량(회귀), 자동 라벨 | 라벨+분할, 전처리 CSV 설명 있음 |
| [71802](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=71802) | 이송장치 열화 예지보전 (2024) | 설비 보전(OHT·AGV, 테스트베드) | 센서 + 열화상, 전체 124,263세트 | 정상·관심·경고·위험 | 라벨. 최종 개방 이력은 있으나 본문에는 1차 개방분(약 13,121세트) 설명이 남아 있어 실제 제공량 확인 필요 |
| [71777](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=71777) | 김치 공정 비파괴 품질검사 (2023) | 식품(원물→절임→종균) | RGB·초분광 원천 272,184, 라벨 90,728 | 폴리곤 + 품질 3등급 | 라벨+분할, 초분광 npz 변환 |
| [71761](https://www.aihub.or.kr/aihubdata/data/view.do?dataSetSn=71761) | 용접 AI 학습 데이터 (2023) | 조선 용접(육안·방사선 검사) | 이미지 144,019 | 폴리곤. 기공, 균열, 언더컷, 융합불량 등 | 라벨+분할 (8:1:1) |
| [71690](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=71690) | LNG탱크 품질 검사 영상 (2023) | 용접·표면처리·파이프·케이블·절단·폼스프레이 | 원천 310,356, 어노테이션 332,274 | 분류·bbox·세그멘테이션 23클래스 | 라벨+분할 |
| [71687](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=71687) | 배터리 불량 이미지 (2023) | 이차전지 셀 외관·CT 검사 | 446,244 (CT 223,780 + RGB 222,464) | 폴리곤 결함(기공, 오염 등) | 라벨 |
| [71476](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=71476) | 금속 3D프린팅 스파크 (2022) | 금속 적층제조(PBF) | 이미지·영상·텍스트, 원천 약 5,664만 건 | bbox, 공정조건·기계적 물성 | 라벨 (8:1:1 언급) |
| [71478](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=71478) | 3D프린팅 형상 보정 (2022) | 비금속 3D프린팅 6방식 | 원천·라벨 각 221,040 | bbox, 출력 오류 코드(종류 목록 없음) | 라벨 |
| [71447](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=71447) | 선박 도장 품질 (2022) | 도장 검사 | 이미지 206,033, 객체 225,511 | 분류·폴리곤. 정상, 도장불량 7종, 도막손상 3종 | 라벨 (8:1:1 언급) |
| [578](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=578) | 부품 품질 검사 영상, 자동차 (2021) | 자동차 부품 외관 | 200,000 (단위 미기재) | bbox·세그멘테이션 | 라벨 |
| [579](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=579) | 부품 품질 검사 영상, 선박·해양플랜트 (2021) | 배관·용접 조인트·선체·덕트 | 200,000 (단위 미기재) | bbox·세그멘테이션 | 라벨 |

- 578, 579는 AI Hub에서 "교통물류" 분야로 분류되어 제조 필터에 나오지 않습니다.
- 제조 필터 목록(17건)에는 그 밖에 건설기계 무인 운행(71740), 가전 전력 사용량(71685), 조선 P&ID 심볼(71443), CMF 식별(71381), 실험기반 재료 물성(71339)이 있습니다. 이 5건은 상세 페이지를 확인하지 않았습니다.

### 1-3. 사용 전 확인할 불일치
- **71690**: 작업별 표 합계(약 286,010)와 어노테이션 총수(332,274)가 다릅니다.
- **71476**: 장비별 구성비 합이 102.19%이고, 장비별 합계와 라벨 총수가 1,356건 다릅니다.
- **71447**: 라이선스 이름은 CC BY-NC인데 링크는 BY-NC-SA입니다.
- **71918**: 센서 수가 "5종"과 "18종"으로 다르게 적혀 있습니다.
- **71927**: 이미지 해상도가 1920×1080과 1920×1200으로 다르게 적혀 있습니다.
- **71869**: 라벨 유형은 "분류"인데 실제 목표값은 연속값입니다.

## 2. 해외 공개 데이터

### 2-1. 표면·외관 결함 (이미지)

| 데이터 | 공정·대상 | 규모·라벨 | 상태 | 라이선스 / 상업적 이용 |
|---|---|---|---|---|
| [MVTec AD](https://www.mvtec.com/company/research/datasets/mvtec-ad) | 제품·소재 15종 외관 | 5,000장 이상, 픽셀 마스크. 학습셋은 정상만 | 라벨+분할 | CC BY-NC-SA 4.0 / 불가. 양식 작성 후 다운로드 |
| [MVTec AD 2](https://www.mvtec.com/company/research/datasets/mvtec-ad-2) (검색) | 검사 시나리오 8종 | 8,000장 이상, 약 30.4GB. 시험셋 정답은 평가 서버 | 라벨+분할 | CC BY-NC-SA 4.0 / 불가 |
| [VisA](https://github.com/amazon-science/spot-diff) | 12개 품목 외관 | 10,821장(정상 9,621·이상 1,200), 픽셀 마스크 | 라벨, 분할 CSV·스크립트 제공 | README는 CC BY 4.0. anomalib 문서는 NC-SA로 적어 LICENSE 파일 확인 권장 |
| [Real-IAD](https://arxiv.org/abs/2403.12580) (검색) | 30개 품목, 다시점 | 15만 장 이상 | 라이선스 외 상세 미확인 | 승인 필요. 비상업(제3자 정보, 미확정) |
| [KolektorSDD2](https://www.vicos.si/resources/kolektorsdd2/) | 생산품 표면 | 결함 356·정상 2,979, 결함 주석 | 라벨+분할 | CC BY-NC-SA 4.0 / 상업 이용은 문의 |
| [DeepPCB](https://github.com/tangsanli5201/DeepPCB) | PCB | 정상·검사 이미지 1,500쌍, bbox 6종 | 라벨+분할(학습 1,000) | MIT 표기와 "연구용만" 문구가 충돌 |
| [GC10-DET](https://github.com/lvxiaoming2019/GC10-DET-Metallic-Surface-Defect-Datasets) | 금속 표면 | 결함 10종, bbox. 장수는 출처마다 2,294 / 3,570 | 라벨 | 미기재. Baidu 링크 배포 |
| [NEU 표면결함](https://github.com/halmusaibeli/metal-defect-datasets) (검색) | 열연 강판 | 1,800장(200×200), 6종 | 라벨 | 미확인 |
| [Severstal](https://huggingface.co/datasets/Voxel51/severstal_steel_defects) (검색) | 평판 강재 | 결함 4종(이름 비공개), 위치+분류. 미러 기준 학습 12,568장 | 라벨 | "other", Kaggle 원 약관 적용 |

### 2-2. 센서·공정 데이터 (표·시계열)

| 데이터 | 공정 | 규모·라벨 | 상태 | 라이선스 |
|---|---|---|---|---|
| [SECOM](https://archive.ics.uci.edu/dataset/179/secom) | 반도체 제조 수율 | 1,567건, 센서 591개, 불합격 104건 | 원본(결측치 있음, 분할 없음) | CC BY 4.0 |
| [AI4I 2020](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset) | 설비 예지보전, **합성 데이터** | 10,000행, 고장 여부 + 고장유형 5종 | 라벨, 결측 없음, 분할 없음 | CC BY 4.0 |
| [Steel Plates Faults](https://archive.ics.uci.edu/ml/datasets/steel+plates+faults) (검색) | 강판 결함 | 1,941건, 특징 27개, 7종 | 라벨 | CC BY 4.0 |
| [나사 체결 데이터](https://zenodo.org/records/15393134) | 조립(체결) | 34,000회 이상, 토크·각도 시계열, 시나리오 6개 | 라벨, 원본 신호, 분할 없음 | CC BY 4.0 (더 새 버전 있음) |
| [NASA PCoE](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/) | 밀링 공구마모, 베어링 수명 등 | 가동~고장 시계열 | 대부분 원본 | 페이지에 미기재. 일부는 직접 다운로드 불가 |
| [PHM 2010 밀링](https://ieee-dataport.org/documents/2010-phm-society-conference-data-challenge) (검색) | CNC 공구 마모·잔여수명 | 커터 6개(학습 c1·c4·c6, 시험 c2·c3·c5), 절삭력·진동·음향방출 | 원본(회귀 과제) | 미확인 |
| [Bosch 생산라인](https://www.kaggle.com/c/bosch-production-line-performance) (검색) | 생산라인 불량 예측 | 익명화된 대규모 측정값 표 | 품질 합불 예측용 | 미확인(Kaggle 약관 확인) |
| [WM-811K](https://arxiv.org/pdf/2411.11029) (검색, 활용 논문) | 반도체 웨이퍼맵 | 811,457장 중 172,950장만 라벨. 정상 비중 약 85% | 일부 라벨 | 미확인, 공식 다운로드 주소 미확인 |

NASA 저장소의 C-MAPSS는 항공 엔진 **시뮬레이션**이어서 제조 공정 데이터는 아닙니다. 예지보전 연습용으로는 쓸 수 있습니다.

### 2-3. 추가 후보 (내용 미확인)
- [Kaggle 주조품 검사 이미지](https://www.kaggle.com/datasets/ravirajsinh45/real-life-industrial-dataset-of-casting-product), [Kaggle CNC 공구마모](https://www.kaggle.com/datasets/shasun/tool-wear-detection-in-cnc-mill): 제목 수준만 확인했습니다.
- [CiP-DMD](https://zenodo.org/records/8420132): 다단계 절삭가공과 품질검사를 연결한 데이터이지만, 이 링크에는 논문 PDF만 있고 데이터 파일은 없습니다.

## 3. 더 찾아볼 때 쓰는 목록
- [awesome-industrial-datasets](https://github.com/jonathanwvd/awesome-industrial-datasets): 산업 데이터 모음
- [Fraunhofer 생산 분야 ML 데이터 개요](https://www.ipt.fraunhofer.de/content/dam/ipt/en/documents/projects/20190708_DataSet_ML_v23.pdf) (2019년 자료)
- [DLR 제조 공개 데이터 리뷰](https://elib.dlr.de/211380/1/Review%20Publicly%20Available%20Datasets%20Manufacturing%20Systems.pdf)
- [산업 결함검출 데이터셋 리뷰 논문](https://arxiv.org/abs/2406.07694)

## 4. 목적별 추천

| 목적 | 먼저 볼 데이터 |
|---|---|
| 국내 현장형 비전 검사 | AI Hub 71761(용접), 71690(LNG탱크), 71447(도장), 71687(배터리) |
| 이미지+센서 멀티모달 | AI Hub 71900(SMT), 71802(예지보전) |
| 정상 이미지만으로 이상탐지 | MVTec AD(비상업), VisA(라이선스 확인 후) |
| 표 데이터 입문 | AI4I 2020(합성), SECOM(전처리·불균형 연습) |
| 공구 마모·설비 수명 | NASA 밀링·베어링, PHM 2010 |
| 상업 활용 검토 | CC BY 4.0인 SECOM, Steel Plates, AI4I, 나사 체결부터. AI Hub는 위 이용정책 확인 |

사출성형, 프레스, 주조(다이캐스팅), 열처리는 이번에 확인한 AI Hub 데이터에서는 전용 데이터셋을 찾지 못했지만 **KAMP에 있습니다.** 이 공정이면 KAMP를 먼저 보세요.
