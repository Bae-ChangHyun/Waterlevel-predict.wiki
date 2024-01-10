# Waterlevel prediction (last update 2023.12.15)
# 아래는 단순 참조용. 더 자세한 프로젝트는 아래 노션 참조.
<a href="https://www.notion.so/55301e5d1c8f4c08b78db12de2e16994?pvs=4"><img src="https://img.shields.io/badge/%EC%A3%BC%EC%A0%9C2-3776AB?logo=notion&logoColor=%23000000&color=%23FFFFFF&link=https%3A%2F%2Fwww.notion.so%2F55301e5d1c8f4c08b78db12de2e16994%3Fpvs%3D4"/></a>

```bash
├── data                    
│   ├── 2023_js_answer.csv : 2023년 1~9월 잠수교 수위 
│   ├── 2023_wl_answer.csv : 2023년 1~9월 잠수교, 청담대교, 행주대교, 한강대교 수
│   ├── full_data.csv: 2013~2023년 전체 데이터 
│   └── ppd_data.csv: full_data의 전처리된 데이터  
├── code
│   ├── Collect_data.py: api를 이용한 데이터 수집
│   ├── Prepare_data.py: 수집된 데이터 병합 및 기본 전처리 
│   ├── EDA.ipynb: 데이터 eda, 전처리, feature engineering 
│   ├── hangang_predict.ipynb: subject 1에 해당하는 모델링 및 결과 추론
│   ├── leadtime_predict.ipynb: subject 2에 해당하는 모델링 및 결과 추론
│   ├── data_source.txt: 수집하고자하는 데이터 목록
└── └── .env : api key를 저장하는 환경변수
```
* * * * * * * * *

## [Collect_data.py]

데이터 수집- api를 이용한 크롤링 방식

  <b>유의사항</b> <br>
  -> 미리 한강홍수통제소, 바다누리 해양정보서비스의 API키를 발급받아서 code 폴더내에 `.env` 파일을 생성하여 api를 입력해놔야함.<br>
  (api key에 "" 로 감싸면 안되고 그대로 붙여넣어야 함.)
```python
# 한강홍수통제소 api key
SERVICE_KEY=XXX
# 바다누리해양정보서비스 api key
SERVICE_KEY2=XXX
```
  -> (bridge,dam,tide 등)입력 받을 시 오타 입력 시 경고 없이 종료되니 입력 형식 확인 필요.<br>
  -> 모든 데이터는 10분 간격의 데이터로 수집.<br>
  -> root 디렉토리 하위에 data 폴더가 생성되어 저장.<br>
  -> 년,월 별로 파일이 개별 생성 이후 다음 Preprocessisng_data.py를 이용하여 병합해야 함.<br>
  -> 다른 지점의 데이터를 수집하려면, 폴더 내 data_source.txt에 동일 형식으로 추가해주면 됨.<br> 
  
  - [한강홍수통제소](https://hrfco.go.kr/main.do)<br>
      - `data/bridge/` <br>
          잠수교, 청담대교, 한강대교, 행주대교, 광진교, 팔당대교, 중랑교 수위 및 유량 <br>
      - `data/dam/` <br>
          팔당댐 수위, 유입량, 저수량, 공용량, 방류량 <br>
      - `data/rf/` <br>
          대곡교, 진관교, 송정동 강수량 <br>
  
  - [바다누리해양정보서비스](http://www.khoa.go.kr/oceangrid/khoa/intro.do) <br>
      - `data/tide/` <br>
          강화대교 조위 <br>

## [Preprocessing_data.py]

데이터 병합 <br>

<b>유의사항</b> <br>
-> Collect_data.py를 이용하여 수집된 데이터가 있어야 함.(경로 변경x) <br>
-> (bridge,dam,tide 등)입력 받을 시 오타 입력 시 경고 없이 종료되니 입력 형식 확인 필요 <br>
-> 기본 제공 지점 외 다른 지점을 추가 수집할 경우 py내 `def preprocessing`에 수위->해발표고 변환 값을 튜닝해줘야 함.(한강홍수통제소 참고)  <br>
-> 기본적으로 년,월로 나눠있는 데이터들을 병합. <br>
-> 최종적으로 `data/full_data.csv`가 생성됨 

## [EDA.ipynb]

데이터 EDA <br>

### EDA <br>
-> 각 대교들의 수위 비교. <br>
-> 각 대교들의 변화 파악(하류에 있는 수위가 먼저 변함. 전류리>한강대교>행주대교>잠수교..) <br>
-> 년,월별 수위 추세 확인(특정 월, 특정 년에 수위가 높음) <br>

### Preprocessing<br>
-> 각 데이터들의 이상치 제거 <br>
-> 결측치가 50% 이상 및 다중공산성 발생하는 column 제거 <br>
-> 이전 30분의 이동 평균을 이용하여 결측치 제거 <br>

### Feature engineering  
-> hour, month 컬럼 추가 및 sin, cos 변환 <br>
-> 각 대교별 10분전 수위 추가 <br>

## [hangang_predict.ipynb, leadtime_predict.ipynb]

-> 선행시간 target, 모델 방식(월별,홍수기,전체 학습), parameter을 선택 가능. <br>

### [hangang_predict.ipynb]
-> 각 대교별 선행시간 10분에 수위를 예측. <br>
-> 3가지 model 학습 방식을 선택 - 월별/홍수기 유무/전체 <br> 
-> 각 대교별로 3가지 방식을 모두 사용하여 월별로 가장 좋은 결과를 선택. <br>

### [leadtime_predict.ipynb]
-> 다양한 선행시간에 2023년 잠수교 수위를 예측하여 정확도 비교.  <br> 
-> tune된 하이퍼 파라미터를 이용하여 각 선행시간을 예측 및 feature importance 확인 <br>
-> 선행시간별 모델 구성을 class로 작성하여 쉽게 다양한 선행시간 비교 가능


