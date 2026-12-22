# 데이터 안내

| 파일 | 내용 |
|---|---|
| `heritage_visitors_daily.parquet` | 개소별 일별 관람객 |
| `sites.csv` | 23개소 구분, 위치, 휴관 요일 |
| `calendar_kr_2015_2025.csv`, `cal.csv`, `cal_2026.csv` | 공휴일·명절 달력 |
| `weather_daily.parquet` | 날씨(확보했지만 최종 모형에는 쓰지 않음) |
| `free_open_notice.csv`, `covariates_free_open.csv` | 무료개방일과 공지 날짜 |
| `free_events_v7.csv` | 특별 무료개방 행사와 공지 날짜 |
| `chronos_series_*.parquet` | Chronos-2 예측 결과 |
| `eval_rows_v7.parquet`, `baselines3_rows_v7.parquet` | 평가용 표 |

## 출처와 라이선스

### 관람객 수

| 데이터 | 제공 기관 | 주소 | 이용허락범위 (원문) |
|---|---|---|---|
| 국가유산청 궁능유적본부_4대궁 관람객 수 현황 | 국가유산청 궁능유적본부 (관리부서 서비스기획과) | https://www.data.go.kr/data/15040885/fileData.do | 「공공저작물 : 출처표시 (제 1유형)」 |
| 국가유산청 궁능유적본부_조선왕릉 관람객 수 현황 | 국가유산청 궁능유적본부 (관리부서 서비스기획과) | https://www.data.go.kr/data/15064582/fileData.do | 「공공저작물 : 출처표시 (제 1유형)」 |

출처표시 (공공누리 제1유형 이용약관의 표시 예시를 따름):

> 본 저작물은 '국가유산청 궁능유적본부'에서 '2020～2026년' 작성하여 공공누리 제1유형으로 개방한 '국가유산청 궁능유적본부_4대궁 관람객 수 현황(작성자: 국가유산청 궁능유적본부 서비스기획과)'과 '국가유산청 궁능유적본부_조선왕릉 관람객 수 현황(작성자: 국가유산청 궁능유적본부 서비스기획과)'을 이용하였으며, 해당 저작물은 '공공데이터포털, https://www.data.go.kr/data/15040885/fileData.do · https://www.data.go.kr/data/15064582/fileData.do'에서 무료로 다운받으실 수 있습니다.

- 작성 연도 2020～2026년은 여기에 쓴 연도별 판의 등록일 범위입니다 (아래 「만든 방법」의 판 목록). 2022년판까지는 기관명이 「문화재청 궁능유적본부」입니다.
- 변경 내용: 연도별 넓은 표를 날짜 × 개소의 긴 표로 바꾸고, 해마다 다른 개소·구분 표기를 하나로 맞추고, `total`(= 유료 + 무료) 열을 더했습니다. 관람객 수 값은 바꾸지 않았습니다.
- 공공누리 제1유형은 상업적 이용과 변경 이용을 허락합니다. 공공기관이 이 정리본을 후원하거나 이 정리본과 특수한 관계에 있는 것처럼 표시하지 않습니다.

### 개소 좌표

국가유산청 국가유산 검색 오픈API 상세(`https://www.khs.go.kr/cha/SearchKindOpenapiDt.do`)의 사적별 `longitude`·`latitude` 와 소재지(`ccbaLcad`)입니다. 조회일 2026-10-10. 개소마다 요청한 식별자는 `sites.csv` 의 `coord_source` 에 있습니다.

### 날씨

NASA POWER 일별 점 API (`https://power.larc.nasa.gov/api/temporal/daily/point`, API v2.10.0, 시간 기준 LST, community RE). 매개변수 `T2M`·`T2M_MAX`·`T2M_MIN`·`PRECTOTCORR`. NASA POWER 가 요청하는 출처 표기는 아래 두 문장입니다.

> The data was obtained from National Aeronautics and Space Administration (NASA) Langley Research Center's Prediction Of Worldwide Energy Resources (POWER) project funded through the NASA Earth Science Division.
>
> The data was obtained from the POWER Project's Daily 2.10.0 version on 2026/10/10.

**정확도.** NASA POWER 는 격자 자료라 23개소의 날씨가 4개 계열뿐이고, 궁 4곳과 종묘를 포함한 18곳이 같은 값을 씁니다. 기상청 서울 관측소(지점 108) 일별 값과 비교하면 기온(`t2m` 대 일평균 기온, 3,876일)의 상관은 0.989 입니다. 강수(`precip_mm`)는 관측 강수가 남아 있는 1,167일에서 상관이 0.445 이고, 관측소에서 1mm 이상 비가 온 날 가운데 이 파일도 1mm 이상인 날은 70.8%, 관측 10mm 이상인 날 243일 가운데 이 파일도 10mm 이상인 날은 56.0% 입니다. 그래서 강수량은 연속값보다 비 온 날 여부(0·1)로 쓰기를 권합니다. 비교에 쓴 관측값은 NOAA GHCN-Daily 의 `KSM00047108`(공개 자료)입니다.

### 공휴일

Python 패키지 `holidays` 0.103 (MIT License, https://github.com/vacanza/holidays) 의 `holidays.KR(language="ko")`.
