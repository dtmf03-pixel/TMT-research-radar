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
_최종 갱신: 2026-12-14 19:36 KST_

**수집 현황** — DART 공시 161 · 뉴스 338 · 회계법인 리포트 2

### 📄 DART 공시 (회계 이슈 필터)
_종류별: 실적 73 · 📘정기 54 · 🔴정정 21 · 🟡주요사항 13_

| 종류 | 업종 | 기업 | 일자 | 공시 |
|---|---|---|---|---|
| 🔴정정 | 게임 | 더블유게임즈 | 20261211 | [[기재정정]주요사항보고서(타법인주식및출자증권양수결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261211000532) |
| 🔴정정 | IT | 카카오 | 20261208 | [[기재정정]주요사항보고서(회사분할결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261208000151) |
| 🔴정정 | IT | 카카오 | 20261208 | [[기재정정]주요사항보고서(회사합병결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261208000125) |
| 🔴정정 | 게임 | 넷마블 | 20261207 | [[기재정정]타법인주식및출자증권취득결정](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261207800681) |
| 🔴정정 | IT | 다우기술 | 20261203 | [[기재정정]증권신고서(채무증권)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261203000378) |
| 🔴정정 | 엔터 | 하이브 | 20261125 | [[기재정정]유상증자결정(종속회사의주요경영사항)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261125800487) |
| 🔴정정 | 엔터 | 하이브 | 20261124 | [[기재정정]타법인주식및출자증권취득결정](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261124801000) |
| 🔴정정 | 엔터 | 하이브 | 20261124 | [[기재정정]타법인주식및출자증권처분결정](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261124800768) |
| 🔴정정 | 게임 | 카카오게임즈 | 20261116 | [[기재정정]타법인주식및출자증권취득결정](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116901425) |
| 🔴정정 | 게임 | 엔씨소프트 | 20261111 | [[기재정정]연결재무제표기준영업실적등에대한전망(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261111800327) |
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
| 🟡주요사항 | 미디어 | 씨제이이엔엠 | 20261210 | [주요사항보고서(자기주식처분결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261210000537) |
| 🟡주요사항 | IT | 카카오 | 20261130 | [주요사항보고서(자기주식처분결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261130001358) |
| 🟡주요사항 | IT | 삼성에스디에스 | 20261127 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261127001039) |
| 🟡주요사항 | 미디어 | 제일기획 | 20261124 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261124000020) |
| 🟡주요사항 | 게임 | 더블유게임즈 | 20261110 | [주요사항보고서(타법인주식및출자증권양수결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261110000002) |
| 🟡주요사항 | IT | 카페24 | 20261110 | [주요사항보고서(자기주식취득신탁계약해지결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261110000296) |
| 🟡주요사항 | IT | 카카오 | 20261105 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261105000008) |
| 🟡주요사항 | 게임 | 크래프톤 | 20261103 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261103000268) |
| 🟡주요사항 | 게임 | 네오위즈 | 20261020 | [주요사항보고서(자기주식처분결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261020000323) |
| 🟡주요사항 | 엔터 | 제이와이피엔터테인먼트 | 20261008 | [주요사항보고서(유형자산양수결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261008000381) |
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
_구분: 🔴회계신호 15 · 🔵회계이슈 26 · 일반 297_

| 구분 | 업종 | 기업 | 기사 | 회계토픽 | 출처 |
|---|---|---|---|---|---|
| 🔴회계신호 | 게임 | 펄어비스 | [경실련, 국세청·금감원에 5개 게임사 신고… GVP 계약 회계처리 검증 요구](https://news.google.com/rss/articles/CBMia0FVX3lxTFB0Vm1ub053ekhzd2lQRzhwOHFSYWgwQS1rMWpOQnpRQlpiMm5tREp1ME0xalBJMUtKMTk1TEJhMnc4YWI0QU9lUnRuWFVGS3VkcG5TMXE3UVpCY2FjeHE4d2J4VXlSWWlPUVA40gFvQVVfeXFMTlNmd2dmOG5XSGNUVXdzbjgxMmJCR0ZKTXZqSDJvMTNWTnhyOXRWeXRESnZyWlAwMnAyT3ExQ3ZVSXNjSHZ6LUZUbngyT1BPZW5fcGJTLVlaX19Tcm5UM3N5RnJ6S0V3X01OMjZMS0F3?oc=5) | - | 시사위크 |
| 🔴회계신호 | 게임 | 스마일게이트 | [스마일게이트 'IPO 소송' 2심 돌입…CB 회계처리 공방 - 블로터](https://news.google.com/rss/articles/CBMiaEFVX3lxTE8wR2FkT0VGYmlIWVgxQW1tYW5xQTBFd0ZXMFRsekU5Q0lPRDdLcjF0bVBDd1pITTBxNmllQUtjRmlqVEcyV005d3BKNzl1cDZiVHFSd0U4YmpPazkwNXoxRzQ0Y2F6a3gx0gFsQVVfeXFMTWtiQnFpS1ZBOHVuSWV5amI3VWRFaWdTbUZ4eU1lMWFNVXhFblI1c2U2TkFOV2dWcE5rS0VIQllrc2N1SFRPWjl2eDdOa2hvamhUeWtaVG1vTGw2b2phUWowZndzMXNTNmVBOVFU?oc=5) | - | 블로터 |
| 🔴회계신호 | 게임 | 스마일게이트 | [미래에셋증권·스마일게이트 IPO 소송 2심…‘계약 취지’ vs ‘회계기준’ ](https://news.google.com/rss/articles/CBMia0FVX3lxTE9kVTFRajhxMHdYZ3kwMkczZ3lQa3gxWXlMN0JySnZHbXM1dFlNZVNCN2tyQlRmU1VDdUNhNFA1VjBSYk9zWkhRQmpKNnRmQ0dmdmRRXzY5TUZKNFU1ZnF5TEJHMmw3QlctWHBR?oc=5) | - | 더리브스 |
| 🔴회계신호 | 게임 | 컴투스 | [[재무제표 이야기] 컴투스 명암 엇갈린 10년...미래는 - 생생비즈플러스](https://news.google.com/rss/articles/CBMibEFVX3lxTFBLLTQzb1pZam9pTm5QTXhNc0trU1dDZ25RMnFHQzNqT205STRTbTZ2dDl5TG4zTnhLTy1zczNIcUIwcGtNRm9iUUdNN1YzOXNiTTllXzdFaGRPbndkQkxhb0ZoWjdiMFhBbHloeQ?oc=5) | - | 생생비즈플러스 |
| 🔴회계신호 | 엔터 | 하이브 | [의견거절·재무제표 재작성…'암살자(들)' 제작사 하이브미디어코프 회계관리 도](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1Tc1FHRU5CMFp6LUlBcUJkd0FtU195bV9fRGQ2R0NDMjMxWDJ4UW9OTXVRcFRHMzdhSWdiaEVIRkl5WmY5czB3RkJpb0tFdkJHUm5FekFsMzVUdw?oc=5) | - | 블로그 |
| 🔴회계신호 | IT | 네이버 | [제일엠앤에스, 2024년 감사의견 '적정' 정정…상폐 변수 완화 - 블로그](https://news.google.com/rss/articles/CBMif0FVX3lxTE9Mc3FoeTNvMEZLanBpTXBadjBjaS1SSXRwNk91S3BiVk1rSmJ6ZjlSQnBwX3c2OEEzeDktdUVmQW5GN0pBODlYcXprTGxhUE54UnVxTmh1ME1OUWJINW1wX1B3SHp5VUFSUFNndDh1ZERLLWlMeGxqcUNsQU1GUk0?oc=5) | - | 블로그 |
| 🔴회계신호 | IT | 네이버 | [내 지갑에도 재무제표, 보험금은 서류 '제로' [핀테크 톡톡] - 매일일보](https://news.google.com/rss/articles/CBMiZEFVX3lxTE9sOTFUbE5RSlhkMkZIWFJDb0t0dGNwaEstUjItbkdTcHlyazVydDYtdFZNN3VwcS01R1BGaWppLWFuRU5uRFlTZUVOZGJTZlhsdmJvZWR3Y0wwSDI3TFFnTnVndnQ?oc=5) | - | 매일일보 |
| 🔴회계신호 | IT | 두나무 | [두나무·빗썸 실적 '희비'…가상자산 평가손실 '회계기준'이 좌우해 - 인더스](https://news.google.com/rss/articles/CBMickFVX3lxTFBfTndtNzZCY2tiYk1BWjdCX1EzSnN0ZkVrX1F5WF9oQVVlcE5QOHVQU19QQVNIZkE0T0k0T2RUM3lfREhHY0VLYk9qbnF3T1FRVl9lMVdJRnBsazltSWlyaUYtcEJVZU80Y0lBenFYZ25UQQ?oc=5) | - | 인더스트리뉴스 |
| 🔴회계신호 | IT | 두나무 | [두나무 흑자는 회계기준 덕?...보유코인 하락분 평가손실 미반영 - 금융소비](https://news.google.com/rss/articles/CBMiakFVX3lxTE5VMDZCcHJKdEg2cElfV3VMeGltTkdzamhGcXVCYVVnVE1DeGZOc3BoTlZacTVOakRiRTR2dDlaaG5kbXo3RkJUMkM4T0VhWmVPSkpzRDFpOE5QamZxX3JVeG1qemg5Nm9iNWc?oc=5) | - | 금융소비자뉴스 |
| 🔴회계신호 | IT | 두나무 | [양대 거래소 두나무 흑자·빗썸 적자…회계기준 차이가 갈랐다 - 서울경제TV](https://news.google.com/rss/articles/CBMiZEFVX3lxTE14YzJVYUVpOU4zZXNOa1pUSVNaWDNLcGhHdUpDOXN4cjlhS2dsUVBQQW5qaDJhS2VOcTJEbWxuelhHaExKVEt6UHVjNjJtSFRRTFF0b2wydm9GUVYxY1lCOTI4bkc?oc=5) | - | 서울경제TV |
| 🔴회계신호 | IT | 두나무 | [두나무 898억 흑자·빗썸 1102억 적자…가상자산 회계기준 차이가 순손익 ](https://news.google.com/rss/articles/CBMibkFVX3lxTE4xSHVHdlk3dk84N0JydWY3azBtME14WmtRUVprRU5zdWVidGxLYVpneGNZNHZnYlFBT2V6eG9rVS1vX2g3NThNRzZ4cGRuTVVkVks4cHRRa0tqdEk2azNQNTRvUzUtTTZRV2cySERn?oc=5) | - | 폴리뉴스 Polinews |
| 🔴회계신호 | IT | 두나무 | [올해 두나무 흑자·빗썸 적자…"배경엔 회계기준 차이" - 컨슈머타임스](https://news.google.com/rss/articles/CBMiakFVX3lxTE1hamJ6VFNCR3ZnZGt5aDliOTBIaHJKdlRrRlFUUnZjWmdacmgwRE84NUdkemNsRm85eGpOREw3ZHc1alZBQU5DdmxGaEI2dzFuZmNVUFg4SFVOS3FnOW5GVjYxU1dPQ09CcXc?oc=5) | - | 컨슈머타임스 |
| 🔴회계신호 | IT | 무신사 | [[재무제표 이야기] 무신사, 재무제표는 더없이 훌륭한데...문제는 오너리스크](https://news.google.com/rss/articles/CBMibEFVX3lxTE1jV2NfN21Kc29OVUJ6bk92V01SLS1HaDV1SlFkeUlfOFpqMU8taHFXQUJVT1JYNjBkWVpRenpqMzZwUnZ2OExBbTdaTVRrNm5ZWHhwa2pHZTBwM0xnNnc1c2paZTJjY29XdWR1UA?oc=5) | - | 생생비즈플러스 |
| 🔴회계신호 | IT | 컬리 | [컬리·풀무원 재무제표…좋은 숫자만 믿으면 생기는 일 - 자본시장뉴스](https://news.google.com/rss/articles/CBMiZ0FVX3lxTE96S0pOeklqUjhkWngyNlYtaHJzN1VTREtXcXpzN0JjSTRVTWU2NEFHeEpsUEFwYU16SVA5TXpxM1gycDN6T3o5eE01Q1ozVzl2ekVWbm01Q0o5c0o4bG5pTDdPUlpKVjg?oc=5) | - | 자본시장뉴스 |
| 🔴회계신호 | IT | 컬리 | [[재무제표 이야기] 흑자 전환 컬리...그래도 여전히 '미생(未生)' - 생](https://news.google.com/rss/articles/CBMibEFVX3lxTE1CZHpNRmxVcHB3N3hSazFQYkNJelpma2U0UzVNSjBkcThaNmUxcWlfZGVRWS1STGZzcF9vVVZRb1hfdWdhMEJWRWw4M1RwWjdQM1FGa2tEOXhZdDlaMnZCU0hrV3M0LWd0a0xNcw?oc=5) | - | 생생비즈플러스 |
| 🔵회계이슈 | 게임 | 넷마블 | [[국정감사] "게임판 음원 사재기" 논란에도 정부 조사 없어…김재원, 순위조](https://news.google.com/rss/articles/CBMibkFVX3lxTE1hS2V5dnlPSWVXZkZfOHVGcGxmOWtYNVJQUXR4c3RFdDEzOENvOWZ1dkpqLUJCeUctVUZDSTFUMUhPR2ZPMUQtUVdFOV90bEozUzZnaUhhWjdlcTdSQVUzMFpPR0tGZmxpZnAtVExR?oc=5) | intangible-assets | 에브리뉴스 EveryNews |
| 🔵회계이슈 | 게임 | 펄어비스 | [펄어비스 3분기 영업익 9% 감소…개발비 증가 - SBS Biz](https://news.google.com/rss/articles/CBMiU0FVX3lxTE1QRlZrc2N2U3ItZWxzcmY1Wk5KOXd6b1pKRWY4cm5zVTFJaG9SZ1pFeEk5Q29XRWlJTzBLNU83WFFzZnhWT29jZjAxeWdGRFNCb05F0gFYQVVfeXFMTUpONXQ0TldiOVB0N0IxcDlwYlI5Z2h3X0I2T1hQbDQyQ2lGZ2xUc0RIakxNWXBldFdFd0JfLTFSdXRtR3Y1MWlSdUxIX3ZzQ1JOSFBfelJhbQ?oc=5) | intangible-assets | SBS Biz |
| 🔵회계이슈 | 게임 | 카카오게임즈 | [“영업손실 263억 카카오게임즈, 라이온하트 1.1조 영업권 손상차손 ‘시한](https://news.google.com/rss/articles/CBMib0FVX3lxTFBDeGEzSXN0UXlWUzgtdGVYYUVidm9wa3BScl9UeHo3Nk1OZHVVRVVFak5sb2hGRU9LNnhyZXZaMWlYZGZVZTA4ak5zd0ZYOE1XdmFZcXAzRVN4Ym5mTkVQN1dyRmN2M1hESUNJZFVCWQ?oc=5) | intangible-assets | 뉴스퀘스트 |
| 🔵회계이슈 | 게임 | 넥슨게임즈 | [“음원 사재기와 같아” 게임 BJ 프로모션 금지 법안 추진 - 게임메카](https://news.google.com/rss/articles/CBMiWEFVX3lxTE9FUVZwX0k5ZGtOSHhGNUFFNVVZWUpNdm5aU21hRzBPQUZRaEt1dEljeWliZkYxZWMwaUcyLWZVb3NrRnpzSHdXQmxTV0RmemM3UHF2Xzh2bzHSAVtBVV95cUxNZlhkMXJPMFl1U05qVVdhT1Z6ZVctRkp4WFpTNW8wbFBSaDJrYVdHcUROVVVRWEh3SnFzMjBBOGowa3A4REFWc2FmbUlmYzdmM0xtWng2RG1DQ3pR?oc=5) | intangible-assets | 게임메카 |
| 🔵회계이슈 | 게임 | 넥슨게임즈 | [넥슨게임즈 적자 쌓이는데 연구개발비는 급증, 박용현 신작 공백에 보릿고개 더](https://news.google.com/rss/articles/CBMic0FVX3lxTFBDdFFJYjZrQ1ZueFYwMi04VW1qeUpaZ3ptNVY1UDczcmRjS1FMWTBIUmFRVEhrbFFIelktV0NuRjFCOExMdzBzblNCeklMTDlYdnRBbjVYcmNuMG5Ha09LdHRoSmQ5bldpSW0zNGUtb0phZGc?oc=5) | intangible-assets | 비즈니스포스트 |
| 🔵회계이슈 | 게임 | 컴투스 | [[기업 코인 딥다이브] 컴투스홀딩스, CONX 가격하락에 손상차손 인식 - ](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBJUDJlY0tGeHg0S1BwdFVnTXk1eUpDd1lTR05hNWJTX0liQjhWQ3hRTUE1TFgyc0x4cXZJX2RNalFSTjNxTE5VcTdtcm0zcnFtS3pKeGVNYnQwd2FHNTlRSmJzNnNVdGpX0gFsQVVfeXFMT2FtUmdWcENIOVozMk9UM3l6RllyNFVGa2VRRXBBdHNOS3ZObnBpZDAxQVkxMEpVbkdlMjQwNGFTUWM5N3Q4cWxjcHc1bnNqYm1BYVVBUWhfSkxzOXM0X0JEaTFyTVZ0MGVMRHFQ?oc=5) | intangible-assets | 블로터 |
| 🔵회계이슈 | 게임 | 네오위즈 | [네오위즈, 스웨덴 게임사의 신작 판권 확보 - 디일렉](https://news.google.com/rss/articles/CBMiZkFVX3lxTE5JRkpEbFJnOHlPM1JTVUpuZC1xY2ZIX3NGZ29adkZZQU5fbnlTQUw3aVZ6SVRsOTQ0T2pfT1dmTWVXNlRiMV92aFJmOUIyMmk5LUszVFRoeXQ4dzdsRzZLbWZYWWxCUQ?oc=5) | intangible-assets | 디일렉 |
| 🔵회계이슈 | 엔터 | 에스엠엔터테인먼트 | [SM, 디어유 가치 높게 잡고도 '손실 문턱'…3078억 영업권 부담 - 딜](https://news.google.com/rss/articles/CBMiT0FVX3lxTE1ZTjZVajJKNzNTVGtpQXRMZ0xneVhqbnZLLU4yaWJ2SWRmclV5RkxxOGxrdEF0b1J1TGJTanBERE5WS3RpcUNlYnhfNDJTNzg?oc=5) | intangible-assets | 딜사이트 |
| 🔵회계이슈 | 엔터 | 드림어스컴퍼니 | [콘진원, 국내 온라인 음원 서비스 사업자 5개 사와 업무 협약 체결 - 세계](https://news.google.com/rss/articles/CBMicEFVX3lxTFBQa2hRLW5rTi1fQ3JNc0ZHQXc1eDhTdF9kd1RhcnFvaWE5U25aNklVS1JfOFpBbmdLTjZVVlhKU1Rab2RiUU9aQUFYc2lVOVhhUlFrM2Fab3Y0X1dPRGU3VzhuUDFqZEdlYlhuTzduemPSAXRBVV95cUxNdW0yNUpxRzA0b09nWHBUSlk3eGhDOFZPaV9qblJ5cDVpUXFEendPbVFCQ0xfUXFoUkJLX2haYkx4LWJtdXZpM0VKTWZ2Q29MN1NCN2FkRlN4SEUtbUFocFNPT0EwNVk4SHNVcXJKTy1pVTd5Tw?oc=5) | intangible-assets | 세계문화신문 |
| 🔵회계이슈 | 엔터 | 드림어스컴퍼니 | [드림어스컴퍼니, 음원 유통사 ‘DFSB Kollective’ 지분 100% ](https://news.google.com/rss/articles/CBMiT0FVX3lxTE8wbVpKbktaVnlqRDYxeVdOeW9RTnhkQ002dzhWU2RRZVo4MUVuclhhQkpleHQzZGt1OXZpSUZyVVhLX0VRRVI1elZLVVZyaTA?oc=5) | intangible-assets | 와우테일 |
| 🔵회계이슈 | 엔터 | 드림어스컴퍼니 | [[가요소식] 드림어스컴퍼니, 음원유통사 디에프에스비 콜렉티브 인수 - 연합뉴](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1HXzBrSVdObXBfSzk1MzBjYWhaMVJGWnZsSTlva1hMLW5CY0s4dmV5OEZLNmd1cDE1ZmtzbTZzc0dsUmdwZVlaWDg2SkxRaF9yLTA2ZmRZQkJTTWvSAWBBVV95cUxPYnkxSlZDQXpVOGZpdVM2blc2UVBEcmFMd3dNY1AweWw3ZlRaWlBpMWZkZkNCLTBUNjNzYy13REFZWlc3OEhuMkNCLVk0U09BTnFrTVMydlFsa0VuZ3ZfTlA?oc=5) | intangible-assets | 연합뉴스 |
| 🔵회계이슈 | 엔터 | 드림어스컴퍼니 | [드림어스컴퍼니 통해 DFSB 인수…비마이프렌즈 ‘팬덤·유통·해외’ 밸류체인 ](https://news.google.com/rss/articles/CBMia0FVX3lxTE16LTVTU2JScURjQ1hUY3NObEs1ZjNMMF9QY3hxSWNERkhWRnhwVWsyOUN1MUtSNFJjM3lzOEh5WG9nbVVOMGgwMllwNVlJdE1qMk0yc0IwNFNQXzJ2UmZqZGRGMEQxcVpxSUlR?oc=5) | industry-structure | 라이센스뉴스 |
| 🔵회계이슈 | 엔터 | 드림어스컴퍼니 | [드림어스컴퍼니, 해외 음원 유통사 ‘DFSB 콜렉티브’ 인수 - IT조선](https://news.google.com/rss/articles/CBMicEFVX3lxTFBpVFpTZHFfWFlDZmtZZ2xHYXFVQlRBdFRibUdyNnZLclFNdF9zcXhrMV9LMGlPczZZeG00TElWYmxvLVhFcGVZRlR2aTVrVzRSUll0ckZkWWQyT3BQWVdfS09UR3l5blU5ZEtGRlFIYVjSAXRBVV95cUxPQUtCZGVvaDVfNHNyT1NTY2ZrbHVRRFZmSHpocTFpWlNXd3djQWVVTFdrYzJydUdfZ0ZXMnBQamRRTmZSX2phek9PWkQ2OXRkLU8zU3NzbmVtaVpzNHd3TXBLUWY4U0t3bEhmU0RfNFlKOVNGbQ?oc=5) | intangible-assets | IT조선 |
| 🔵회계이슈 | 엔터 | 큐브엔터 | [[더벨]큐브엔터 소연, 신곡 '퇴사할게여' 주요 음원차트 1위 - 머니투데이](https://news.google.com/rss/articles/CBMiaEFVX3lxTE5vMURKb1JiaGlzRTNyQXpycVZiMjVUTVFxbEM1WFAzVEdfZGtLRGZyTlFSUDZxdkpDZWZ1NklqNnZVVm1qQ3lVNVV3X2NtRDBPbmZZQ2xDbmY1T1ZWLS1sc0Y1SDF1ZjJK0gFuQVVfeXFMTWR5SUNMblBlb0dSUjRfMU1IbWc5OTNxUG1NaHhMTVVVd3dOZ3RxV0JNQUNOREVqLXMzRzV2Y09wNkV3cVI4QWZkSm82TjhqSWtGZk96Z3B6enFERnUxa01IaUFFdzg1UzNLZHR3UVE?oc=5) | intangible-assets | 머니투데이 |
| 🔵회계이슈 | 엔터 | 큐브엔터 | [아이들 소연, ‘퇴사할게여’로 음원차트 1위…“정말 믿기지 않아” - 매일경](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBKNm1lTzZhcXRHY1dQQ2Vqa3ZQVTA0Umd3RjBpOVNjdC13cldpaGN5bHBIaDJWR0VUeWo5S0JGLXdOUDU1RXpycWhma0Jtcmx5Um9j?oc=5) | intangible-assets | 매일경제 |
| 🔵회계이슈 | 미디어 | 스튜디오드래곤 | ['중앙일보 새 주인 후보' CJ, 방송·극장 등 '콘텐츠 밸류체인 완성' -](https://news.google.com/rss/articles/CBMiXEFVX3lxTE52MFREdnZsYm1Ga3E3dzQtcnppUjFmb0tNQzNSVDhkSVFLRG9NbW5abk5RTnlzQmFqeV9FYWUwc0tHNUplYVFVeVFoZGxNVS10QlBOdVFka2t3QVZV?oc=5) | industry-structure | 뉴스핌 |
| 🔵회계이슈 | IT | 이스트소프트 | [[2026 국감] 이준석 "공공기관, 알집 왜 사나"…75억 구매·라이선스 ](https://news.google.com/rss/articles/CBMibkFVX3lxTE5nR1VKZUZ2OGZmMnBtZ210MTEtVGFGRGhyVjhZcVM2NzNHejBhdkZUX2ZnUlNlWDNTdG1yM3BOX3g3NXBfTktsV00wbncya3lnODgwWlBiajFtSlZ2WnZYaWIwSV91N3BCYjJwUURn?oc=5) | intangible-assets | 팝콘뉴스 |
| 🔵회계이슈 | IT | 쿠팡 | [쿠팡풀필먼트서비스, 리스부채 1.7조원..3084억 상환에도 7629억 증가](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9WYjhtT0xRcFBBT0tiQUVFMUdSQjhOMWJsWFRmQ19vMExodnFjZnNxWFk5dWdEaTIzN01vTHJUS1JQcWZVVkN1M0hkdmZSdUhfOHc?oc=5) | ifrs16-lease | 한국정경신문 |
| 🔵회계이슈 | IT | 무신사 | [무신사 뷰티 성수, 개점 한달 만에 방문객 14만명·거래액 18억 - 뉴스핌](https://news.google.com/rss/articles/CBMiXEFVX3lxTE1WQ3RVeXd0WG9ySGoxcmdrYnpFQ3dIRzl3RUVVUXl5V3J2LVRvX1hCYTdmRmdrTEVyYkdDY2tlTVE2WlRUeF9LS3hKTEdER29RdHVjbXZTclpucklQ?oc=5) | platform-cases | 뉴스핌 |
| 🔵회계이슈 | IT | 무신사 | [무신사 뷰티, 홍대·성수 매장 외국인 거래액 3배 ↑ - 뉴스핌](https://news.google.com/rss/articles/CBMiXEFVX3lxTFAzWlFGTHdTSWRNMG1WbnhYZ0RzYnFjQzY3ZklIYWpUTElYakFocndYUnNxcGF2a2VUem9tOWpOM0RWRng2ZDRJQmN1Z04wVlU4QVNxQmtzdHdDcmZK?oc=5) | platform-cases | 뉴스핌 |
| 일반 | 게임 | 넷마블 | [넷마블 '페이트/그랜드 오더', 올해도 AGF 찾는다 - 비즈워치](https://news.google.com/rss/articles/CBMiakFVX3lxTE5reUpVRGVUaHBYUHplZUh0aEFieGhNLXd3dU5oQWk3eE94bnRNSkQ0MTA2NnhudzgyUlg2REc5a1A5QTE0dm42MGdKS1c0N19DUU1PUU5YMmpzZzlldGI1d2sweFZLamE5OWc?oc=5) | - | 비즈워치 |
| 일반 | 게임 | 넷마블 | [넷마블 도쿄, 넥슨·엔씨 일산…3N 서브컬처 신작 경쟁 - 지디넷코리아](https://news.google.com/rss/articles/CBMiVkFVX3lxTE1oNlY4VVd5d3JORzdjalQwb09PTzlORXo2cDlodGJ3MjBNWW9GUldsU3VTejQ4OEFDTUVweFo2NFdEVTdMMFp4eDdJdTRkOHZfc1dDLVh3?oc=5) | - | 지디넷코리아 |
| 일반 | 게임 | 넷마블 | [넷마블문화재단, '2026 나눔 DAY' 개최…바자회 수익금 교육사업에 - ](https://news.google.com/rss/articles/CBMibkFVX3lxTFBMWVhlNzNTR3lfWlRHRGd5R3FVUVd6OHpQQk5FcWtrRGtEV2FINlk2cmticmhpbUFtenBvRXlGdDZCNFRjOFFYcmswdXl4Z01FX0thc0R6MkpucjhrWGczaXlaZjV3Yy13ZmVqYWxR?oc=5) | - | 국제뉴스 |
| 일반 | 게임 | 넷마블 | [메타버스 이어 가상 아이돌도 접는다…넷마블, 게임에 자원 집중 - 뉴스핌](https://news.google.com/rss/articles/CBMiXEFVX3lxTE55U2hFbVhkMHpyQ3ZzUmV0V1Z3Nkp2cTQzVHNHcnVOOGN1bUwzUEwzdC1jdEZzSzJ4OFlRYUNQQmU0czZDVkw2ak5TN05DUk40U0d3UXktSEFza0pn?oc=5) | - | 뉴스핌 |
| 일반 | 게임 | 넷마블 | [넷마블, 카카오그룹과 스테이블코인 생태계 구축 MOU 체결 - 머니투데이](https://news.google.com/rss/articles/CBMiZ0FVX3lxTE5qQWc5WHE5UWMteWxMQV9pRnNZRl9ITFBPNmxndXJTRWxPYkw1N3RGcmN6Ym14VlgwUlAtdVYyRDgtZlNpT3BOcjFKYVUxaEVqNHcyT2ZJX0FJamtkM21zX3NJQzY5RW_SAWxBVV95cUxOaGxTVHV4eHhJb3hfNjkyUnhva25PMmVTcFNSTDRtSGwtamtHMkM3T1hJRmxpUEZZdXdNLWNrelZOMFUxM2FmcE04cTF2NDd5VmJkdTlfTTdyV3ZoaWFFaXJ6SEJUUzQ2cWR3bjg?oc=5) | - | 머니투데이 |
| 일반 | 게임 | 엔씨소프트 | [NC블로그 - NC](https://news.google.com/rss/articles/CBMilwJBVV95cUxOSXlad1lUSGdHU1RNcS1LZVRlYndrR2NTMXhTMElPclB3NzJCOVlGWXlZNEx6aGZIbGI1YkFzb0NRclhpZTdaSXN1Q0l3Y05EeE5ab3dSMGV3X191aDhkaXF0VXpqYmVscjZaaHlEb2ExUDJOYVo4QjNzQUNiaFFzdm1wTllXdkh3b1hVSzlfNTlRR1VieVA5X0N2V2tnbF9mb1hycU9VZmNaU0hPSkJON0R2MWhzMVdMMTJtX3U1X2tXTGVFSzNTcXF2c0NiVEppclNYSjcxbmtBZS1kY1ZqNG82eGNobUJhdk9mUWE5Z2ladzJCWUlTeFRRMElyN25lenVrVWNONEtMbi1CNGpzZzZ1OEJyakE?oc=5) | - | NC |
| 일반 | 게임 | 엔씨소프트 | [엔씨소프트, 리니지M 대규모 업데이트…기사·마법사 개편 - 팍스경제TV](https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBqbHJwc2U3Rmk1VDV5TDlEQ2tkWkJHdUJ6cE5DTmg2ZE50Ump2X25VM0lOQVJKTS1nY1l3REZlSHpkX0dIYTctMVNhVHZnRlNiX2s0MEVhVWhYVGZsdVZ3UFRoTjhsZG8?oc=5) | - | 팍스경제TV |
| 일반 | 게임 | 엔씨소프트 | [[AIx소프트웨이브 2026] 지에스엔씨, 소프트웨이브 2026서 AI 기반](https://news.google.com/rss/articles/CBMiTkFVX3lxTE9Oa2dKZlhGemdjcG40UjA3dDFPSTUyVVFQaF9RZndOb3JMRFpBcmxrSWRxNmxfSEItU2o3OXZPSHNWWlpmc1AtVERuZjhCQQ?oc=5) | - | 전자신문 |
| 일반 | 게임 | 엔씨소프트 | [엔씨소프트 ‘신더시티’, 내년 3월 스팀 글로벌 검증대 오른다 - 굿모닝경제](https://news.google.com/rss/articles/CBMibEFVX3lxTE9LakpKSjY5QnZFck43d2JLeXFIQWRSWTVOc0tURVJLbW5iay1NQ2ctN2RiOC1GRmc0b1hJSEhQSHJLM19KcHJRR2NjYjYzSk9kdUY2cHNaYkhZUTlkRTdNbDlIS3RKRGREOFFITg?oc=5) | - | 굿모닝경제 |
| 일반 | 게임 | 엔씨소프트 | [엔씨소프트 떠난 디셈버앤컴퍼니, 송인성 대표 재신임… 실적 개선 속 흑자 전](https://news.google.com/rss/articles/CBMifkFVX3lxTE5ibFBTZEpOUUl1VEJLLS1hdW9nUkZIOE5YSnhJUUhBY3A1LTZDc1JqNzBQX2ZLekNwNEVfNFN1OFFicl9KM2ZrazFxU0xDU2JmUkphZHFQZnlGOXpwX3JqV1JDMDNsdE5nRjJJSDU3NG5hazVYa0tGbmNfeVhBUQ?oc=5) | - | 비즈한국 |
| 일반 | 게임 | 크래프톤 | [크래프톤, 자체 AI 데이터센터 짓는다…GPU 확보 등 5270억원 투자 -](https://news.google.com/rss/articles/CBMigwFBVV95cUxPYkNCQkpaSjRmakQ0TzNmcFYwYS1KNXJXWnFoT2k4SGY0SS1abXRNV2JseUpDRGVaVkVZcVJ4UXBfcUlQQ2NpOUVFRURUc1BKVkg1X3JCM2dyc1NrY0NTMkJ3NXFBc05VQnloQ09hWExxeHNHNmNhMGhSckZpOTlpeFFjSQ?oc=5) | - | 조선일보 |
| 일반 | 게임 | 크래프톤 | [[단독]크래프톤 산하 게임 허들 심사 '찬바람'..."탈락하면 5인 이하 신](https://news.google.com/rss/articles/CBMiX0FVX3lxTE81eWp1YnlvZ0dRQnNjQkNXZURfeXVKenFpaHdiVWZoZEdjSl9hSWRTWmo5Qkw5QU10QUlFSWFwaHlaYkFWNVZ4bm9YSnFjYlZRWEszOXgtaTJLZVZUWWtN?oc=5) | - | MTN 머니투데이방송 |
| 일반 | 게임 | 크래프톤 | [크래프톤, 독자 거대언어모델 ‘라온-1 미니’ 정식 출시 - 문화일보](https://news.google.com/rss/articles/CBMiUEFVX3lxTE05LVJKbU9CVVBQWFduRU9CMDNmajZNVjlEWWItdzVsenEwNFNmTm9qWnlKUnpqUlVTUmtFcU9hRjRyWVdIVjJGZ0RhYk1hVElp?oc=5) | - | 문화일보 |
| 일반 | 게임 | 크래프톤 | [데이터센터 짓는 크래프톤, NHN과 '동맹'일까 '경쟁'일까 - 비즈워치](https://news.google.com/rss/articles/CBMiakFVX3lxTE1PQnd5cmg3c09jXzVaNFVSTmNOZ1VGT2tsdzdlSGM5QW5uQm96WDdPVzZFQlhkNExhRTBaOFJHSHFmSmJsX2hnVVpCWjh1Tjh2MDFkeExMZlhlcE9vMzNVQ19kdHhvNGF1d1E?oc=5) | - | 비즈워치 |
| 일반 | 게임 | 크래프톤 | [크래프톤, PUBG 첫 오리지널 굿즈 출시 - 뉴스핌](https://news.google.com/rss/articles/CBMiXEFVX3lxTE4wcUpERkFjY2drd3FOeEowbHd3cERvN2RTbklKZVpkTjlhOUUwVFJacEsxNWZSSUQxXzNwNGJub21JcnEtMEFKRXBIQW9maVhUN3FPYk9VNmp4eEtC?oc=5) | - | 뉴스핌 |
| 일반 | 게임 | 펄어비스 | [조용현 개발 PD "펄어비스, '도깨비' 외 신작 3~4종 개발 중" - 아](https://news.google.com/rss/articles/CBMiS0FVX3lxTE9ONkp6cXQwbGZoV2xnX3ZPZ2pEQXN0VE01Vy04bzNFNTdkVDhIcTh0b2ViYnUzVXl2SzBSdDhMU0djRlJ0bVRMQWRUZw?oc=5) | - | 아이뉴스24 |
| 일반 | 게임 | 펄어비스 | [펄어비스 "'도깨비' 외에도 신작 3∼4종 더 준비중" - 연합뉴스](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9KX1MxX2FiNDBJNTRVeC13SU1fUjFsdElpWVZNdjV5a1kzOS1hQ1hXOWs2dFMxMU1LM2Q2Mkkya1lsOU1idnhIbS1La3lqdDI5amVhTWZhYi10b1nSAWBBVV95cUxQZFI1MFRDbmhsaEtZeWd3MnpncjlGMVFWN0pHci1zQmI3SEJFV3ZiR0lSU2xCRHRYbE81MWswQ3BrRUNvWk54dWwyVTVPRmFLS3Faa0tqSWd3R2J5bUpXV0s?oc=5) | - | 연합뉴스 |
| 일반 | 게임 | 펄어비스 | [펄어비스 ‘붉은사막’, 대한민국 게임대상 수상 - YTN](https://news.google.com/rss/articles/CBMiXkFVX3lxTE9jZGQ5Y0NiNXdYM3lOVGRVZ3pwSWZQWDhDOXd5SGttRzJsNWpsRG5lcWQ3SkoxTlBMRHkyNk10ZGhlTzZJT2NoZUw0M3FrNGs4X24wTjdCd1pub0c4M3c?oc=5) | - | YTN |
| 일반 | 게임 | 펄어비스 | [“붉은사막 이후 신작 공백 겹친 펄어비스, ‘도깨비’ 정보 확인 전까지 보수](https://news.google.com/rss/articles/CBMib0FVX3lxTE5sNXdOU2x3VHdObHJOcGhNazV2RUd1SnJuSzd2aVRiaVdoNUo4NDgtYVJYbm1QX0NqNlhqQXJLaGNtbWZtY3VIeVp2Z1gzMkFUTURuMEtFQ0ZxTEFnWHh2SExfcV9BVXNpSHNSbVUtNA?oc=5) | - | 뉴스퀘스트 |
| 일반 | 게임 | 펄어비스 | [펄어비스, '도깨비' 개발 본격화... 차기 신작 3~4종도 준비 - 전자신](https://news.google.com/rss/articles/CBMiTkFVX3lxTE84bUVXRXoyVGliTU5fY1pqSDMyZ3EwMThrWm44a3JDalBYQ0pOYlZ3bTBtZ3JQa2RHRUFjLWp4TUdObjhWUkFGV052ODN6Zw?oc=5) | - | 전자신문 |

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
