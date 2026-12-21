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
_최종 갱신: 2026-12-21 10:58 KST_

**수집 현황** — DART 공시 165 · 뉴스 350 · 회계법인 리포트 2

### 📄 DART 공시 (회계 이슈 필터)
_종류별: 실적 73 · 📘정기 54 · 🔴정정 23 · 🟡주요사항 15_

| 종류 | 업종 | 기업 | 일자 | 공시 |
|---|---|---|---|---|
| 🔴정정 | IT | 비바리퍼블리카 | 20261218 | [[기재정정]특수관계인에대한출자](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261218000487) |
| 🔴정정 | 게임 | 네오위즈 | 20261217 | [[첨부정정]주요사항보고서(회사합병결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261217000591) |
| 🔴정정 | 게임 | 더블유게임즈 | 20261211 | [[기재정정]주요사항보고서(타법인주식및출자증권양수결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261211000532) |
| 🔴정정 | IT | 카카오 | 20261208 | [[기재정정]주요사항보고서(회사분할결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261208000151) |
| 🔴정정 | IT | 카카오 | 20261208 | [[기재정정]주요사항보고서(회사합병결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261208000125) |
| 🔴정정 | 게임 | 넷마블 | 20261207 | [[기재정정]타법인주식및출자증권취득결정](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261207800681) |
| 🔴정정 | IT | 다우기술 | 20261203 | [[기재정정]증권신고서(채무증권)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261203000378) |
| 🔴정정 | 엔터 | 하이브 | 20261125 | [[기재정정]유상증자결정(종속회사의주요경영사항)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261125800487) |
| 🔴정정 | 엔터 | 하이브 | 20261124 | [[기재정정]타법인주식및출자증권취득결정](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261124801000) |
| 🔴정정 | 엔터 | 하이브 | 20261124 | [[기재정정]타법인주식및출자증권처분결정](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261124800768) |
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
_구분: 🔴회계신호 14 · 🔵회계이슈 21 · 일반 315_

| 구분 | 업종 | 기업 | 기사 | 회계토픽 | 출처 |
|---|---|---|---|---|---|
| 🔴회계신호 | 게임 | 스마일게이트 | [스마일게이트 'IPO 소송' 2심 돌입…CB 회계처리 공방 - 블로터](https://news.google.com/rss/articles/CBMiaEFVX3lxTE8wR2FkT0VGYmlIWVgxQW1tYW5xQTBFd0ZXMFRsekU5Q0lPRDdLcjF0bVBDd1pITTBxNmllQUtjRmlqVEcyV005d3BKNzl1cDZiVHFSd0U4YmpPazkwNXoxRzQ0Y2F6a3gx0gFsQVVfeXFMTWtiQnFpS1ZBOHVuSWV5amI3VWRFaWdTbUZ4eU1lMWFNVXhFblI1c2U2TkFOV2dWcE5rS0VIQllrc2N1SFRPWjl2eDdOa2hvamhUeWtaVG1vTGw2b2phUWowZndzMXNTNmVBOVFU?oc=5) | - | 블로터 |
| 🔴회계신호 | 게임 | 스마일게이트 | [미래에셋증권·스마일게이트 IPO 소송 2심…‘계약 취지’ vs ‘회계기준’ ](https://news.google.com/rss/articles/CBMia0FVX3lxTE9kVTFRajhxMHdYZ3kwMkczZ3lQa3gxWXlMN0JySnZHbXM1dFlNZVNCN2tyQlRmU1VDdUNhNFA1VjBSYk9zWkhRQmpKNnRmQ0dmdmRRXzY5TUZKNFU1ZnF5TEJHMmw3QlctWHBR?oc=5) | - | 더리브스 |
| 🔴회계신호 | 게임 | 스마일게이트 | [구스헤드 보험 분기 재무제표 지연과 회계 문제 공개 - 머니터링](https://news.google.com/rss/articles/CBMiTkFVX3lxTFBCbzJnQmpYZEJ1Vmt5VlpNb2NrOTlndnNaX2VwMjM4bklLNS1xZHp2c1N1bDhsbkxFYkQ0aC1Yc19KU2VoU0puMnF0N1FmUQ?oc=5) | - | 머니터링 |
| 🔴회계신호 | 게임 | 컴투스 | [[재무제표 이야기] 컴투스 명암 엇갈린 10년...미래는 - 생생비즈플러스](https://news.google.com/rss/articles/CBMibEFVX3lxTFBLLTQzb1pZam9pTm5QTXhNc0trU1dDZ25RMnFHQzNqT205STRTbTZ2dDl5TG4zTnhLTy1zczNIcUIwcGtNRm9iUUdNN1YzOXNiTTllXzdFaGRPbndkQkxhb0ZoWjdiMFhBbHloeQ?oc=5) | - | 생생비즈플러스 |
| 🔴회계신호 | 엔터 | 하이브 | [하이브(이재상·352820) 기말 현금 5,349.1억 vs 집계 CB 4,](https://news.google.com/rss/articles/CBMiYEFVX3lxTE1yZUZNaDVIZ1JIaWh3Ml9BcVJaemxEb2I5NGtKR2JjTG5NWFBTZXhBOGcySkRTanFLcUc1UF93d1BwaFFaZG1wT1hCWEU0NnpSME9ORVJNVEdKVGZyUG1QUQ?oc=5) | - | 데일리연합 |
| 🔴회계신호 | 엔터 | 하이브 | [의견거절·재무제표 재작성…'암살자(들)' 제작사 하이브미디어코프 회계관리 도](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1Tc1FHRU5CMFp6LUlBcUJkd0FtU195bV9fRGQ2R0NDMjMxWDJ4UW9OTXVRcFRHMzdhSWdiaEVIRkl5WmY5czB3RkJpb0tFdkJHUm5FekFsMzVUdw?oc=5) | - | 블로그 |
| 🔴회계신호 | IT | 네이버 | [제일엠앤에스, 2024년 감사의견 '적정' 정정…상폐 변수 완화 - 블로그](https://news.google.com/rss/articles/CBMif0FVX3lxTE9Mc3FoeTNvMEZLanBpTXBadjBjaS1SSXRwNk91S3BiVk1rSmJ6ZjlSQnBwX3c2OEEzeDktdUVmQW5GN0pBODlYcXprTGxhUE54UnVxTmh1ME1OUWJINW1wX1B3SHp5VUFSUFNndDh1ZERLLWlMeGxqcUNsQU1GUk0?oc=5) | - | 블로그 |
| 🔴회계신호 | IT | 두나무 | [올해 두나무 흑자·빗썸 적자…"배경엔 회계기준 차이" - 연합뉴스](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1rOWZja2JQMExkMFlCd0diYU4temNSR2JZTllYSlZTLVYyUTdBOERMQmFXeDNEdnA5SnRWQmw1YmlfXzRsdF9ndlpSOVJPbDlrNE5MczY3ejdpZmPSAWBBVV95cUxPb3ZnTksxNlMyY1FVYzE1a3h0c3ZFRFFQUzZxek16V3RubV95TmRyN1ZrYi1GejlteFphOExpeGdHVFU5TUdmRFA3Q24yR3k0b1FJSmN3cWQzT2FTOG1uUFo?oc=5) | - | 연합뉴스 |
| 🔴회계신호 | IT | 두나무 | [두나무·빗썸 실적 '희비'…가상자산 평가손실 '회계기준'이 좌우해 - 인더스](https://news.google.com/rss/articles/CBMickFVX3lxTFBfTndtNzZCY2tiYk1BWjdCX1EzSnN0ZkVrX1F5WF9oQVVlcE5QOHVQU19QQVNIZkE0T0k0T2RUM3lfREhHY0VLYk9qbnF3T1FRVl9lMVdJRnBsazltSWlyaUYtcEJVZU80Y0lBenFYZ25UQQ?oc=5) | - | 인더스트리뉴스 |
| 🔴회계신호 | IT | 두나무 | [양대 거래소 두나무 흑자·빗썸 적자…회계기준 차이가 갈랐다 - 서울경제TV](https://news.google.com/rss/articles/CBMiZEFVX3lxTE14YzJVYUVpOU4zZXNOa1pUSVNaWDNLcGhHdUpDOXN4cjlhS2dsUVBQQW5qaDJhS2VOcTJEbWxuelhHaExKVEt6UHVjNjJtSFRRTFF0b2wydm9GUVYxY1lCOTI4bkc?oc=5) | - | 서울경제TV |
| 🔴회계신호 | IT | 다우기술 | [‘몸값 6000억원?’…중앙일보 진짜 가격표는 [재무제표 AI 독해] - 한](https://news.google.com/rss/articles/CBMibEFVX3lxTE1MbUtmTVBIS3ptTXgzUzNIRHZ2eXc3NnUzSXVlSEhxU0ZOcVI1VTZ1MENuVUFCNTFmMlJaMXE0SHlaSGU1WVVhZnk4S3dFWWwtRWx1aGY3cml2VDlyQVowVXdORnhJWlZwTERtRA?oc=5) | - | 한경매거진 |
| 🔴회계신호 | IT | 무신사 | [[재무제표 이야기] 무신사, 재무제표는 더없이 훌륭한데...문제는 오너리스크](https://news.google.com/rss/articles/CBMibEFVX3lxTE1jV2NfN21Kc29OVUJ6bk92V01SLS1HaDV1SlFkeUlfOFpqMU8taHFXQUJVT1JYNjBkWVpRenpqMzZwUnZ2OExBbTdaTVRrNm5ZWHhwa2pHZTBwM0xnNnc1c2paZTJjY29XdWR1UA?oc=5) | - | 생생비즈플러스 |
| 🔴회계신호 | IT | 컬리 | [컬리·풀무원 재무제표…좋은 숫자만 믿으면 생기는 일 - 자본시장뉴스](https://news.google.com/rss/articles/CBMiZ0FVX3lxTE96S0pOeklqUjhkWngyNlYtaHJzN1VTREtXcXpzN0JjSTRVTWU2NEFHeEpsUEFwYU16SVA5TXpxM1gycDN6T3o5eE01Q1ozVzl2ekVWbm01Q0o5c0o4bG5pTDdPUlpKVjg?oc=5) | - | 자본시장뉴스 |
| 🔴회계신호 | IT | 컬리 | [[재무제표 이야기] 흑자 전환 컬리...그래도 여전히 '미생(未生)' - 생](https://news.google.com/rss/articles/CBMibEFVX3lxTE1CZHpNRmxVcHB3N3hSazFQYkNJelpma2U0UzVNSjBkcThaNmUxcWlfZGVRWS1STGZzcF9vVVZRb1hfdWdhMEJWRWw4M1RwWjdQM1FGa2tEOXhZdDlaMnZCU0hrV3M0LWd0a0xNcw?oc=5) | - | 생생비즈플러스 |
| 🔵회계이슈 | 게임 | 넷마블 | [[국정감사] "게임판 음원 사재기" 논란에도 정부 조사 없어…김재원, 순위조](https://news.google.com/rss/articles/CBMibkFVX3lxTE1hS2V5dnlPSWVXZkZfOHVGcGxmOWtYNVJQUXR4c3RFdDEzOENvOWZ1dkpqLUJCeUctVUZDSTFUMUhPR2ZPMUQtUVdFOV90bEozUzZnaUhhWjdlcTdSQVUzMFpPR0tGZmxpZnAtVExR?oc=5) | intangible-assets | 에브리뉴스 EveryNews |
| 🔵회계이슈 | 게임 | 카카오게임즈 | [“영업손실 263억 카카오게임즈, 라이온하트 1.1조 영업권 손상차손 ‘시한](https://news.google.com/rss/articles/CBMib0FVX3lxTFBDeGEzSXN0UXlWUzgtdGVYYUVidm9wa3BScl9UeHo3Nk1OZHVVRVVFak5sb2hGRU9LNnhyZXZaMWlYZGZVZTA4ak5zd0ZYOE1XdmFZcXAzRVN4Ym5mTkVQN1dyRmN2M1hESUNJZFVCWQ?oc=5) | intangible-assets | 뉴스퀘스트 |
| 🔵회계이슈 | 게임 | 카카오게임즈 | [카카오게임즈, 보라 발행사 팔고도 371억원 계약부채 남아 - 디지털애셋](https://news.google.com/rss/articles/CBMickFVX3lxTE9Td2xPTWx3M3VWdGduRmIwZHlvN2tyMnBBVDB0bmJOS1Ztb0hFa1BLNFBhV1hOUTFHdklhaXk3TU1seU9fYUhxSXlhejNKWmN4YmgwSXU5cnROakl2MDVnNUt6bTVNbzZldVZFQW9sRnpjQQ?oc=5) | ifrs15-revenue | 디지털애셋 |
| 🔵회계이슈 | 게임 | 넥슨게임즈 | [넥슨게임즈 적자 쌓이는데 연구개발비는 급증, 박용현 신작 공백에 보릿고개 더](https://news.google.com/rss/articles/CBMic0FVX3lxTFBDdFFJYjZrQ1ZueFYwMi04VW1qeUpaZ3ptNVY1UDczcmRjS1FMWTBIUmFRVEhrbFFIelktV0NuRjFCOExMdzBzblNCeklMTDlYdnRBbjVYcmNuMG5Ha09LdHRoSmQ5bldpSW0zNGUtb0phZGc?oc=5) | intangible-assets | 비즈니스포스트 |
| 🔵회계이슈 | 게임 | 컴투스 | [[기업 코인 딥다이브] 컴투스홀딩스, CONX 가격하락에 손상차손 인식 - ](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBJUDJlY0tGeHg0S1BwdFVnTXk1eUpDd1lTR05hNWJTX0liQjhWQ3hRTUE1TFgyc0x4cXZJX2RNalFSTjNxTE5VcTdtcm0zcnFtS3pKeGVNYnQwd2FHNTlRSmJzNnNVdGpX0gFsQVVfeXFMT2FtUmdWcENIOVozMk9UM3l6RllyNFVGa2VRRXBBdHNOS3ZObnBpZDAxQVkxMEpVbkdlMjQwNGFTUWM5N3Q4cWxjcHc1bnNqYm1BYVVBUWhfSkxzOXM0X0JEaTFyTVZ0MGVMRHFQ?oc=5) | intangible-assets | 블로터 |
| 🔵회계이슈 | 게임 | 네오위즈 | [네오위즈, 스웨덴 게임사의 신작 판권 확보 - 디일렉](https://news.google.com/rss/articles/CBMiZkFVX3lxTE5JRkpEbFJnOHlPM1JTVUpuZC1xY2ZIX3NGZ29adkZZQU5fbnlTQUw3aVZ6SVRsOTQ0T2pfT1dmTWVXNlRiMV92aFJmOUIyMmk5LUszVFRoeXQ4dzdsRzZLbWZYWWxCUQ?oc=5) | intangible-assets | 디일렉 |
| 🔵회계이슈 | 엔터 | 에스엠엔터테인먼트 | [SM, 디어유 가치 높게 잡고도 '손실 문턱'…3078억 영업권 부담 - 딜](https://news.google.com/rss/articles/CBMiT0FVX3lxTE1ZTjZVajJKNzNTVGtpQXRMZ0xneVhqbnZLLU4yaWJ2SWRmclV5RkxxOGxrdEF0b1J1TGJTanBERE5WS3RpcUNlYnhfNDJTNzg?oc=5) | intangible-assets | 딜사이트 |
| 🔵회계이슈 | 엔터 | 디어유 | [SM, 디어유 가치 높게 잡고도 '손실 문턱'…3078억 영업권 부담 - 블](https://news.google.com/rss/articles/CBMiWkFVX3lxTE9BX2t5VFlOTTdVUDFtYzJ1UWtuRkY5XzlBNjRtdHM2bTlIZF94OGVUOHRpWTBIRlREaW1QY0d0c3JhSklhV2ZXWkh1X25NZFdiSm1oNldXbWZSdw?oc=5) | intangible-assets | 블로그 |
| 🔵회계이슈 | 엔터 | 큐브엔터 | [[더벨]큐브엔터 소연, 국내 주요 음원차트 동시 1위 - 머니투데이](https://news.google.com/rss/articles/CBMiaEFVX3lxTE1YUkozVWZZTTZIV3FhZ3N2WG51cTVKeEh3QUZETkpwZDkxTmlzRkZmUW55MjlpQlZRZDA0TElNcS1lN0VKdDFjNllqblUtc1hrcElwMWtRMGxoYWZTTHE2T1lXTUE0LUVy0gFuQVVfeXFMTm85WXQ0VG9sYzZINUt2SUFDMkxPSlFNQWltRzZmZmRzdkRFamtSMHA3WkE4WkJYZ2JNVThsRlFQaVdkcGVtYXFFeV9LVHpEQm9OdlZFVnBsY0c4U0xjN3JCMlBwNDVseDhRT3F5WXc?oc=5) | intangible-assets | 머니투데이 |
| 🔵회계이슈 | 미디어 | 스튜디오드래곤 | [[스튜디오드래곤] 스튜디오드래곤, 넷플릭스 계약 조건 개선…중국 판권 판매까](https://news.google.com/rss/articles/CBMiiAFBVV95cUxNUVk3bWREZGpCWFdjazVwX2pvbWtNbHpzTG9UcDVqMXVnQUlLc1ZTeGV6TG03LVZ3M0RfeFVLdGIzM0RYOFhsV3JUT0RTSHh4eFpPTkRybEtORGdzWWxibDYxUWVxV01pdVp1NkY4dXVKdHhqNHpSLXREcVhCQVU2Sm9WcUNGQUxF?oc=5) | intangible-assets | 네이버 프리미엄콘텐츠 |
| 🔵회계이슈 | IT | 이스트소프트 | [[2026 국감] 이준석 "공공기관, 알집 왜 사나"…75억 구매·라이선스 ](https://news.google.com/rss/articles/CBMibkFVX3lxTE5nR1VKZUZ2OGZmMnBtZ210MTEtVGFGRGhyVjhZcVM2NzNHejBhdkZUX2ZnUlNlWDNTdG1yM3BOX3g3NXBfTktsV00wbncya3lnODgwWlBiajFtSlZ2WnZYaWIwSV91N3BCYjJwUURn?oc=5) | intangible-assets | 팝콘뉴스 |
| 🔵회계이슈 | IT | 쿠팡 | [쿠팡풀필먼트서비스, 리스부채 1.7조원..3084억 상환에도 7629억 증가](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9WYjhtT0xRcFBBT0tiQUVFMUdSQjhOMWJsWFRmQ19vMExodnFjZnNxWFk5dWdEaTIzN01vTHJUS1JQcWZVVkN1M0hkdmZSdUhfOHc?oc=5) | ifrs16-lease | 한국정경신문 |
| 🔵회계이슈 | IT | 무신사 | [무신사 엠프티, 아시아 신진 디자이너 브랜드 거래액 33% 증가 - 연합뉴스](https://news.google.com/rss/articles/CBMiW0FVX3lxTE93eHZmOVNZZkFBX3FlYjJFSThxN2VlekJWNWJmTmVsOGJ2dXFxNXEwX0Z2NzJ0MEJBZDNnQmppalpDZWZfcnM0NTF6QkJfYU1GLVZfazJDZFR4Y3PSAWBBVV95cUxPZGprZnJTUGU5YUZMeXk0VFNNbXpaV2E4TU9uRGozTFBKaVlGcDFEMDZYeWh5ZmRqdDgzRVN0NHJvSmNZM3lteXdUZkx5ZWtjem02REFtQ0VVMEt1VzNiWFI?oc=5) | platform-cases | 연합뉴스 |
| 🔵회계이슈 | IT | 무신사 | [무신사 엠프티 "아시아 디자이너 브랜드 거래액 33%↑" - 파이낸셜뉴스](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1xWElYTzVkQjlKNGZHdGNLbmNvVjdieXlVY3RsaGozQlVLUHRhNlFZdlNUQWZTeXZIQUprTUpSNXliRTlCZWRwYnN2WG9VVzFEV3ZuRU0zaENBUQ?oc=5) | platform-cases | 파이낸셜뉴스 |
| 🔵회계이슈 | IT | 무신사 | [무신사 엠프티, 아시아 디자이너 '한국 데뷔 무대'로…거래액 33%↑ - 뉴](https://news.google.com/rss/articles/CBMiX0FVX3lxTE8zSU1WUjkzelRhOXhOWkRPdTVnRWtQbXZ2a1BGTGRlRnJWaVVKbWN3NFdvUWc0R3lmUkx1a2pFRFc0OWJTTDV5TUlmUjFIRHlIT2VUckxGZlhqZm92d0xj?oc=5) | platform-cases | 뉴스1 |
| 🔵회계이슈 | IT | 무신사 | [무신사 엠프티, 아시아 디자이너 브랜드 거래액 33% ↑ - 월요신문](https://news.google.com/rss/articles/CBMiakFVX3lxTE9GekVsY0RRTW5acHNDbWFfLUxWQjRwTHNVN1Rxcmk4V19mbmYyaEtyaW5hSzByZTJXdUhaRkplekIwaDJXclN1bkVYQ0w1WkNqcWs2ZUZaMmJWM1Z3R0RwU01xX3FXXzV2M1E?oc=5) | platform-cases | 월요신문 |
| 🔵회계이슈 | IT | 무신사 | [무신사 엠프티, 아시아 디자이너 브랜드 거래액 33% 증가…중국 브랜드 성장](https://news.google.com/rss/articles/CBMieEFVX3lxTFBzTWZ2ck1PNElaOVlKM3J6SEFERncxQ09vRm1YWUFCMnk4OWV4TC1UeTloRThUNmR5ZGNUbkRTdmdzV3FoNE51WWczSUYySktKaUlUMWxIM0Y1aHNvTERCTDlJVk9YS3pxcUo0MnE2Qm5xWi10dXlkUA?oc=5) | platform-cases | 스포츠조선 |
| 🔵회계이슈 | IT | 무신사 | [무신사 엠프티, 아시아 디자이너 브랜드 거래액 33% 증가 - 매일일보](https://news.google.com/rss/articles/CBMiZEFVX3lxTE04clpwOWlmc1RzeEdHbW9meUVjdlE2Z1JYQ0NnbUp1aGN0RDBFYlFHcERrejl2bHIzS3d1MUtjc2JmSVFuM0F1R2NkR0dzckt3dFdqLWN2YnhxMDB2eEFDbnRNSC0?oc=5) | platform-cases | 매일일보 |
| 🔵회계이슈 | IT | 무신사 | [무신사 엠프티, 아시아 디자이너 브랜드 거래액 33% 증가 - 메트로신문](https://news.google.com/rss/articles/CBMiYEFVX3lxTE5lTllCR3dCazVZNGRYaEN4R3RrWnBVbGJ0bU8xVHJVTVN3VEdGdjlwTFNLY19jOUdEb1RRbGQxdmVTa01YS3RvV3BuSjRmOXlsM1Y3WmhGQW5QWEU2MGwyYQ?oc=5) | platform-cases | 메트로신문 |
| 🔵회계이슈 | IT | 컬리 | [컬리어스 '파인에비뉴 A동' 매각 자문 완료…누적 거래액 3.2조 돌파 - ](https://news.google.com/rss/articles/CBMickFVX3lxTE5IUlBuUW84Nm5KbnZhbFZBY2ZSMmlReENnR1JhUTZ6c3JIdUhYRVVFSlhWdk1VVVdTQTlPdWRZTVRDandOZnhnTnJGWXAwblBHaG5jUTltcW5aTVF3M3k5RG1UOFZZUUlNY2xvdE0xUVpwQQ?oc=5) | platform-cases | 마켓인 |
| 일반 | 게임 | 넷마블 | ['마블' 뜨면 '넷마블'도 뜬다?…7년 전 어땠길래 - 한국경제](https://news.google.com/rss/articles/CBMiWkFVX3lxTE92dko1a1lKLWdqTnlnV3VucVB5SGV2NzRIMDhrVWNHRzdsN0ZNWmJKLUlrUXZ2bS1TRVZEMWpQalI3a09VeTRBWFhDTkJGUU5EcHB6cWFjOGVoZw?oc=5) | - | 한국경제 |
| 일반 | 게임 | 넷마블 | [넷마블, 하나은행과 제휴…나라사랑카드 결제액 100% 캐시백 - 뉴스핌](https://news.google.com/rss/articles/CBMiXEFVX3lxTFBUZWdjeHFRdXJDMzB1X1ExU1A5ckUyUmh4cl9vXzRidDgxWXA4UjNRcGpCVmJjTExLQVFKTEE5MmRsZXJBeE5IeHNCd3ZDYTZaZzVoTmQ1S1hfMVFT?oc=5) | - | 뉴스핌 |
| 일반 | 게임 | 넷마블 | [넷마블 "리니지2 레볼루션 10주년, 완성 아닌 새로운 출발점" - 지디넷코](https://news.google.com/rss/articles/CBMiVkFVX3lxTE51WU4xNVhVS0dpSkVuS2RPelpDWFAzOFgwYUJreHJCZ2pZTkJpeVBXdFJRXy1DcFkyY29oeF8yaWpfbkNYSHlFbzRDdWV5NlpESEQ2Sk13?oc=5) | - | 지디넷코리아 |
| 일반 | 게임 | 넷마블 | [메타버스 접는 넷마블…사업 축소 수순 - 뉴스토마토](https://news.google.com/rss/articles/CBMiYEFVX3lxTE1Od0NxRVEyeVNUUVlPbFRSSHhjejcyc0lraU9GRGRycjZ4Ynk0aV9lUERyRmRZcFhMZjBDMWpxa19zdE00T0pCMU1VblU0a0dEanFPODFZZ1pxenlEUkJOTA?oc=5) | - | 뉴스토마토 |
| 일반 | 게임 | 넷마블 | [넷마블문화재단, '2026 나눔 DAY' 개최…바자회 수익금 교육사업에 - ](https://news.google.com/rss/articles/CBMibkFVX3lxTFBMWVhlNzNTR3lfWlRHRGd5R3FVUVd6OHpQQk5FcWtrRGtEV2FINlk2cmticmhpbUFtenBvRXlGdDZCNFRjOFFYcmswdXl4Z01FX0thc0R6MkpucjhrWGczaXlaZjV3Yy13ZmVqYWxR?oc=5) | - | 국제뉴스 |
| 일반 | 게임 | 엔씨소프트 | [NC블로그 - NC](https://news.google.com/rss/articles/CBMilwJBVV95cUxOSXlad1lUSGdHU1RNcS1LZVRlYndrR2NTMXhTMElPclB3NzJCOVlGWXlZNEx6aGZIbGI1YkFzb0NRclhpZTdaSXN1Q0l3Y05EeE5ab3dSMGV3X191aDhkaXF0VXpqYmVscjZaaHlEb2ExUDJOYVo4QjNzQUNiaFFzdm1wTllXdkh3b1hVSzlfNTlRR1VieVA5X0N2V2tnbF9mb1hycU9VZmNaU0hPSkJON0R2MWhzMVdMMTJtX3U1X2tXTGVFSzNTcXF2c0NiVEppclNYSjcxbmtBZS1kY1ZqNG82eGNobUJhdk9mUWE5Z2ladzJCWUlTeFRRMElyN25lenVrVWNONEtMbi1CNGpzZzZ1OEJyakE?oc=5) | - | NC |
| 일반 | 게임 | 엔씨소프트 | [엔씨, 3분기 누적 매출 2조 돌파…내년 3조4000억 정조준 - 더구루](https://news.google.com/rss/articles/CBMiY0FVX3lxTE1tSG03MXlBU1EwNGRya0RPVEdZTEo3VjBzNXlwQVQ4SF9abEJBVlUtUk9GbWVuTmpkRXVnbnA0UFZaTVY1U2R4WmlINGdRT0dxNG9raExUZ1pzcnBZc19DbG5qNA?oc=5) | - | 더구루 |
| 일반 | 게임 | 엔씨소프트 | [엔씨소프트, 신작 '아스트라에 오라티오' AGF 2026 특설 페이지 오픈 ](https://news.google.com/rss/articles/CBMibkFVX3lxTE1lUXNzMzNIRUlHd2k1RHpXRk1vMERfcDMxeF9ncElfaVZPVVpzNHZFNE1EaEdXTjBrS3kxam15UVNSbGZ3S2ZLblJIOHp1QTNzRWotUzZPVGpYM3NUZGhkc1ktM1FKUUkzMmZJSTV3?oc=5) | - | 알파경제 |
| 일반 | 게임 | 엔씨소프트 | [엔씨소프트 떠난 디셈버앤컴퍼니, 송인성 대표 재신임… 실적 개선 속 흑자 전](https://news.google.com/rss/articles/CBMifkFVX3lxTE5ibFBTZEpOUUl1VEJLLS1hdW9nUkZIOE5YSnhJUUhBY3A1LTZDc1JqNzBQX2ZLekNwNEVfNFN1OFFicl9KM2ZrazFxU0xDU2JmUkphZHFQZnlGOXpwX3JqV1JDMDNsdE5nRjJJSDU3NG5hazVYa0tGbmNfeVhBUQ?oc=5) | - | 비즈한국 |
| 일반 | 게임 | 엔씨소프트 | [엔씨소프트 '리니지M', 12월 성장 시스템 전면 개편으로 장기 흥행 굳히기](https://news.google.com/rss/articles/CBMibEFVX3lxTE1KaWRGcTBaZGNUdVF5WFZ1emZNUHpDWWRtOHJZSEo5Yi16ZHB5azN3cjRmX0s2Ym1OWHlmODdBZ0pWa0JTM2hjWVNkUnh4dEdoS1F0WUQ5b216dm5VZTJocUo3VmZMTVJLTVhYNQ?oc=5) | - | 굿모닝경제 |
| 일반 | 게임 | 크래프톤 | [‘배그’ 창시자 스튜디오 파산… 크래프톤 투자금 회수 ‘불투명’ - IT조선](https://news.google.com/rss/articles/CBMicEFVX3lxTFBic1NydlBpbzlKWmIydTk0RXR2MC1JZVRPZW92a25ndVVwaGJXaU5ON1Y4RF9vdG5qVUEzQ01pVktmMk9SRENyZHhYRzFIbHRXbnhlUndSVG83Q2R4eFRYNVg3dGtucDVmNmRkaGI1Q2_SAXRBVV95cUxOQndWemJPMDZ1cnp2alFmVVE1QS1idFF2cld1a1hUNERLaGpOeWx0eFJXWkJ2Z0dvVnlrdzRESFYySnhGR29VSVVMSFI4Q1FCV3lrRUVVT1drYmhLVkhyTDREdmNuTUVkekUtVVZnSlY4WS1RZA?oc=5) | - | IT조선 |
| 일반 | 게임 | 크래프톤 | [크래프톤도 AI 데이터센터 사업 시동…'수익성 모호·이해도 부족' 회의론 -](https://news.google.com/rss/articles/CBMigwFBVV95cUxPMmE1SWttZ3UyeW1sYms1TDN5TEprTTV2YVF0S1lKQnM0LVRERnhfV2cyS19lcnBUMjkzZ2VWa1l1cUlJOWg5TktDV1RVTW9DYlozYjJvdlMtVDl5eHZMbVBMamtWU0RmT252R1pxMXR2SHVfdW1QRDJwSUNxOFo0SlEwOA?oc=5) | - | 인베스트조선 |
| 일반 | 게임 | 크래프톤 | [2대 주주 텐센트가 롤 모델?... 크래프톤, 10년 전 전략 판박이 '눈길](https://news.google.com/rss/articles/CBMiZkFVX3lxTE1ZazlPTXdyZWVFZV90eU9rNVFlbkkzWi1UY01MWGpzdVNzb21zWktHX2ltLTViX2xsMm9qWVpJNUd1cDd2SzgwQzQxeVM2RmhMS2gxT3AyaEJBR2J2b2FxMGlocVowZw?oc=5) | - | 디일렉 |
| 일반 | 게임 | 크래프톤 | [[크래프톤 리스크] 출자주식 감액한 3社에 409억 추가 대여… 투자계약 부](https://news.google.com/rss/articles/CBMicEFVX3lxTE8ybDdMeWZzbHhUZndnbnVWYWo0V2oyM3hUemRYWE5rc1lGNW12b051RHdTRElPX1Q3UmNYcGhkY25wYmpVTTVKYXJVOE9vZER3NDhfUXQ4ZHdjMGVkZ0M2eFE3U3lOcVhheDNfSkxwajnSAXRBVV95cUxQTE4wUW1WLXJtOTJiLTFlVFJXaHpkaHFNZU0tYVVoNmJOYVUtS0RTVU9acWhvS1FmMV95SmNLXzdtbGh1cDJUUHdqbFhYXzNDY1dPWWk4SUNwVWY4VFM3N0NyV3NPSDJtckpSdFdVVHVNX3ZIRw?oc=5) | - | 뉴스클레임 |
| 일반 | 게임 | 크래프톤 | [AI 선도하는 크래프톤, 게임이 이렇게 바뀐다 - 게임플](https://news.google.com/rss/articles/CBMibEFVX3lxTFBSSHNvcHJZVmwxeXJlcHRUU2gybkc5QlhObl9GZk9JMGdSell3WnZ6SXZyWlRJLUd5aFp6ZWxhVlhHc2FaOVhZbUE1NFd5RFI0cWJXWFhNS3c1OWtuU1phX0hiZ1RYRElTUDUyVQ?oc=5) | - | 게임플 |
| 일반 | 게임 | 펄어비스 | [펄어비스 '도깨비', 5년만에 깨어났다...오는 16일 정식 게임 플레이 영](https://news.google.com/rss/articles/CBMiZkFVX3lxTE9lbHctaTJSRHgwcUgwdFBFbUM3ZFVtNHZzbFZXYnJOUy1la2NUdGVfaVNEdmNpZ2k2S3lPUkJ5ZHhEUGJ0ODFmTFZJUlhyTWtjT1YxMEQ0YkZCd1dFc0pJVVRyaFVOZ9IBakFVX3lxTE12eG5jQi1tREY4Nl9oMXYzZl9tMlpZUWd3UXNtdHZLT0lTVmRBZG1HOUdkSk1kdzBKWmZrc29GdkFkRkc3bXpySXpnQ1c1VFBobm9NTjBFWk05clpkVVNHTGgzZHBtQUNMUnc?oc=5) | - | 테크M |
| 일반 | 게임 | 펄어비스 | [펄어비스, 5년 만에 ‘도깨비’ 티저 영상 공개 - Chosunbiz](https://news.google.com/rss/articles/CBMiggFBVV95cUxPNFozRFItN1FuVkFtMldTQ25sck5GY0Fqd0V6b1JrTzhuRFdpRWo4UzExeU1QQjJSZ2NOSjNVRGJMOWw0dUgyYnVSekNQQ3BnZy1nbXNSV3FhTm5UbmxTakFrZHZDbTh1X29VQVJrelpBMmI4MG90ME1rTUxDUHBmaGp30gGWAUFVX3lxTE84NEkxLV90MVZMRVFQSHlaVU54RHJNeTNtWW0yQmdLd21SMUZod1ZXMW5pdmlGeVg0SzNGUkdzTy1NYXhvS1Q4MVQydjcyREhzX2ROYnQyTVAydGFfUHpZNEhaZVBYMkRSejBXbTN2VnJ5Nm15TzlNQ3hUeF8wTTJVeTZVWjJWbHliOGltVmNMcEVGUXc1QQ?oc=5) | - | Chosunbiz |
| 일반 | 게임 | 펄어비스 | [펄어비스, 신작 ‘도깨비’ 12월 16일 신규 게임플레이 영상 공개 - 펄어](https://news.google.com/rss/articles/CBMiZEFVX3lxTE1zazY1S3A2dVp6WXZsbE5tdi1RRUVqN194RVlBcGNFTW5pVlBIaEt3UEI2cWpjYXFDMHVKeFBhaHBlcnNick5tVVlicG55WE9LSmFQVXIxXzZkTHZxaHBjb2E3LUs?oc=5) | - | 펄어비스 공식 홈페이지 |
| 일반 | 게임 | 펄어비스 | [펄어비스, 신작 '도깨비' 16일 신규 플레이 영상 공개 예고 - 데일리한국](https://news.google.com/rss/articles/CBMib0FVX3lxTE9JTEtpOEdwNHJqN2l1MTRhNTViU3l6T21iZXJHU2xRNVp3bzVvMC1hUjZ0bjFoWThueWpwSzBVUG40SjRSd0EyMWRsMnBkeDRTWHdwVnhLTlNaa2hlNXJUNFFBRFp2U3lVYUsyRFMyQdIBc0FVX3lxTE1XVy1EcW1ENEJyUXZ1bk5RbUVCcXduWUpMM1lYXzgzU2dYRFhRNkYwNW5zRlNEdk1vdWVHZE9XLXZLY1pNempTS25ScDRiNGZreVhOSmhVVTF6aWdid1gzSi1vanN4cTVvLXBjT2dWRzhBUWc?oc=5) | - | 데일리한국 |
| 일반 | 게임 | 펄어비스 | [펄어비스, '도깨비' 개발 현황 5년만에 공개…2028년 출시 예고 - 연합](https://news.google.com/rss/articles/CBMiYEFVX3lxTE0yTnVvZVFJRmpWamVTSGRTYnI2VmFaalRBOWhKVHRxamU2V25IZllQMjRzdWNMMWcxSFAyXzdzZGxwRW1wRlQ0QzhETzdDdGZxalZjc1FFeHNoQ2NaTGFDRdIBYEFVX3lxTE0yTnVvZVFJRmpWamVTSGRTYnI2VmFaalRBOWhKVHRxamU2V25IZllQMjRzdWNMMWcxSFAyXzdzZGxwRW1wRlQ0QzhETzdDdGZxalZjc1FFeHNoQ2NaTGFDRQ?oc=5) | - | 연합뉴스 |

### 🏢 회계법인 산업 리포트
**최근 수집된 발간물**

| 법인 | 리포트 |
|---|---|
| EY한영 | [AI 에이전트는 회계감사의 미래를 어떻게 바꾸고 있을까요?​](https://www.ey.com/ko_kr/insights/digital-audit/how-ai-agents-are-transforming-the-future-of-audit) |
| EY한영 | [통신사는 어떻게 B2B 성장 전망을 재정의 할 수 있을까요?](https://www.ey.com/ko_kr/insights/telecommunications/reimagining-industry-futures-study-2026) |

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
