# 📡 TMT Research Radar

### TMT(Technology·Media·Telecom) 산업 회계 이슈 자동 모니터링

> **TMT 산업 감사를 준비하며 만든 회계 이슈 자동 리서치 저장소**입니다.
> DART 공시 · 뉴스 · 회계법인 산업 리포트를 매주 자동으로 수집해, 업종과 회계 토픽으로
> 분류하고 대시보드로 정리합니다. 커밋 히스토리가 그대로 리서치 로그가 됩니다.
>
> **업종 5분류** — 엔터 · 미디어 · 통신 · 게임 · IT
> **대상 기업 67개사** — 삼정KPMG 연결재무제표 감사실적(사업보고서) 중 TMT 관련 피감사회사
> 39곳(`kpmg: true`)에, 산업 커버리지 보강을 위한 규모 있는 기업 28곳을 더했습니다.
> ([config/companies.yml](config/companies.yml))

## 왜 TMT인가
회계법인은 이 산업군을 **TMT(Technology, Media & Telecommunications)** 부문으로 묶어 다룹니다.
그리고 TMT는 회계처리 판단이 특히 어려운 영역입니다.

| 판단이 갈리는 지점 | 기준 |
|---|---|
| 게임 아이템 결제를 **언제** 수익으로 볼 것인가 | IFRS 15 |
| 플랫폼 중개 매출을 **총액이냐 순액이냐** | IFRS 15 |
| 콘텐츠 제작비·개발비를 **자산화할 수 있는가**, 손상은 | IAS 38 / IAS 36 |
| 데이터센터 계약이 **리스인가 용역인가** | IFRS 16 |

실무에서 반복 쟁점이 되는 이 판단들을 **공시(1차 근거) + 뉴스(최신 사례) + 회계법인 리포트(실무 해석)**
세 갈래로 추적하도록 자동화했습니다.

## 구조
```
config/     대상 기업(업종 5분류) · 회계 키워드 · 리포트 소스
scripts/    ① DART 공시  ② 뉴스 모니터링  ③ 회계법인 리포트  → 대시보드 렌더
topics/     회계 토픽별 심화 정리 문서 (수동 분석 + 자동 사례 축적)
.github/    매주 자동 실행 워크플로
```

## 파이프라인
| # | 스크립트 | 소스 | 산출 |
|---|---|---|---|
| ① | `dart_collector.py` | DART Open API | 대상 기업 공시 중 회계이슈 건 |
| ② | `news_monitor.py` | Google 뉴스 RSS | 주요 뉴스 + 회계·감사 기사(태깅) |
| ③ | `report_collector.py` | 삼일·삼정·딜로이트·EY 인사이트 | 산업/회계 리포트 |
| → | `build_dashboard.py` | 위 3종 통합 | 아래 대시보드 + 커밋 |

## 로컬 실행
```bash
pip install -r requirements.txt
export DART_API_KEY=...            # https://opendart.fss.or.kr (무료)
python scripts/update_corp_codes.py   # 최초 1회: corp_code 자동 채움
python scripts/dart_collector.py      # DART 공시 (DART_API_KEY 필요)
python scripts/news_monitor.py        # 뉴스 (Google 뉴스 RSS — 키 불필요)
python scripts/report_collector.py    # 회계법인 리포트 (키 불필요)
python scripts/build_dashboard.py
```
뉴스·리포트는 API 키가 필요 없습니다. GitHub 저장소 Settings → Secrets 에 **`DART_API_KEY`** 하나만
등록하면 매주 자동 실행됩니다.

## 회계 토픽 심화 정리
- [IFRS 15 — 수익인식](topics/ifrs15-revenue.md)
- [IFRS 16 — 리스](topics/ifrs16-lease.md)
- [무형자산 (IAS 38)](topics/intangible-assets.md)
- [플랫폼 기업 회계 이슈](topics/platform-cases.md)
- [콘텐츠 산업 구조](topics/industry-structure.md)
- [엔터기업 회계 이슈](topics/entertainment-issues.md)

---

## 📊 최신 수집 대시보드
> 아래 내용은 **GitHub Actions가 매주 월요일 08:00(KST) 자동 실행**하여 갱신·커밋합니다
> (`.github/workflows/research.yml`). 즉 아래 표는 고정된 스냅샷이 아니라 **매주 새로 수집된 결과**로
> 교체되며, 커밋 히스토리에 주차별 리서치 기록이 쌓입니다. 수동 실행은 Actions 탭 → Run workflow.

<!--RADAR:START-->
_최종 갱신: 2026-12-28 11:50 KST_

**수집 현황** — DART 공시 171 · 뉴스 343 · 회계법인 리포트 2

### 📄 DART 공시 (회계 이슈 필터)
_종류별: 실적 73 · 📘정기 54 · 🔴정정 29 · 🟡주요사항 15_

| 종류 | 업종 | 기업 | 일자 | 공시 |
|---|---|---|---|---|
| 🔴정정 | 게임 | 크래프톤 | 20261224 | [[기재정정]특수관계인에대한출자](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261224000436) |
| 🔴정정 | 게임 | 크래프톤 | 20261224 | [[기재정정]타법인주식및출자증권취득결정](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261224800488) |
| 🔴정정 | 게임 | 네오위즈 | 20261223 | [[첨부정정]주요사항보고서(회사합병결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261223000452) |
| 🔴정정 | 통신 | 에스케이브로드밴드 | 20261223 | [[기재정정]증권신고서(분할)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261223000790) |
| 🔴정정 | IT | 다우기술 | 20261223 | [[기재정정]타법인주식및출자증권취득결정](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261223800777) |
| 🔴정정 | 게임 | 더블유게임즈 | 20261221 | [[기재정정]주요사항보고서(타법인주식및출자증권양수결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261221000238) |
| 🔴정정 | IT | 비바리퍼블리카 | 20261218 | [[기재정정]특수관계인에대한출자](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261218000487) |
| 🔴정정 | 게임 | 네오위즈 | 20261217 | [[첨부정정]주요사항보고서(회사합병결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261217000591) |
| 🔴정정 | 게임 | 더블유게임즈 | 20261211 | [[기재정정]주요사항보고서(타법인주식및출자증권양수결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261211000532) |
| 🔴정정 | IT | 카카오 | 20261208 | [[기재정정]주요사항보고서(회사분할결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261208000151) |
| 📘정기 | IT | 당근마켓 | 20261127 | [분기보고서 (2026.09)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261127000285) |
| 📘정기 | IT | 무신사 | 20261127 | [분기보고서 (2026.09)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261127000295) |
| 📘정기 | 게임 | 넷마블 | 20261116 | [분기보고서 (2026.09)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116001002) |
| 📘정기 | 게임 | 엔씨소프트 | 20261116 | [분기보고서 (2026.09)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116002195) |
| 📘정기 | 게임 | 크래프톤 | 20261116 | [분기보고서 (2026.09)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116001814) |
| 📘정기 | 게임 | 위메이드플레이 | 20261116 | [분기보고서 (2026.09)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116001019) |
| 📘정기 | 게임 | 컴투스 | 20261116 | [분기보고서 (2026.09)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116002172) |
| 📘정기 | 게임 | 더블유게임즈 | 20261116 | [분기보고서 (2026.09)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116001237) |
| 📘정기 | 게임 | 데브시스터즈 | 20261116 | [분기보고서 (2026.09)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116001692) |
| 📘정기 | 엔터 | 디어유 | 20261116 | [분기보고서 (2026.09)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116001157) |
| 🟡주요사항 | 게임 | 네오위즈 | 20261216 | [주요사항보고서(회사합병결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261216000303) |
| 🟡주요사항 | 통신 | 케이티 | 20261215 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261215000497) |
| 🟡주요사항 | 미디어 | 씨제이이엔엠 | 20261210 | [주요사항보고서(자기주식처분결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261210000537) |
| 🟡주요사항 | IT | 카카오 | 20261130 | [주요사항보고서(자기주식처분결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261130001358) |
| 🟡주요사항 | IT | 삼성에스디에스 | 20261127 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261127001039) |
| 🟡주요사항 | 미디어 | 제일기획 | 20261124 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261124000020) |
| 🟡주요사항 | 게임 | 더블유게임즈 | 20261110 | [주요사항보고서(타법인주식및출자증권양수결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261110000002) |
| 🟡주요사항 | IT | 카페24 | 20261110 | [주요사항보고서(자기주식취득신탁계약해지결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261110000296) |
| 🟡주요사항 | IT | 카카오 | 20261105 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261105000008) |
| 🟡주요사항 | 게임 | 크래프톤 | 20261103 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261103000268) |
| 실적 | IT | 다우기술 | 20261209 | [증권발행실적보고서](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261209000442) |
| 실적 | 게임 | 펄어비스 | 20261112 | [연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261112900686) |
| 실적 | 게임 | 컴투스 | 20261112 | [연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261112900678) |
| 실적 | 게임 | 더블유게임즈 | 20261112 | [영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261112800030) |
| 실적 | 게임 | 더블유게임즈 | 20261112 | [연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261112800026) |
| 실적 | IT | 네이버 | 20261112 | [영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261112800028) |
| 실적 | IT | 네이버 | 20261112 | [연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261112800027) |
| 실적 | 게임 | 엔씨소프트 | 20261111 | [연결재무제표기준영업실적등에대한전망(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261111800334) |
| 실적 | 게임 | 엔씨소프트 | 20261111 | [연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261111800311) |
| 실적 | 게임 | 위메이드플레이 | 20261111 | [연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261111900470) |

### 📰 뉴스 모니터링 (🔴 = 감사·재무제표 신호)
_구분: 🔴회계신호 13 · 🔵회계이슈 23 · 일반 307_

| 구분 | 업종 | 기업 | 기사 | 회계토픽 | 출처 |
|---|---|---|---|---|---|
| 🔴회계신호 | 게임 | 펄어비스 | [경실련, 국세청·금감원에 5개 게임사 신고… GVP 계약 회계처리 검증 요구](https://news.google.com/rss/articles/CBMia0FVX3lxTFB0Vm1ub053ekhzd2lQRzhwOHFSYWgwQS1rMWpOQnpRQlpiMm5tREp1ME0xalBJMUtKMTk1TEJhMnc4YWI0QU9lUnRuWFVGS3VkcG5TMXE3UVpCY2FjeHE4d2J4VXlSWWlPUVA40gFvQVVfeXFMTlNmd2dmOG5XSGNUVXdzbjgxMmJCR0ZKTXZqSDJvMTNWTnhyOXRWeXRESnZyWlAwMnAyT3ExQ3ZVSXNjSHZ6LUZUbngyT1BPZW5fcGJTLVlaX19Tcm5UM3N5RnJ6S0V3X01OMjZMS0F3?oc=5) | - | 시사위크 |
| 🔴회계신호 | 게임 | 스마일게이트 | [스마일게이트 'IPO 소송' 2심 돌입…CB 회계처리 공방 - 블로터](https://news.google.com/rss/articles/CBMiaEFVX3lxTE8wR2FkT0VGYmlIWVgxQW1tYW5xQTBFd0ZXMFRsekU5Q0lPRDdLcjF0bVBDd1pITTBxNmllQUtjRmlqVEcyV005d3BKNzl1cDZiVHFSd0U4YmpPazkwNXoxRzQ0Y2F6a3gx0gFsQVVfeXFMTWtiQnFpS1ZBOHVuSWV5amI3VWRFaWdTbUZ4eU1lMWFNVXhFblI1c2U2TkFOV2dWcE5rS0VIQllrc2N1SFRPWjl2eDdOa2hvamhUeWtaVG1vTGw2b2phUWowZndzMXNTNmVBOVFU?oc=5) | - | 블로터 |
| 🔴회계신호 | 게임 | 스마일게이트 | [미래에셋증권·스마일게이트 IPO 소송 2심…‘계약 취지’ vs ‘회계기준’ ](https://news.google.com/rss/articles/CBMia0FVX3lxTE9kVTFRajhxMHdYZ3kwMkczZ3lQa3gxWXlMN0JySnZHbXM1dFlNZVNCN2tyQlRmU1VDdUNhNFA1VjBSYk9zWkhRQmpKNnRmQ0dmdmRRXzY5TUZKNFU1ZnF5TEJHMmw3QlctWHBR?oc=5) | - | 더리브스 |
| 🔴회계신호 | 게임 | 컴투스 | [[재무제표 이야기] 컴투스 명암 엇갈린 10년...미래는 - 생생비즈플러스](https://news.google.com/rss/articles/CBMibEFVX3lxTFBLLTQzb1pZam9pTm5QTXhNc0trU1dDZ25RMnFHQzNqT205STRTbTZ2dDl5TG4zTnhLTy1zczNIcUIwcGtNRm9iUUdNN1YzOXNiTTllXzdFaGRPbndkQkxhb0ZoWjdiMFhBbHloeQ?oc=5) | - | 생생비즈플러스 |
| 🔴회계신호 | 엔터 | 하이브 | [하이브(이재상·352820) 기말 현금 5,349.1억 vs 집계 CB 4,](https://news.google.com/rss/articles/CBMiYEFVX3lxTE1yZUZNaDVIZ1JIaWh3Ml9BcVJaemxEb2I5NGtKR2JjTG5NWFBTZXhBOGcySkRTanFLcUc1UF93d1BwaFFaZG1wT1hCWEU0NnpSME9ORVJNVEdKVGZyUG1QUQ?oc=5) | - | 데일리연합 |
| 🔴회계신호 | 엔터 | 하이브 | [의견거절·재무제표 재작성…'암살자(들)' 제작사 하이브미디어코프 회계관리 도](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1Tc1FHRU5CMFp6LUlBcUJkd0FtU195bV9fRGQ2R0NDMjMxWDJ4UW9OTXVRcFRHMzdhSWdiaEVIRkl5WmY5czB3RkJpb0tFdkJHUm5FekFsMzVUdw?oc=5) | - | 블로그 |
| 🔴회계신호 | 미디어 | 콘텐트리중앙 | [중앙그룹 채권 피해자들, 금감원에 회계법인 감리 요구..."돌려막기 규명" ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5wdTRtX0dLQU5xZENjanI3OVRkUTlaZlllQ1JhMEQ2NXVhZ0lxcmdzcXNGN2lmM3BTYUE3bFAwLUQ5QVQyQnZYY090TnRRT3FsWE1wNS14MVRLMGRTWDlB?oc=5) | - | 조세일보 |
| 🔴회계신호 | 미디어 | 콘텐트리중앙 | [‘몸값 6000억원?’…중앙일보 진짜 가격표는 [재무제표 AI 독해] - 한](https://news.google.com/rss/articles/CBMibEFVX3lxTE1MbUtmTVBIS3ptTXgzUzNIRHZ2eXc3NnUzSXVlSEhxU0ZOcVI1VTZ1MENuVUFCNTFmMlJaMXE0SHlaSGU1WVVhZnk4S3dFWWwtRWx1aGY3cml2VDlyQVowVXdORnhJWlZwTERtRA?oc=5) | - | 한경매거진 |
| 🔴회계신호 | IT | 네이버 | [제일엠앤에스, 2024년 감사의견 '적정' 정정…상폐 변수 완화 - 블로그](https://news.google.com/rss/articles/CBMiWkFVX3lxTFBlaFRzRHUzVlJsbHdVQlhlV2R0QnBBRXVhS2ZJZGttVmtYZFo3SjV6eVpNUklMN2tpNEplMlJEbDZnNXhQUTZtTjZFdTlMMlkxM09vSDNBSzdkUQ?oc=5) | - | 블로그 |
| 🔴회계신호 | IT | 더존비즈온 | [[SFS 2.0]재무제표 밖 거래망까지 읽는다…AI가 넓힌 신용평가 - 비즈](https://news.google.com/rss/articles/CBMia0FVX3lxTFBBOFR0QWktVXlHMWpfSjFlTVEzTk1kTm9QQzhjN2VTYWpOVFcwVnlMUnNxNXZ5MzRqOWJBNnY0aWlPY2JWZ2NGNWdkV3hlMXpRdmxjQmtucVc3aHVDRVgxMHlVNGJhRGtQVldr?oc=5) | - | 비즈워치 |
| 🔴회계신호 | IT | 무신사 | [[재무제표 이야기] 무신사, 재무제표는 더없이 훌륭한데...문제는 오너리스크](https://news.google.com/rss/articles/CBMibEFVX3lxTE1jV2NfN21Kc29OVUJ6bk92V01SLS1HaDV1SlFkeUlfOFpqMU8taHFXQUJVT1JYNjBkWVpRenpqMzZwUnZ2OExBbTdaTVRrNm5ZWHhwa2pHZTBwM0xnNnc1c2paZTJjY29XdWR1UA?oc=5) | - | 생생비즈플러스 |
| 🔴회계신호 | IT | 컬리 | [컬리·풀무원 재무제표…좋은 숫자만 믿으면 생기는 일 - 자본시장뉴스](https://news.google.com/rss/articles/CBMiZ0FVX3lxTE96S0pOeklqUjhkWngyNlYtaHJzN1VTREtXcXpzN0JjSTRVTWU2NEFHeEpsUEFwYU16SVA5TXpxM1gycDN6T3o5eE01Q1ozVzl2ekVWbm01Q0o5c0o4bG5pTDdPUlpKVjg?oc=5) | - | 자본시장뉴스 |
| 🔴회계신호 | IT | 컬리 | [[재무제표 이야기] 흑자 전환 컬리...그래도 여전히 '미생(未生)' - 생](https://news.google.com/rss/articles/CBMibEFVX3lxTE1CZHpNRmxVcHB3N3hSazFQYkNJelpma2U0UzVNSjBkcThaNmUxcWlfZGVRWS1STGZzcF9vVVZRb1hfdWdhMEJWRWw4M1RwWjdQM1FGa2tEOXhZdDlaMnZCU0hrV3M0LWd0a0xNcw?oc=5) | - | 생생비즈플러스 |
| 🔵회계이슈 | 게임 | 넷마블 | [[국정감사] "게임판 음원 사재기" 논란에도 정부 조사 없어…김재원, 순위조](https://news.google.com/rss/articles/CBMibkFVX3lxTE1hS2V5dnlPSWVXZkZfOHVGcGxmOWtYNVJQUXR4c3RFdDEzOENvOWZ1dkpqLUJCeUctVUZDSTFUMUhPR2ZPMUQtUVdFOV90bEozUzZnaUhhWjdlcTdSQVUzMFpPR0tGZmxpZnAtVExR?oc=5) | intangible-assets | 에브리뉴스 EveryNews |
| 🔵회계이슈 | 게임 | 카카오게임즈 | [“영업손실 263억 카카오게임즈, 라이온하트 1.1조 영업권 손상차손 ‘시한](https://news.google.com/rss/articles/CBMib0FVX3lxTFBDeGEzSXN0UXlWUzgtdGVYYUVidm9wa3BScl9UeHo3Nk1OZHVVRVVFak5sb2hGRU9LNnhyZXZaMWlYZGZVZTA4ak5zd0ZYOE1XdmFZcXAzRVN4Ym5mTkVQN1dyRmN2M1hESUNJZFVCWQ?oc=5) | intangible-assets | 뉴스퀘스트 |
| 🔵회계이슈 | 게임 | 카카오게임즈 | [카카오게임즈, 보라 발행사 팔고도 371억원 계약부채 남아 - 디지털애셋](https://news.google.com/rss/articles/CBMickFVX3lxTE9Td2xPTWx3M3VWdGduRmIwZHlvN2tyMnBBVDB0bmJOS1Ztb0hFa1BLNFBhV1hOUTFHdklhaXk3TU1seU9fYUhxSXlhejNKWmN4YmgwSXU5cnROakl2MDVnNUt6bTVNbzZldVZFQW9sRnpjQQ?oc=5) | ifrs15-revenue | 디지털애셋 |
| 🔵회계이슈 | 게임 | 컴투스 | [[기업 코인 딥다이브] 컴투스홀딩스, CONX 가격하락에 손상차손 인식 - ](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBJUDJlY0tGeHg0S1BwdFVnTXk1eUpDd1lTR05hNWJTX0liQjhWQ3hRTUE1TFgyc0x4cXZJX2RNalFSTjNxTE5VcTdtcm0zcnFtS3pKeGVNYnQwd2FHNTlRSmJzNnNVdGpX0gFsQVVfeXFMT2FtUmdWcENIOVozMk9UM3l6RllyNFVGa2VRRXBBdHNOS3ZObnBpZDAxQVkxMEpVbkdlMjQwNGFTUWM5N3Q4cWxjcHc1bnNqYm1BYVVBUWhfSkxzOXM0X0JEaTFyTVZ0MGVMRHFQ?oc=5) | intangible-assets | 블로터 |
| 🔵회계이슈 | 게임 | 위메이드 | [위메이드, '미르' 중국 라이선스 매출에 3분기 흑자 전환…신작 20여종 준](https://news.google.com/rss/articles/CBMibEFVX3lxTE1kSWJ0emNMWDFWeWVXd0prRG1Cc0QyZUFnblIyS0JVd0RTS1hObVNucks0ZFJtNldfVF82cEcwc3ByVGZncVd4Vk1mcHRoa21rcGxKcmxDWlNxYnFUVG9ldWMweG0xT1FhSTBYQg?oc=5) | intangible-assets | 워크투데이 |
| 🔵회계이슈 | 게임 | 네오위즈 | [네오위즈, 스웨덴 게임사의 신작 판권 확보 - 디일렉](https://news.google.com/rss/articles/CBMiZkFVX3lxTE5JRkpEbFJnOHlPM1JTVUpuZC1xY2ZIX3NGZ29adkZZQU5fbnlTQUw3aVZ6SVRsOTQ0T2pfT1dmTWVXNlRiMV92aFJmOUIyMmk5LUszVFRoeXQ4dzdsRzZLbWZYWWxCUQ?oc=5) | intangible-assets | 디일렉 |
| 🔵회계이슈 | 엔터 | 디어유 | [SM, 디어유 가치 높게 잡고도 '손실 문턱'…3078억 영업권 부담 - 딜](https://news.google.com/rss/articles/CBMiT0FVX3lxTE1ZTjZVajJKNzNTVGtpQXRMZ0xneVhqbnZLLU4yaWJ2SWRmclV5RkxxOGxrdEF0b1J1TGJTanBERE5WS3RpcUNlYnhfNDJTNzg?oc=5) | intangible-assets | 딜사이트 |
| 🔵회계이슈 | 엔터 | 디어유 | [SM, 디어유 가치 높게 잡고도 '손실 문턱'…3078억 영업권 부담 - 블](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9BX2t5VFlOTTdVUDFtYzJ1UWtuRkY5XzlBNjRtdHM2bTlIZF94OGVUOHRpWTBIRlREaW1QY0d0c3JhSklhV2ZXWkh1X25NZFdiSm1oNldXbWZSdw?oc=5) | intangible-assets | 블로그 |
| 🔵회계이슈 | 엔터 | 드림어스컴퍼니 | [음원 발매부터 해외 무대까지 한 창구에서…드림어스컴퍼니 ‘음악 비즈니스 36](https://news.google.com/rss/articles/CBMibEFVX3lxTE9DYlU1Rno4SDlHb19MLW9DdUhLY09uSjZtX2Q2Z2Z5NktJZlJGVnlEUERraWcxU3RzRkxQNlZxMmZudnRMTFFtY1o4cWI2STE5OW5lTFcybDNjbmt2UDNrNDVJdVZPWncyT2Nadw?oc=5) | intangible-assets | 뉴스탭 |
| 🔵회계이슈 | 엔터 | 드림어스컴퍼니 | [드림어스, 케이팝 해외 판로 확대…애플뮤직·유튜브 음원 공급사 인수 - 뉴시](https://news.google.com/rss/articles/CBMiYEFVX3lxTE9ZcmFxVjhLX1djSWY0Zm5SamFDN0gwZWFJaXJtYzRJOUFSSkl1RW5PVUwxcm1lMzlnM3pOV0RmYko2dTFNUVlwcFR6a1FfaVFDdmRLYU1yUldjYk5XNFl2LdIBeEFVX3lxTE82YTJFR1RyQkVNMzFEWE4zelI2TWVzXzktNXdoazQ4QnVmNk9OWFE0NXdid25sNnVhWHplS2pfeDB4Sy12dGwxVllnbXN4aHRxdU9sRTlQQjg0Y0dNTURYVjNDTzdwcHg3OGJqTDYzTDNDRXhxN3BCdg?oc=5) | intangible-assets | 뉴시스 |
| 🔵회계이슈 | 엔터 | 드림어스컴퍼니 | [아티스트 음원 발매부터 해외 진출까지…드림어스컴퍼니, 맞춤형 지원 나선다 -](https://news.google.com/rss/articles/CBMiWkFVX3lxTE8wSzRtMzFQVDFzbFNYdDVWOHk3Wmk1MGYtUHpTUGp6U3Byc3A1clFXZjhGS25iaDBER3ZETTM1UWtCSDJta29fci1UNXZ3VGVRM1FBYkdEeTlhQQ?oc=5) | intangible-assets | 파이낸셜뉴스 |
| 🔵회계이슈 | 엔터 | 드림어스컴퍼니 | [드림어스컴퍼니, 음원 유통 넘어 아티스트 성장 지원 - 이데일리](https://news.google.com/rss/articles/CBMia0FVX3lxTE9PQ2dBdXk0cjlxVER1dy01UURBNGxYX2ltTzd6VzQwdGllZmRvTnhiRnc0WjR0a0pIMnVmdENQTG1NNk81VzRYbjhtV1FMR1ZLalpKT01WeXRHUTlfZzBMOHZ1cUl3UlBsdnVV?oc=5) | intangible-assets | 이데일리 |
| 🔵회계이슈 | 엔터 | 드림어스컴퍼니 | [드림어스컴퍼니, 음원 유통부터 공연까지 한 창구로 - 아시아경제](https://news.google.com/rss/articles/CBMiYEFVX3lxTE9SVTlmZmttU1VHa29sRU9aazc4Sk0xQ185QkhHZTZXQmVtTFNxZ0tNbmUydHU3QTFldUowQ2JSd1AycG9uZ3hsMDQ1Z1BjeDhCczhSZnJQTmRlWG1QU055Zg?oc=5) | intangible-assets | 아시아경제 |
| 🔵회계이슈 | 엔터 | 큐브엔터 | [[더벨]큐브엔터 소연, 국내 주요 음원차트 동시 1위 - 머니투데이](https://news.google.com/rss/articles/CBMiaEFVX3lxTE1YUkozVWZZTTZIV3FhZ3N2WG51cTVKeEh3QUZETkpwZDkxTmlzRkZmUW55MjlpQlZRZDA0TElNcS1lN0VKdDFjNllqblUtc1hrcElwMWtRMGxoYWZTTHE2T1lXTUE0LUVy0gFuQVVfeXFMTm85WXQ0VG9sYzZINUt2SUFDMkxPSlFNQWltRzZmZmRzdkRFamtSMHA3WkE4WkJYZ2JNVThsRlFQaVdkcGVtYXFFeV9LVHpEQm9OdlZFVnBsY0c4U0xjN3JCMlBwNDVseDhRT3F5WXc?oc=5) | intangible-assets | 머니투데이 |
| 🔵회계이슈 | 미디어 | 스튜디오드래곤 | [[스튜디오드래곤] 스튜디오드래곤, 넷플릭스 계약 조건 개선…중국 판권 판매까](https://news.google.com/rss/articles/CBMiiAFBVV95cUxNUVk3bWREZGpCWFdjazVwX2pvbWtNbHpzTG9UcDVqMXVnQUlLc1ZTeGV6TG03LVZ3M0RfeFVLdGIzM0RYOFhsV3JUT0RTSHh4eFpPTkRybEtORGdzWWxibDYxUWVxV01pdVp1NkY4dXVKdHhqNHpSLXREcVhCQVU2Sm9WcUNGQUxF?oc=5) | intangible-assets | 네이버 프리미엄콘텐츠 |
| 🔵회계이슈 | IT | 카카오 | [고정희 카카오엔터 대표, 흑자전환 '착시'에 M&A 영업권 93% 손상 - ](https://news.google.com/rss/articles/CBMiZ0FVX3lxTE41MmN1MVJXRzA2S3JNNHVMZmQyZWJGQ0hvT1RaTTVPZ3NYMGhFaTdza1Rxc3VJZjhzOHg0UVpXX0VuemNDVzZCS3AxVndIY2diVTB2eFNTdS1PNWRTUkFyUjNaTzRtY1XSAWtBVV95cUxNZDc0cjhJTFgyOGxiREJWWGZaOXI4OFNwb2lXeTlMZi13cjhhZC1fd1JBaTNranJHTzRNYnVJWXYtTEFHaVNUcEpYV29wMElsejg4b2EyUEhiZnZLSXdQd3NxbTNrbWxPbWZpZw?oc=5) | intangible-assets | CEO저널 |
| 🔵회계이슈 | IT | 카페24 | [카페24 "올해 거래액 10억원 이상 쇼핑몰 수 전년보다 11% 늘어" - ](https://news.google.com/rss/articles/CBMiVkFVX3lxTE5XYTVKdGtGNVBPRE5ZNnRaZTBMOWFoem5jY2dPLVd4aXVTOWhuQkI4TGtvY2swS29DNFFfNmRUTENLVU5OWWNmUkhpSEI1aVUwRFkxMWZR?oc=5) | platform-cases | 지디넷코리아 |
| 🔵회계이슈 | IT | 이스트소프트 | [[2026 국감] 이준석 "공공기관, 알집 왜 사나"…75억 구매·라이선스 ](https://news.google.com/rss/articles/CBMibkFVX3lxTE5nR1VKZUZ2OGZmMnBtZ210MTEtVGFGRGhyVjhZcVM2NzNHejBhdkZUX2ZnUlNlWDNTdG1yM3BOX3g3NXBfTktsV00wbncya3lnODgwWlBiajFtSlZ2WnZYaWIwSV91N3BCYjJwUURn?oc=5) | intangible-assets | 팝콘뉴스 |
| 🔵회계이슈 | IT | 쿠팡 | [쿠팡풀필먼트서비스, 리스부채 1.7조원..3084억 상환에도 7629억 증가](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9WYjhtT0xRcFBBT0tiQUVFMUdSQjhOMWJsWFRmQ19vMExodnFjZnNxWFk5dWdEaTIzN01vTHJUS1JQcWZVVkN1M0hkdmZSdUhfOHc?oc=5) | ifrs16-lease | 한국정경신문 |
| 🔵회계이슈 | IT | 무신사 | [무신사 엠프티, 아시아 신진 디자이너 브랜드 거래액 33% 증가 - 연합뉴스](https://news.google.com/rss/articles/CBMiW0FVX3lxTE93eHZmOVNZZkFBX3FlYjJFSThxN2VlekJWNWJmTmVsOGJ2dXFxNXEwX0Z2NzJ0MEJBZDNnQmppalpDZWZfcnM0NTF6QkJfYU1GLVZfazJDZFR4Y3PSAWBBVV95cUxPZGprZnJTUGU5YUZMeXk0VFNNbXpaV2E4TU9uRGozTFBKaVlGcDFEMDZYeWh5ZmRqdDgzRVN0NHJvSmNZM3lteXdUZkx5ZWtjem02REFtQ0VVMEt1VzNiWFI?oc=5) | platform-cases | 연합뉴스 |
| 일반 | 게임 | 넷마블 | [넷마블 마블 퓨처파이트, '어벤져스: 둠스데이 파트1' 업데이트 - 지디넷코](https://news.google.com/rss/articles/CBMiVkFVX3lxTFB3TkpTb0hFU3RBbUNYSkwxblpXdEVrR3duLWx3NFBWTHo3akxXQlpVYlJoZElhVG1LVjdQSlJWNi11anFVV05INE01TjQ2NUR3RHBGbHln?oc=5) | - | 지디넷코리아 |
| 일반 | 게임 | 넷마블 | [넷마블 김병록 “세나 리버스, 장수 게임으로 키운다” - IT조선](https://news.google.com/rss/articles/CBMicEFVX3lxTE9HYl93dTNybE1ORzg0U3lmSlBaMWJTN0VsazBDU3ViVnpGWlAyOUlDbk1pRTR1eFA2Zm82ZXlIbzRQUTJkOHBCbC1nNmU0Y0hFRTVoYjB3V3J5M2FWcnFVbm92T3NYckllRERJWFJYZmfSAXRBVV95cUxNY3VmczB6V19hYnFVOXEyNE52TkFRMXhOVXlvYUFVNXNTeHF0dk1YVjNDYkUteHJ2OEdFRjVIeXFkZGxlcjByS3Y5VlJUeVI5NlZVcmZqUkZkSGFjUE9ZZUJSbFlQQnNUSWY4NU1MaWkzRU5jTw?oc=5) | - | IT조선 |
| 일반 | 게임 | 넷마블 | [넷마블, 하나은행과 제휴…나라사랑카드 결제액 100% 캐시백 - 뉴스핌](https://news.google.com/rss/articles/CBMiXEFVX3lxTFBUZWdjeHFRdXJDMzB1X1ExU1A5ckUyUmh4cl9vXzRidDgxWXA4UjNRcGpCVmJjTExLQVFKTEE5MmRsZXJBeE5IeHNCd3ZDYTZaZzVoTmQ1S1hfMVFT?oc=5) | - | 뉴스핌 |
| 일반 | 게임 | 넷마블 | [넷마블 '마블 퓨처파이트', 어벤져스: 둠스데이 콘텐츠 추가 - 뉴시스](https://news.google.com/rss/articles/CBMieEFVX3lxTFBYR2lvdE1Qa1Q4YWFhdlFHRmpBOUdRTGEtT3FqODU1QkNHWnhWS3J6bTc1U3prMl9TNWpwcDdaNEI3cEstbDlDQUppSmY3ZG5xcHBYSzczaEZwanF6RmlIU0I0elRrVjVSMWdSXzFZQjAyY0gteFJ4S9IBeEFVX3lxTFBYR2lvdE1Qa1Q4YWFhdlFHRmpBOUdRTGEtT3FqODU1QkNHWnhWS3J6bTc1U3prMl9TNWpwcDdaNEI3cEstbDlDQUppSmY3ZG5xcHBYSzczaEZwanF6RmlIU0I0elRrVjVSMWdSXzFZQjAyY0gteFJ4Sw?oc=5) | - | 뉴시스 |
| 일반 | 게임 | 넷마블 | [넷마블, 게임 13종서 크리스마스 이벤트…특별 던전·보상 마련 - 국제뉴스](https://news.google.com/rss/articles/CBMibkFVX3lxTE02eUhZdzVQRjV6bFhtSVZSTmFuSkt3eVd1NkJ6aEliUXRFdFlVR2pkYUdyOHdCU0VNdGoySU5vNmlBYmJ4NmhzVC05MXJBSmVNbGxuN1R1bDY3aGxPZ2dOQnFHaElyc3JtYTZQdXZR?oc=5) | - | 국제뉴스 |
| 일반 | 게임 | 엔씨소프트 | [NC블로그 - NC](https://news.google.com/rss/articles/CBMilwJBVV95cUxOSXlad1lUSGdHU1RNcS1LZVRlYndrR2NTMXhTMElPclB3NzJCOVlGWXlZNEx6aGZIbGI1YkFzb0NRclhpZTdaSXN1Q0l3Y05EeE5ab3dSMGV3X191aDhkaXF0VXpqYmVscjZaaHlEb2ExUDJOYVo4QjNzQUNiaFFzdm1wTllXdkh3b1hVSzlfNTlRR1VieVA5X0N2V2tnbF9mb1hycU9VZmNaU0hPSkJON0R2MWhzMVdMMTJtX3U1X2tXTGVFSzNTcXF2c0NiVEppclNYSjcxbmtBZS1kY1ZqNG82eGNobUJhdk9mUWE5Z2ladzJCWUlTeFRRMElyN25lenVrVWNONEtMbi1CNGpzZzZ1OEJyakE?oc=5) | - | NC |
| 일반 | 게임 | 엔씨소프트 | [IBK證 “엔씨소프트, 리워드 플랫폼 ‘스크램블리’ 인수로 캐주얼 사업 확장](https://news.google.com/rss/articles/CBMiiAFBVV95cUxPd1RvR25WbW53a2EzRVpJeW5ZdG41S0k2NHFYTlFnZF8yLVVNVVgwRDBLeTNma25reHFST3RqYXlMVkg1OFdfOHotb3hUWGVQT2hFRHVVYjFnTmVEVzdBREpsaEtSVThSa2NUNHVFaUlQOFBfNGlLQmpzRmRSb2V3UmdSR29Vbkhm0gGcAUFVX3lxTE5PWFZ6WEVHTjhGb3JuTUlPT1VoRTczeThXRjZBT25kZU81M0puSExvSjZmbUtNV1hYRmRNTlJ2MnVRcTV0cFV5QzdqVTg4ZlN3SFdYRmhOa0RoSUxqaE9mU1pIVVpfN1NQRnNvcm9zc0R4MlQyTnNRVkxqendFcE1nNEpLUzlyczJJbkV4TXFacW15SWwyeW90bktjUA?oc=5) | - | Chosunbiz |
| 일반 | 게임 | 엔씨소프트 | [“CBT 만족도 93%”...엔씨소프트 ‘아스오라’, AGF 2026 현장 ](https://news.google.com/rss/articles/CBMibkFVX3lxTFBWallYdFpvMkxnb2UtRWVfOXg4ZC00UWpkM0pnR2NNa3A5QVhOYldLb0w4QVhDYTZTRkJJZWtYWWdzRjE0QWFyckstN0RlbUtYdjVPeWU2dFQ1VTctNERQRHFqYXRTbU1NNTc2RnF3?oc=5) | - | 알파경제 |
| 일반 | 게임 | 엔씨소프트 | [2027년 무료로 푼다…엔씨소프트 '리니지2 오리진' 장비 C등급까지 - 한](https://news.google.com/rss/articles/CBMia0FVX3lxTFBPWUpicU9XNnRtUFlWWnJrRVlGQXJaeHFEVHBfdjMtV2ZfMk5TQ3doaDV0YmVvX0N2OEtMblBKOFA2UVdScTNzbENvbWlXRUF3cXVLY0JHejVkcE5UT25MLXBnLUQyUXF0eS1V?oc=5) | - | 한국신용신문 |
| 일반 | 게임 | 엔씨소프트 | [엔씨소프트 '리니지M', 12월 성장 시스템 전면 개편으로 장기 흥행 굳히기](https://news.google.com/rss/articles/CBMibEFVX3lxTE1KaWRGcTBaZGNUdVF5WFZ1emZNUHpDWWRtOHJZSEo5Yi16ZHB5azN3cjRmX0s2Ym1OWHlmODdBZ0pWa0JTM2hjWVNkUnh4dEdoS1F0WUQ5b216dm5VZTJocUo3VmZMTVJLTVhYNQ?oc=5) | - | 굿모닝경제 |
| 일반 | 게임 | 크래프톤 | [‘배그’ 창시자 스튜디오 파산… 크래프톤 투자금 회수 ‘불투명’ - IT조선](https://news.google.com/rss/articles/CBMicEFVX3lxTFBic1NydlBpbzlKWmIydTk0RXR2MC1JZVRPZW92a25ndVVwaGJXaU5ON1Y4RF9vdG5qVUEzQ01pVktmMk9SRENyZHhYRzFIbHRXbnhlUndSVG83Q2R4eFRYNVg3dGtucDVmNmRkaGI1Q2_SAXRBVV95cUxOQndWemJPMDZ1cnp2alFmVVE1QS1idFF2cld1a1hUNERLaGpOeWx0eFJXWkJ2Z0dvVnlrdzRESFYySnhGR29VSVVMSFI4Q1FCV3lrRUVVT1drYmhLVkhyTDREdmNuTUVkekUtVVZnSlY4WS1RZA?oc=5) | - | IT조선 |
| 일반 | 게임 | 크래프톤 | [“3만여 편 중 단 0.36%에 이름 올렸다”…크래프톤, 세계적 AI 학회 ](https://news.google.com/rss/articles/CBMiaEFVX3lxTE5oS3NnSnQ4aEJrX1N0TWVDS2l2Vl9adEZRSDNncEg4ZjM1UzhBa0lza2NkcGxCcTJxUWRhWEZZNkZRNVUxZ1N4NmZaTm5OV3N6STdTZ0pQb0JFQ0lXSUVjNVA2aGNzNkps0gFsQVVfeXFMT0ItTldZNlFiMDNWN3hVRkppU2pKekE0OWx5dHVNYUJjbTRNQlQ3SEVxTFdZWE85Z1BOSE5uNUJoRnhZZnE0SGxwbV9ON0ZVeGpzVGlPU0FyaG5uQWVYMDMycUxyaWMyY3E2NkZM?oc=5) | - | 더게이트 |
| 일반 | 게임 | 크래프톤 | [[단독]크래프톤 산하 게임 허들 심사 '찬바람'..."탈락하면 5인 이하 신](https://news.google.com/rss/articles/CBMiX0FVX3lxTE81eWp1YnlvZ0dRQnNjQkNXZURfeXVKenFpaHdiVWZoZEdjSl9hSWRTWmo5Qkw5QU10QUlFSWFwaHlaYkFWNVZ4bm9YSnFjYlZRWEszOXgtaTJLZVZUWWtN?oc=5) | - | MTN 머니투데이방송 |
| 일반 | 게임 | 크래프톤 | [크래프톤도 AI 데이터센터 사업 시동…'수익성 모호·이해도 부족' 회의론 -](https://news.google.com/rss/articles/CBMigwFBVV95cUxPMmE1SWttZ3UyeW1sYms1TDN5TEprTTV2YVF0S1lKQnM0LVRERnhfV2cyS19lcnBUMjkzZ2VWa1l1cUlJOWg5TktDV1RVTW9DYlozYjJvdlMtVDl5eHZMbVBMamtWU0RmT252R1pxMXR2SHVfdW1QRDJwSUNxOFo0SlEwOA?oc=5) | - | 인베스트조선 |
| 일반 | 게임 | 크래프톤 | [크래프톤, 데이터센터·GPU 확보에 5천억 투자…AI전환 속도(종합) - 연](https://news.google.com/rss/articles/CBMiW0FVX3lxTE80M1JfR19LUHZIZDZobkxYYS1LaGRVR1ZQQTZpekdseDMwcmQ2OWRUWThDcklpMnB4RldVc3h0cWNuVUx2YXRqQXE1UV9KTmV5dXEydWFyV0dSclXSAWBBVV95cUxPRHhjTDZQQWlTQlpoaXE2Und4emQtREZkWmNwT1pwNnlDeGhRbF9LMFpwcmFRYk5JVE84VTZITjctU3o2YzdUSjV2VmppQnZQdkh4M0J3QVdDT0xQTVpsdUk?oc=5) | - | 연합뉴스 |
| 일반 | 게임 | 펄어비스 | [조용현 개발 PD "펄어비스, '도깨비' 외 신작 3~4종 개발 중" - 아](https://news.google.com/rss/articles/CBMiS0FVX3lxTE9ONkp6cXQwbGZoV2xnX3ZPZ2pEQXN0VE01Vy04bzNFNTdkVDhIcTh0b2ViYnUzVXl2SzBSdDhMU0djRlJ0bVRMQWRUZw?oc=5) | - | 아이뉴스24 |
| 일반 | 게임 | 펄어비스 | [펄어비스 '도깨비', 5년만에 깨어났다...오는 16일 정식 게임 플레이 영](https://news.google.com/rss/articles/CBMiZkFVX3lxTE9lbHctaTJSRHgwcUgwdFBFbUM3ZFVtNHZzbFZXYnJOUy1la2NUdGVfaVNEdmNpZ2k2S3lPUkJ5ZHhEUGJ0ODFmTFZJUlhyTWtjT1YxMEQ0YkZCd1dFc0pJVVRyaFVOZ9IBakFVX3lxTE12eG5jQi1tREY4Nl9oMXYzZl9tMlpZUWd3UXNtdHZLT0lTVmRBZG1HOUdkSk1kdzBKWmZrc29GdkFkRkc3bXpySXpnQ1c1VFBobm9NTjBFWk05clpkVVNHTGgzZHBtQUNMUnc?oc=5) | - | 테크M |
| 일반 | 게임 | 펄어비스 | [[특징주] 펄어비스, 5년 기다린 ‘도깨비’ 공개했지만…주가 12%대 하락 ](https://news.google.com/rss/articles/CBMiiAFBVV95cUxOcC1fOVNuTS1GYXdLLWFlWWNfaEFjSW1PR1ZTMFBTVnlxcFp0cnhqamRRdzgxdHd6QWJjc2sxblhqdk9DdUZLcEVfdml5OFI0UzFPVU01Q1JZaW9xVVM2N00yR01LNVBVdkR1LU4weVlUNDZjTC1fSWo3VG1IRFZPTW5uRVBuWjFW0gGcAUFVX3lxTFBnRnc4QUdpZ0hFc2hfdDhTcjNIUGI2M1N4TlZrc1RHUy1jQ3lwaTBTWk5JOEo3ZTZMekF3VDVSVXVob2JEVjBpYTByNUlqblN4RWNpRjNfcWh4aEVxbGhhTWRUYlBOeHAxVGxhUlk3TW5sS2kzaV9oUk1JZWVhb1F1UFctS3FYMVlBTzVyc183aU1PX2Npc0E1dXZhNg?oc=5) | - | Chosunbiz |
| 일반 | 게임 | 펄어비스 | [펄어비스, 신작 ‘도깨비’ 12월 16일 신규 게임플레이 영상 공개 - 펄어](https://news.google.com/rss/articles/CBMiZEFVX3lxTE1zazY1S3A2dVp6WXZsbE5tdi1RRUVqN194RVlBcGNFTW5pVlBIaEt3UEI2cWpjYXFDMHVKeFBhaHBlcnNick5tVVlicG55WE9LSmFQVXIxXzZkTHZxaHBjb2E3LUs?oc=5) | - | 펄어비스 공식 홈페이지 |
| 일반 | 게임 | 펄어비스 | [펄어비스 '붉은사막', 2026년 외신 최다 언급 K-게임 선정 - 전자신문](https://news.google.com/rss/articles/CBMiTkFVX3lxTE5DYzBBeExDVlFjQURQbmdVMEYxZHh5Rzl4MElvM2tYZl9lS2I0NkpVdFVlV1hSckM0MWZKRXRuUG9uSjJSTmdMT2dGd1F5dw?oc=5) | - | 전자신문 |

### 🏢 회계법인 산업 리포트
**최근 수집된 발간물**

| 법인 | 리포트 |
|---|---|
| EY한영 | [통신사는 어떻게 B2B 성장 전망을 재정의 할 수 있을까요?](https://www.ey.com/ko_kr/insights/telecommunications/reimagining-industry-futures-study-2026) |
| EY한영 | [AI 에이전트는 회계감사의 미래를 어떻게 바꾸고 있을까요?​](https://www.ey.com/ko_kr/insights/digital-audit/how-ai-agents-are-transforming-the-future-of-audit) |

**TMT 인사이트 허브** (상시 링크)

| 법인 | 페이지 |
|---|---|
| 삼일PwC | [IT·플랫폼 산업 (Software·AI·E-commerce)](https://www.pwc.com/kr/ko/industry/it-platform.html) |
| 삼일PwC | [Industry Focus (산업별 보고서)](https://www.pwc.com/kr/ko/insights/industry-focus.html) |
| 삼정KPMG | [경제연구원 이슈모니터 (콘텐츠·미디어·게임)](https://kpmg.com/kr/ko/insights/eri.html) |
| 딜로이트 | [첨단기술·미디어·통신(TMT) 부문](https://www.deloitte.com/kr/ko/Industries/tmt.html) |
| 딜로이트 | [통신·미디어·엔터테인먼트 산업](https://www.deloitte.com/kr/ko/Industries/telecom-media-entertainment.html) |
| EY한영 | [EY Korea Insights](https://www.ey.com/ko_kr/insights) |

<!--RADAR:END-->

---
_본 리포지토리는 학습·포트폴리오 목적의 공개 정보 정리이며, 투자 자문이나 감사 의견이 아닙니다._
