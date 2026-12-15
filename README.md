# 가게열기전 데이터: 한국 프랜차이즈 업종별 통계

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25232736.svg)](https://doi.org/10.5281/zenodo.25232736)

[가게열기전](https://beforeopen.co.kr)이 **공정거래위원회 가맹사업 정보공개서** 공공데이터를 업종별로 집계해 공개하는 데이터예요.
가게열기전은 프랜차이즈 브랜드별 창업비용·평균매출·가맹점 수·폐점률을 같은 기준으로 정리하고 정보공개서 원문과 대조해 비교하는 무료 창업 정보 서비스예요.

- 출처: 공정거래위원회 가맹정보(공공데이터포털 [data.go.kr](https://www.data.go.kr), 이용허락범위 제한 없음)
- 대상: 브랜드 **6,822개**, **2024년 실적**(2025년 공개분)
- 원문 대조: 가게열기전이 정보공개서 원문([franchise.ftc.go.kr](https://franchise.ftc.go.kr))으로 확인해 고친 값을 반영했어요 ([검증 기록](https://beforeopen.co.kr/verify/))
- 브랜드별 값이 아니라 **업종별 합계와 가운데값**만 담았어요. 대표자 이름 같은 개인 정보는 없어요.

## 파일

| 파일 | 내용 | 행 |
|---|---|---|
| [`data/franchise-by-sector.csv`](data/franchise-by-sector.csv) | 외식·서비스·도소매 대분류별, 그리고 전체 | 4 |
| [`data/franchise-by-category.csv`](data/franchise-by-category.csv) | 한식·치킨·커피·편의점 등 업종 44개별 | 44 |

## 열 설명

| 열 | 뜻 |
|---|---|
| `brands` | 브랜드 수 |
| `stores` | 2024년 말 가맹점 수 합계 |
| `new_stores` | 2024년 신규 개점 수 합계 |
| `closures` | 2024년 계약 종료 + 계약 해지 수 합계 (명의 변경은 넣지 않음) |
| `stores_at_start` | 폐점률 계산에 쓴 2024년 초 가맹점 수 합계 |
| `closure_rate_pct` | 폐점률 = `closures` ÷ `stores_at_start` × 100 (업종 전체를 합쳐 계산) |
| `median_avg_sales_10k_krw` | 브랜드별 가맹점 연평균매출의 가운데값, 만 원 (매출이지 순이익이 아님) |
| `median_startup_cost_10k_krw` | 브랜드별 창업비용(가맹본부에 내는 비용 합계, 점포 임차비 제외)의 가운데값, 만 원 |
| `brands_with_sales` / `brands_with_cost` | 가운데값 계산에 쓴 브랜드 수 (공시값이 없는 브랜드는 뺌) |

## 이 데이터가 보여 주지 않는 것

- 정보공개서는 가맹본부가 제출한 자료예요. 실제 개별 매장의 매출이나 수익을 보장하지 않아요.
- 정보공개서의 매출·비용은 범위(예: 3억~3억 4천만 원)로 공개돼요. 가운데값은 각 범위의 중간값으로 계산했어요.
- 폐점률은 가맹계약 종료·해지 비율이에요. 직영점과 명의 변경(양도)은 넣지 않았어요.
- 업종 분류는 공정위 분류를 따랐어요.

## 라이선스와 인용

가게열기전의 집계는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)으로 공개해요. 출처를 함께 밝혀 주세요.

> 가게열기전 (2026). 가게열기전 데이터: 한국 프랜차이즈 업종별 통계 (v2026.12) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25232736

인용 정보는 [`CITATION.cff`](CITATION.cff)에 있어요.

## English summary

Aggregated statistics on Korean franchise businesses from the Korea Fair Trade Commission (KFTC) franchise disclosure documents, published by [Beforeopen (가게열기전)](https://beforeopen.co.kr): 6,822 brands, 2024 results, by sector (food service, services, retail) and by 44 categories. Columns: brands, stores, new stores, closures (contract expiry + termination), closure rate, median average annual sales per store and median startup cost (both in 10,000 KRW). Values reflect corrections checked against the original disclosure documents. Licence: CC BY 4.0.

---
운영: 주식회사 알토웍스. 숫자 정정 요청은 이슈로 남기거나 [가맹본부 안내](https://beforeopen.co.kr/partners/)를 봐 주세요.
