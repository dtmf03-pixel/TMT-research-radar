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
_최종 갱신: 2026-11-30 13:06 KST_

**수집 현황** — DART 공시 155 · 뉴스 353 · 회계법인 리포트 1

### 📄 DART 공시 (회계 이슈 필터)
_종류별: 실적 72 · 📘정기 54 · 🔴정정 16 · 🟡주요사항 13_

| 종류 | 업종 | 기업 | 일자 | 공시 |
|---|---|---|---|---|
| 🔴정정 | 엔터 | 하이브 | 20261125 | [[기재정정]유상증자결정(종속회사의주요경영사항)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261125800487) |
| 🔴정정 | 엔터 | 하이브 | 20261124 | [[기재정정]타법인주식및출자증권취득결정](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261124801000) |
| 🔴정정 | 엔터 | 하이브 | 20261124 | [[기재정정]타법인주식및출자증권처분결정](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261124800768) |
| 🔴정정 | 게임 | 카카오게임즈 | 20261116 | [[기재정정]타법인주식및출자증권취득결정](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261116901425) |
| 🔴정정 | 게임 | 엔씨소프트 | 20261111 | [[기재정정]연결재무제표기준영업실적등에대한전망(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261111800327) |
| 🔴정정 | IT | 카카오 | 20261105 | [[기재정정]주요사항보고서(회사분할결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261105000098) |
| 🔴정정 | IT | 카카오 | 20261105 | [[기재정정]주요사항보고서(회사합병결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261105000084) |
| 🔴정정 | 미디어 | 엘지헬로비전 | 20261104 | [[첨부정정]연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261104800154) |
| 🔴정정 | IT | 네이버 | 20261103 | [[기재정정]주요사항보고서(유상증자결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261103000311) |
| 🔴정정 | 엔터 | 큐브엔터 | 20261030 | [[기재정정]주요사항보고서(유상증자결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261030000611) |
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
| 🟡주요사항 | IT | 삼성에스디에스 | 20261127 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261127001039) |
| 🟡주요사항 | 미디어 | 제일기획 | 20261124 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261124000020) |
| 🟡주요사항 | 게임 | 더블유게임즈 | 20261110 | [주요사항보고서(타법인주식및출자증권양수결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261110000002) |
| 🟡주요사항 | IT | 카페24 | 20261110 | [주요사항보고서(자기주식취득신탁계약해지결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261110000296) |
| 🟡주요사항 | IT | 카카오 | 20261105 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261105000008) |
| 🟡주요사항 | 게임 | 크래프톤 | 20261103 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261103000268) |
| 🟡주요사항 | 게임 | 네오위즈 | 20261020 | [주요사항보고서(자기주식처분결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261020000323) |
| 🟡주요사항 | 엔터 | 제이와이피엔터테인먼트 | 20261008 | [주요사항보고서(유형자산양수결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261008000381) |
| 🟡주요사항 | IT | 컬리 | 20261002 | [주요사항보고서(주식교환ㆍ이전결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261002000047) |
| 🟡주요사항 | 미디어 | 제일기획 | 20260930 | [주요사항보고서(자기주식취득결정)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20260930000006) |
| 실적 | 게임 | 펄어비스 | 20261112 | [연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261112900686) |
| 실적 | 게임 | 컴투스 | 20261112 | [연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261112900678) |
| 실적 | 게임 | 더블유게임즈 | 20261112 | [영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261112800030) |
| 실적 | 게임 | 더블유게임즈 | 20261112 | [연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261112800026) |
| 실적 | IT | 네이버 | 20261112 | [영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261112800028) |
| 실적 | IT | 네이버 | 20261112 | [연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261112800027) |
| 실적 | 게임 | 엔씨소프트 | 20261111 | [연결재무제표기준영업실적등에대한전망(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261111800334) |
| 실적 | 게임 | 엔씨소프트 | 20261111 | [연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261111800311) |
| 실적 | 게임 | 위메이드플레이 | 20261111 | [연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261111900470) |
| 실적 | 게임 | 위메이드 | 20261111 | [연결재무제표기준영업(잠정)실적(공정공시)](https://dart.fss.or.kr/dsaf001/main.do?rcpNo=20261111900537) |

### 📰 뉴스 모니터링 (🔴 = 감사·재무제표 신호)
_구분: 🔴회계신호 18 · 🔵회계이슈 23 · 일반 312_

| 구분 | 업종 | 기업 | 기사 | 회계토픽 | 출처 |
|---|---|---|---|---|---|
| 🔴회계신호 | 게임 | 넷마블 | [[재무제표 이야기] '정수기 게임' 우려 딛고 넷마블의 ‘황금알’ 된 코웨이](https://news.google.com/rss/articles/CBMibEFVX3lxTE56UWVmcFpXTmhHZm1hanhhWFFjNUljbWpuZndaYUdQckRQTmUzTEtJb3hkU0p2b21jZ1RjSXZhZ0dQc19BRlhkTzFJTlVTM1NtbDB5emxnb1k0MDFQd1JkY3owVVItN3dkZjYzdA?oc=5) | - | 생생비즈플러스 |
| 🔴회계신호 | 게임 | 스마일게이트 | [스마일게이트 'IPO 소송' 2심 돌입…CB 회계처리 공방 - 블로터](https://news.google.com/rss/articles/CBMiaEFVX3lxTE8wR2FkT0VGYmlIWVgxQW1tYW5xQTBFd0ZXMFRsekU5Q0lPRDdLcjF0bVBDd1pITTBxNmllQUtjRmlqVEcyV005d3BKNzl1cDZiVHFSd0U4YmpPazkwNXoxRzQ0Y2F6a3gx0gFsQVVfeXFMTWtiQnFpS1ZBOHVuSWV5amI3VWRFaWdTbUZ4eU1lMWFNVXhFblI1c2U2TkFOV2dWcE5rS0VIQllrc2N1SFRPWjl2eDdOa2hvamhUeWtaVG1vTGw2b2phUWowZndzMXNTNmVBOVFU?oc=5) | - | 블로터 |
| 🔴회계신호 | 게임 | 스마일게이트 | [미래에셋증권·스마일게이트 IPO 소송 2심…‘계약 취지’ vs ‘회계기준’ ](https://news.google.com/rss/articles/CBMia0FVX3lxTE9kVTFRajhxMHdYZ3kwMkczZ3lQa3gxWXlMN0JySnZHbXM1dFlNZVNCN2tyQlRmU1VDdUNhNFA1VjBSYk9zWkhRQmpKNnRmQ0dmdmRRXzY5TUZKNFU1ZnF5TEJHMmw3QlctWHBR?oc=5) | - | 더리브스 |
| 🔴회계신호 | 게임 | 컴투스 | [[재무제표 이야기] 컴투스 명암 엇갈린 10년...미래는 - 생생비즈플러스](https://news.google.com/rss/articles/CBMibEFVX3lxTFBLLTQzb1pZam9pTm5QTXhNc0trU1dDZ25RMnFHQzNqT205STRTbTZ2dDl5TG4zTnhLTy1zczNIcUIwcGtNRm9iUUdNN1YzOXNiTTllXzdFaGRPbndkQkxhb0ZoWjdiMFhBbHloeQ?oc=5) | - | 생생비즈플러스 |
| 🔴회계신호 | 엔터 | 하이브 | [하이브(이재상·352820) 기말 현금 5,349.1억 vs 집계 CB 4,](https://news.google.com/rss/articles/CBMiWkFVX3lxTE54WC1GWF9GVXktamFkWUxHeGpQdFp2UHdpUk10eTE0SWRqdExsaU9MczEtdGIzUlBMclVRUXRCTTFwWkxwb3R2RUdxelR4U05adG5PbFNlOUFRZw?oc=5) | - | 데일리연합 |
| 🔴회계신호 | 엔터 | 하이브 | [의견거절·재무제표 재작성…'암살자(들)' 제작사 하이브미디어코프 회계관리 도](https://news.google.com/rss/articles/CBMiWkFVX3lxTE1Tc1FHRU5CMFp6LUlBcUJkd0FtU195bV9fRGQ2R0NDMjMxWDJ4UW9OTXVRcFRHMzdhSWdiaEVIRkl5WmY5czB3RkJpb0tFdkJHUm5FekFsMzVUdw?oc=5) | - | 블로그 |
| 🔴회계신호 | 미디어 | 콘텐트리중앙 | ["계열사 전반 재무제표 왜곡 의심"… 중앙그룹 피해자들 검사 확대 요구 - ](https://news.google.com/rss/articles/CBMibkFVX3lxTFAyVVZEV2FCZDdpMW12YURXNWIxVGNIdzE0MWoweUFPYUhlbEFHWVFGV2V4WV9uM2U2WDJ1Ri0xb3U0QTlrTVhIaWo3UWRFMTVJSHNvSzlyUjlPV3d1WWNOODg0NFpZSllKOElOekxB0gFzQVVfeXFMTnMzNmJkaFo0LU15RVNMemVtVUpRSVNlblhEV0w3R3BwWXpZNlNrTDM3Q2twSldRYmZ2RHpiWGlpZnppdzRmdThDVzZyaklMcXBiLUx4MDdzSkE5RERob3M3TzBBUnkwUURIU2hMUVR2V0dZUQ?oc=5) | - | 한국일보 |
| 🔴회계신호 | 미디어 | 콘텐트리중앙 | [[단독] JTBC 등 5곳 회계감리 착수…금감원 칼댄다 - SBS Biz](https://news.google.com/rss/articles/CBMiU0FVX3lxTE5BcmF4YUtlQkF5MlZKVTl3clRKN3ZmaWdjbHVmZm11dmVhdko0dDFycE1EdjJhSmJ1WFJmVWJsa2NQdURBV0JtV0I5OTJmQjVEWXc40gFYQVVfeXFMUGJKUnFuN0FlX2J0UHFiYjU0amtueG80c0w3dHVtRlNaS1FabVFOX2hUSFk3Zk93U216cUkzRTY1bE5SbTBHYlFFR2RCVVhXcFptX29hakgwcA?oc=5) | - | SBS Biz |
| 🔴회계신호 | 미디어 | 콘텐트리중앙 | [중앙그룹 채권 피해자들, 금감원에 회계법인 감리 요구..."돌려막기 규명" ](https://news.google.com/rss/articles/CBMiX0FVX3lxTE5wdTRtX0dLQU5xZENjanI3OVRkUTlaZlllQ1JhMEQ2NXVhZ0lxcmdzcXNGN2lmM3BTYUE3bFAwLUQ5QVQyQnZYY090TnRRT3FsWE1wNS14MVRLMGRTWDlB?oc=5) | - | 조세일보 |
| 🔴회계신호 | IT | 네이버 | [제일엠앤에스, 2024년 감사의견 '적정' 정정…상폐 변수 완화 : 네이버 ](https://news.google.com/rss/articles/CBMijwFBVV95cUxNLUpCSXRCd2IzQnpYWVBzWTZPaXdIMTJ4am8yQURBMlZTem44NUh4emZ3cERrMDEzN3N1VkZYbVF1VDZ1eEk3YnIwbjhJTjlJS18xbjBDUjJ5OVdxdW0zcW1ZOXBVWllKR21Ha1FwWVhJaE5HZDBMOWNJbmxEaC16WFBuQ2NZQ20waFp5ekVPYw?oc=5) | - | Naver Blog |
| 🔴회계신호 | IT | 두나무 | [두나무·빗썸 실적 '희비'…가상자산 평가손실 '회계기준'이 좌우해 - 인더스](https://news.google.com/rss/articles/CBMickFVX3lxTFBfTndtNzZCY2tiYk1BWjdCX1EzSnN0ZkVrX1F5WF9oQVVlcE5QOHVQU19QQVNIZkE0T0k0T2RUM3lfREhHY0VLYk9qbnF3T1FRVl9lMVdJRnBsazltSWlyaUYtcEJVZU80Y0lBenFYZ25UQQ?oc=5) | - | 인더스트리뉴스 |
| 🔴회계신호 | IT | 두나무 | [두나무 흑자는 회계기준 덕?...보유코인 하락분 평가손실 미반영 - 금융소비](https://news.google.com/rss/articles/CBMiakFVX3lxTE5VMDZCcHJKdEg2cElfV3VMeGltTkdzamhGcXVCYVVnVE1DeGZOc3BoTlZacTVOakRiRTR2dDlaaG5kbXo3RkJUMkM4T0VhWmVPSkpzRDFpOE5QamZxX3JVeG1qemg5Nm9iNWc?oc=5) | - | 금융소비자뉴스 |
| 🔴회계신호 | IT | 두나무 | [양대 거래소 두나무 흑자·빗썸 적자…회계기준 차이가 갈랐다 - 서울경제TV](https://news.google.com/rss/articles/CBMiZEFVX3lxTE14YzJVYUVpOU4zZXNOa1pUSVNaWDNLcGhHdUpDOXN4cjlhS2dsUVBQQW5qaDJhS2VOcTJEbWxuelhHaExKVEt6UHVjNjJtSFRRTFF0b2wydm9GUVYxY1lCOTI4bkc?oc=5) | - | 서울경제TV |
| 🔴회계신호 | IT | 두나무 | [올해 두나무 흑자·빗썸 적자…"배경엔 회계기준 차이" - CPA뉴스](https://news.google.com/rss/articles/CBMiaEFVX3lxTFBhb0pfTlJhZGpvaGhqaEtfYi16OV9tRWh3OXU0NTJ2clBRa0hLaFNWbkJoZUhPWmlaSVlvZjFWbV9uTk5zeVo3VlNUNnYwQkk4Wm1JUkY5cl8xMHhjM1RsYkYxN25lR2w4?oc=5) | - | CPA뉴스 |
| 🔴회계신호 | IT | 두나무 | [두나무 898억 흑자·빗썸 1102억 적자…가상자산 회계기준 차이가 순손익 ](https://news.google.com/rss/articles/CBMibkFVX3lxTE4xSHVHdlk3dk84N0JydWY3azBtME14WmtRUVprRU5zdWVidGxLYVpneGNZNHZnYlFBT2V6eG9rVS1vX2g3NThNRzZ4cGRuTVVkVks4cHRRa0tqdEk2azNQNTRvUzUtTTZRV2cySERn?oc=5) | - | 폴리뉴스 Polinews |
| 🔴회계신호 | IT | 두나무 | [올해 두나무 흑자·빗썸 적자…"배경엔 회계기준 차이" - 컨슈머타임스](https://news.google.com/rss/articles/CBMiakFVX3lxTE1hamJ6VFNCR3ZnZGt5aDliOTBIaHJKdlRrRlFUUnZjWmdacmgwRE84NUdkemNsRm85eGpOREw3ZHc1alZBQU5DdmxGaEI2dzFuZmNVUFg4SFVOS3FnOW5GVjYxU1dPQ09CcXc?oc=5) | - | 컨슈머타임스 |
| 🔴회계신호 | IT | 무신사 | [[재무제표 이야기] 무신사, 재무제표는 더없이 훌륭한데...문제는 오너리스크](https://news.google.com/rss/articles/CBMibEFVX3lxTE1jV2NfN21Kc29OVUJ6bk92V01SLS1HaDV1SlFkeUlfOFpqMU8taHFXQUJVT1JYNjBkWVpRenpqMzZwUnZ2OExBbTdaTVRrNm5ZWHhwa2pHZTBwM0xnNnc1c2paZTJjY29XdWR1UA?oc=5) | - | 생생비즈플러스 |
| 🔴회계신호 | IT | 컬리 | [[재무제표 이야기] 흑자 전환 컬리...그래도 여전히 '미생(未生)' - 생](https://news.google.com/rss/articles/CBMibEFVX3lxTE1CZHpNRmxVcHB3N3hSazFQYkNJelpma2U0UzVNSjBkcThaNmUxcWlfZGVRWS1STGZzcF9vVVZRb1hfdWdhMEJWRWw4M1RwWjdQM1FGa2tEOXhZdDlaMnZCU0hrV3M0LWd0a0xNcw?oc=5) | - | 생생비즈플러스 |
| 🔵회계이슈 | 게임 | 카카오게임즈 | [“영업손실 263억 카카오게임즈, 라이온하트 1.1조 영업권 손상차손 ‘시한](https://news.google.com/rss/articles/CBMib0FVX3lxTFBDeGEzSXN0UXlWUzgtdGVYYUVidm9wa3BScl9UeHo3Nk1OZHVVRVVFak5sb2hGRU9LNnhyZXZaMWlYZGZVZTA4ak5zd0ZYOE1XdmFZcXAzRVN4Ym5mTkVQN1dyRmN2M1hESUNJZFVCWQ?oc=5) | intangible-assets | 뉴스퀘스트 |
| 🔵회계이슈 | 게임 | 넥슨게임즈 | [넥슨게임즈 적자 쌓이는데 연구개발비는 급증, 박용현 신작 공백에 보릿고개 더](https://news.google.com/rss/articles/CBMic0FVX3lxTFBDdFFJYjZrQ1ZueFYwMi04VW1qeUpaZ3ptNVY1UDczcmRjS1FMWTBIUmFRVEhrbFFIelktV0NuRjFCOExMdzBzblNCeklMTDlYdnRBbjVYcmNuMG5Ha09LdHRoSmQ5bldpSW0zNGUtb0phZGc?oc=5) | intangible-assets | 비즈니스포스트 |
| 🔵회계이슈 | 게임 | 네오위즈 | [네오위즈, 스웨덴 게임사의 신작 판권 확보 - 디일렉](https://news.google.com/rss/articles/CBMiZkFVX3lxTE5JRkpEbFJnOHlPM1JTVUpuZC1xY2ZIX3NGZ29adkZZQU5fbnlTQUw3aVZ6SVRsOTQ0T2pfT1dmTWVXNlRiMV92aFJmOUIyMmk5LUszVFRoeXQ4dzdsRzZLbWZYWWxCUQ?oc=5) | intangible-assets | 디일렉 |
| 🔵회계이슈 | 엔터 | 에스엠엔터테인먼트 | [SM, 디어유 가치 높게 잡고도 '손실 문턱'…3078억 영업권 부담 - 딜](https://news.google.com/rss/articles/CBMiT0FVX3lxTE1ZTjZVajJKNzNTVGtpQXRMZ0xneVhqbnZLLU4yaWJ2SWRmclV5RkxxOGxrdEF0b1J1TGJTanBERE5WS3RpcUNlYnhfNDJTNzg?oc=5) | intangible-assets | 딜사이트 |
| 🔵회계이슈 | 엔터 | 에스엠엔터테인먼트 | [SM 3분기 연결 영업이익 355억원으로 26.4% 감소, 본사 음반·음원 ](https://news.google.com/rss/articles/CBMicEFVX3lxTE9jS094aFd5XzJERkZpSVlrYWhEWUV4RWM4Rkg2NTdldFFBVWdxWkt5Tmc3ZjY0LVJPWmJrckZmQjBmdTROTURxNlk5aFhkcFViUnNZWC1VNlJsd3pURm9UYWdlMmJXZHN6MFE2b0otVDU?oc=5) | intangible-assets | 이슈인사이트 |
| 🔵회계이슈 | 엔터 | 디어유 | [SM, 디어유 가치 높게 잡고도 '손실 문턱'…3078억 영업권 부담 - N](https://news.google.com/rss/articles/CBMijwFBVV95cUxQb0Y5RkQ3X1o4dTNMU3lPT1VrQkhwSk5aSjVmSEZ0ZFFpeXFodUx4ZmVJM2EwNXRGWHJiS3FzRy05MG9QcjFWVEpKbUkwdFdUWEI4c2VPTmU3dy1QeEItclpGSEZTei1UM0dnblBaX3hOaUZmalREY0g3WUlybVhIN01pU19reHJ6X2xWOTJNOA?oc=5) | intangible-assets | Naver Blog |
| 🔵회계이슈 | 엔터 | 드림어스컴퍼니 | [[가요소식] 드림어스컴퍼니, 음원유통사 디에프에스비 콜렉티브 인수 - 스포츠](https://news.google.com/rss/articles/CBMihAFBVV95cUxPVTBBeW9UeUdwdjB5bEpkXzNmZmRvNlJXeW55NjE0WFB0WXhITGpaRE1OanhWU1NQUF9wNXRQLWJwak94VkV0VnVFZURNZHFIV212cXRjc0lzWWwzYURVZzBaR3BDQnR5b1A2LWphU3hSWVdPdUotM0loZVp5d3FVZkx0SlI?oc=5) | intangible-assets | 스포츠조선 |
| 🔵회계이슈 | 엔터 | 드림어스컴퍼니 | [[가요소식] 드림어스컴퍼니, 음원유통사 디에프에스비 콜렉티브 인수 - 연합뉴](https://news.google.com/rss/articles/CBMiW0FVX3lxTE1HXzBrSVdObXBfSzk1MzBjYWhaMVJGWnZsSTlva1hMLW5CY0s4dmV5OEZLNmd1cDE1ZmtzbTZzc0dsUmdwZVlaWDg2SkxRaF9yLTA2ZmRZQkJTTWvSAWBBVV95cUxPYnkxSlZDQXpVOGZpdVM2blc2UVBEcmFMd3dNY1AweWw3ZlRaWlBpMWZkZkNCLTBUNjNzYy13REFZWlc3OEhuMkNCLVk0U09BTnFrTVMydlFsa0VuZ3ZfTlA?oc=5) | intangible-assets | 연합뉴스 |
| 🔵회계이슈 | 엔터 | 드림어스컴퍼니 | [드림어스컴퍼니, 해외 음원 유통사 ‘DFSB 콜렉티브’ 인수 - IT조선](https://news.google.com/rss/articles/CBMicEFVX3lxTFBpVFpTZHFfWFlDZmtZZ2xHYXFVQlRBdFRibUdyNnZLclFNdF9zcXhrMV9LMGlPczZZeG00TElWYmxvLVhFcGVZRlR2aTVrVzRSUll0ckZkWWQyT3BQWVdfS09UR3l5blU5ZEtGRlFIYVjSAXRBVV95cUxPQUtCZGVvaDVfNHNyT1NTY2ZrbHVRRFZmSHpocTFpWlNXd3djQWVVTFdrYzJydUdfZ0ZXMnBQamRRTmZSX2phek9PWkQ2OXRkLU8zU3NzbmVtaVpzNHd3TXBLUWY4U0t3bEhmU0RfNFlKOVNGbQ?oc=5) | intangible-assets | IT조선 |
| 🔵회계이슈 | 엔터 | 와이지엔터테인먼트 | [특징주, 와이지엔터테인먼트-음원/음반 테마 상승세에 6.45% ↑ - 매일경](https://news.google.com/rss/articles/CBMiUkFVX3lxTE5BN3haM0o3WFEzejFQemJTN2c2d08yTExhZkdHaW5tcmlOdlVMc0pHS0JYSllEWXZuVW9rZTNkOWVmSHAxeVlxZFpmZ0NUSy1iMWc?oc=5) | intangible-assets | 매일경제 마켓 |
| 🔵회계이슈 | 엔터 | 큐브엔터 | [아이들 소연, ‘퇴사할게여’로 음원차트 1위…“정말 믿기지 않아” - 매일경](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBKNm1lTzZhcXRHY1dQQ2Vqa3ZQVTA0Umd3RjBpOVNjdC13cldpaGN5bHBIaDJWR0VUeWo5S0JGLXdOUDU1RXpycWhma0Jtcmx5Um9j?oc=5) | intangible-assets | 매일경제 |
| 🔵회계이슈 | 미디어 | 스튜디오드래곤 | ['중앙일보 새 주인 후보' CJ, 방송·극장 등 '콘텐츠 밸류체인 완성' -](https://news.google.com/rss/articles/CBMiXEFVX3lxTE52MFREdnZsYm1Ga3E3dzQtcnppUjFmb0tNQzNSVDhkSVFLRG9NbW5abk5RTnlzQmFqeV9FYWUwc0tHNUplYVFVeVFoZGxNVS10QlBOdVFka2t3QVZV?oc=5) | industry-structure | 뉴스핌 |
| 🔵회계이슈 | 미디어 | 스튜디오드래곤 | ['도깨비', 뮤지컬로 제작된다...라이브러리컴퍼니 판권 계약 체결 [공식] ](https://news.google.com/rss/articles/CBMic0FVX3lxTE1PTF9CWDBtbzZLUXNYZFowekhTbkgtTEhtcERmbWFuMkJGR01fVzRzV1hjYWJyZ1hwOW9JOUZLSDBoYVRzdXljQjdNSnQ2MmQ2N3p2VWhFZXRZNGtxN3V3SkRXLVdqV0VwNEJFenNjcmhRbFXSAXhBVV95cUxNZGJ4X2NuU2xiUDVYTFgtQ1M0Y0VtRVFCM2lzMVJheHZFc2J0eC1IRzRjSWNhNEVRRTZaV2J5aTZOaE8yYU95TERINVVNN1UtVmprRzVPaVhaWVF4SUEtbUpEQlNuREJycGpyZ0UxZWpTdU1mQkZDY1A?oc=5) | intangible-assets | 머니투데이 |
| 🔵회계이슈 | IT | 야놀자 | [야놀자, 3분기 통합거래액 13.8조원 돌파⋯ 조정 EBITDA 26.8% ](https://news.google.com/rss/articles/CBMiWkFVX3lxTE5sT2l6MW41anhnN1p6bHVDYml0cmV0Yk9DUERwa1ZOYWxjT2RBVG9WcDFrQ1dQTnhYUHcxbExyemZlblNwWGtMcDZoclVKRDh5cExvd2pLSlZ4dw?oc=5) | platform-cases | 브릿지경제 |
| 🔵회계이슈 | IT | 쿠팡 | [쿠팡풀필먼트서비스, 리스부채 1.7조원..3084억 상환에도 7629억 증가](https://news.google.com/rss/articles/CBMiUkFVX3lxTE9WYjhtT0xRcFBBT0tiQUVFMUdSQjhOMWJsWFRmQ19vMExodnFjZnNxWFk5dWdEaTIzN01vTHJUS1JQcWZVVkN1M0hkdmZSdUhfOHc?oc=5) | ifrs16-lease | 한국정경신문 |
| 🔵회계이슈 | IT | 무신사 | [[분석] 6년 새 17배 뛴 무신사 계약부채… 급증 구간서 두드러진 ‘선수금](https://news.google.com/rss/articles/CBMibkFVX3lxTFBGSW9pVWhhZlVmU0p5ZjkwSENKYUQxbVBabl9ZNi1CT2ZNUS1zQXBDRHhiUHd5YUJQUXo3bFFnTkNsRW5DWFpyLXpqSWNsNzVFQUEwQTljTFFZc1gyRHYtSUNYMHpPVlFqZ21TbnlB0gFyQVVfeXFMT3FJNmFxLVNraEcxdlFTY1FJWXZjdWd5a3ppZTJLSHppUXhuOEZNVlhHTmhhamRmSFpKN2ZWRUdzWE8wSjRSY0lURGVYTURkdHIzTXFjVVdZck5PdlkwSV9OMnV5Nk5WRmp4OS14MzVVcHpB?oc=5) | ifrs15-revenue | 시사프라임 |
| 🔵회계이슈 | IT | 무신사 | [무신사, 코스피 상장 예심 청구…글로벌 거래액 3조 목표 - FETV](https://news.google.com/rss/articles/CBMiaEFVX3lxTE1UVklJWVBfMlJMYjhCV2ZHLTgxeThycmVKdURrRndORzFoQmRGdGFCemFDRXdTZVB3VjRBd2NrUTFOX29hdnByQk1raXFpQ005YTkxWEw3SDFkSmdPbDhCQ2kzT3RrVHpZ?oc=5) | platform-cases | FETV |
| 🔵회계이슈 | IT | 무신사 | [무신사 글로벌 스토어, 대만 거래액 340%↑…현지 사업 확대 - 주간한국](https://news.google.com/rss/articles/CBMicEFVX3lxTE1IUHF6MkVNbUYxdndZR0R4T1psV3Bvd2tkLTBfdlFfZjFPREJ5WU9nNy1ORkJwSFhDZktEVzJ6ckNfRkQxOHJlOE1qelBGdGFfa0k1bktIMDRBTTVGY2pQWl9wVmpaVzctRlExdkw0dEzSAXRBVV95cUxNS3pXVUJWRVJoMDczcHhaOFBDUS1WQ0RBWTVSdmF5Zk94X3RRN2k5UjRMMmlvZWh3X1ktMWN4R2N6c3F3ZUtpU3U5REk3MHNqTnRJWGlwREgtZnFrVS10Z3RQd1ppeUtfTTcxdUFrbWVuTGxXbg?oc=5) | platform-cases | 주간한국 |
| 🔵회계이슈 | IT | 컬리 | [컬리어스 '파인에비뉴 A동' 매각 자문 완료…누적 거래액 3.2조 돌파 - ](https://news.google.com/rss/articles/CBMickFVX3lxTE5IUlBuUW84Nm5KbnZhbFZBY2ZSMmlReENnR1JhUTZ6c3JIdUhYRVVFSlhWdk1VVVdTQTlPdWRZTVRDandOZnhnTnJGWXAwblBHaG5jUTltcW5aTVF3M3k5RG1UOFZZUUlNY2xvdE0xUVpwQQ?oc=5) | platform-cases | 마켓인 |
| 🔵회계이슈 | IT | 컬리 | [컬리, “김장 대신 완제품 구매”…포장김치 거래액 전년 比 35% 증가 - ](https://news.google.com/rss/articles/CBMiTkFVX3lxTE9yaWR3TnhwdTdDdFJvSjg0cDhCazMtOU5ibjlCeWtmd3pxU2VWOElYTDY5bHVtTlFUbjNaSktHNm1KYUdJV0MzelBJYlZCdw?oc=5) | platform-cases | 전자신문 |
| 일반 | 게임 | 넷마블 | [넷마블, 3분기 영업이익 44.6% 감소…신작 지연에 실적 부진(종합) - ](https://news.google.com/rss/articles/CBMicEFVX3lxTFB0bVplYjYtMzdhek1SLUJIOVd3TllaREN2eHdXSHBIcC01N2dDdTBZNjhuLXQyRHBxeWZZbEs5Si01bXZmS1FESERZMUt5T2czdC1jUmZjUm5oR2RGYXhIUjd3ek5aMnNQbzl6cnFXM3Y?oc=5) | - | 연합인포맥스 |
| 일반 | 게임 | 넷마블 | [내년 신작 13종 쏟아내는 넷마블…"AI로 퍼블리싱 효율화"(종합2보) - ](https://news.google.com/rss/articles/CBMiW0FVX3lxTFBSUk5NZ0tWS2dHLVBjdWpHaUxtTEM3UWg2dTJON3VDdmVSeGEzZGZrcjRqUnJHNWx1R09YaTVQS1E5MzRjMU1TZ1RuS2lUTnBxVXhLajdYbnJPOW_SAWBBVV95cUxQWUgteDVfOGZreVVWYS1JQWRVRW5xWktzNFdQdk5sUzRHYVo4Q2FuMExvalJmLW1wZFJ5WFdUWEtrNXMxa3luVVZfODA4c3p2VDEwNGczcVIyMDJTWksxbUM?oc=5) | - | 연합뉴스 |
| 일반 | 게임 | 넷마블 | [신작 늦어진 넷마블, 3분기 영업이익 44.6% 감소 - 조선일보](https://news.google.com/rss/articles/CBMigwFBVV95cUxQeWpxdlRqUTFxaUlEQk5SbjNic0tOVDVza2ctRUhCOF82NE1TcHplcEpTdTUxMFI0aUlhbjBKV3B4UjJmRUlzX20wdkUxOW5oVG5fMXVCUkk4Nm9HdVZZR2Q1eDl2ZFU0bkRZMmpiczRWUWthWGVObG05VVpmVW9sbjZCVQ?oc=5) | - | 조선일보 |
| 일반 | 게임 | 넷마블 | [방준혁 넷마블 의장, 지스타 2026 현장 방문... 대학·스타트업 게임에 ](https://news.google.com/rss/articles/CBMiTkFVX3lxTFB4UkVfLTN4eFY0cGZCY0pjOVlMY2pGQTVMb2g4M1F6YWRkM1RRc2tsc0JJb2cweF9lcTZTRzNmMFpOenlLcFVDTWlNZkN6UQ?oc=5) | - | 전자신문 |
| 일반 | 게임 | 넷마블 | [넷마블 ‘몬길: STAR DIVE’, 구글플레이 베스트 스토리 게임 수상 -](https://news.google.com/rss/articles/CBMiVkFVX3lxTE40R2NPTXc5ampqa0tGaVh2WXNUd0Z5TnhLWlJUOElVOUE2aGVDSXNFVW9vak5JSkxwZHN6bTFENFNjRG9PZ1BMT29xSjJMcnp1eEdXZElR?oc=5) | - | 지디넷코리아 |
| 일반 | 게임 | 엔씨소프트 | [[기획 | 게임사 AI 전환의 현주소 ③]… 엔씨소프트, 활용 경험·이해도 ](https://news.google.com/rss/articles/CBMibkFVX3lxTE1IQ3Nya3kwYXNobGtWZGxUUHFKVE5vZWgyS09wdmU5YVhlV3hET3BOcVlsdTJQUFp4YVRVYmxWOWVJU29lZlI2WWFHcUhzeFE0TWFRSTVjUHZ0eC1Ma29SN1Z1bzZPck9jc2FISFpn?oc=5) | - | 이코노미톡뉴스 |
| 일반 | 게임 | 엔씨소프트 | [엔씨소프트 〈리니지2M〉, ‘더블 페이백 월드 신서버 데스나이트' 업데이트 ](https://news.google.com/rss/articles/CBMiaEFVX3lxTE1nWjluYlpmSWFKdmpEbzFhOVh5MHhtdkhJbW52Ul9mXzRFbEswUWQwNXVOM1hTNG95T1RxbV9Uel9scXdESUc4bUxteFRiZVBxSDI5d2hfNVpKaXZSWDNFMEdzTENKMUZ3?oc=5) | - | NC |
| 일반 | 게임 | 엔씨소프트 | [엔씨소프트 떠난 디셈버앤컴퍼니, 송인성 대표 재신임… 실적 개선 속 흑자 전](https://news.google.com/rss/articles/CBMifkFVX3lxTE5ibFBTZEpOUUl1VEJLLS1hdW9nUkZIOE5YSnhJUUhBY3A1LTZDc1JqNzBQX2ZLekNwNEVfNFN1OFFicl9KM2ZrazFxU0xDU2JmUkphZHFQZnlGOXpwX3JqV1JDMDNsdE5nRjJJSDU3NG5hazVYa0tGbmNfeVhBUQ?oc=5) | - | 비즈한국 |
| 일반 | 게임 | 엔씨소프트 | [엔씨 박병무 대표 "우리 경쟁력은 MMORPG…AI로 대체할 수 없어" - ](https://news.google.com/rss/articles/CBMiW0FVX3lxTE5LeFRiTlJ6RnZiVXpXT2Z3T0JLMnVMOXhBLW42MUlqZXEwSTNtN0d3S2Zwdmg3Y1pVTEctWWpIV3p2MTVlazVFXzVYM0JfLVJ2TmUwenNVQU05Qk3SAWBBVV95cUxNcGdSc055NFlxczlvMEdBd3RzdGp4a3hOb215M0M0aTh5UG00TjI3V0l4dzM3LVNkSjFSenRmanh4N0RIakxPMFN2RnB4dlpZRkllS2VZUVY1OURLTzRuamY?oc=5) | - | 연합뉴스 |
| 일반 | 게임 | 엔씨소프트 | [엔씨소프트, 리니지M 대규모 업데이트…기사·마법사 개편 - 팍스경제TV](https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBqbHJwc2U3Rmk1VDV5TDlEQ2tkWkJHdUJ6cE5DTmg2ZE50Ump2X25VM0lOQVJKTS1nY1l3REZlSHpkX0dIYTctMVNhVHZnRlNiX2s0MEVhVWhYVGZsdVZ3UFRoTjhsZG8?oc=5) | - | 팍스경제TV |
| 일반 | 게임 | 크래프톤 | [[만나보니] 크래프톤 기대작 '타래: 언바운드' "2027년 출시 변동 없다](https://news.google.com/rss/articles/CBMiW0FVX3lxTE9rZ3pYb3VLdkI3bkJZY2tFVENWNlZqSUFDaW9CQ0dNN3Fxb1M5ZnBKR09FOENaSVg4bWFNSGhoQmYyMENhbFVfd01EMjNvMmlTMERVTU9TZVVVRmvSAWBBVV95cUxQcUZRdGhnNHpRdTYwclF2d01VX0VNZEZrTkZIbUlkM1lVcDFObDJLQnNEb3doQ0VTWkFrckZOcEpHYS1PTzhnRVk2cTV5dkc5RHI5OGFscGRoeEg2SHFHMjE?oc=5) | - | 연합뉴스 |
| 일반 | 게임 | 크래프톤 | [[포토] 크래프톤 '에이지 트위스터' - 전자신문](https://news.google.com/rss/articles/CBMiTkFVX3lxTE5qVVpkdEczaWZmNUwxeHR5UDZSRktlTDJLbEFRRWNCaVFGM1BHOEVZbnI2ZEduMlFKdEgzSEdGUU13N0dRN2NBWktXRGU4dw?oc=5) | - | 전자신문 |
| 일반 | 게임 | 크래프톤 | [[지스타2026]얽히고 설킨 업보 푼다…크래프톤 '타래' 출격 - 비즈워치](https://news.google.com/rss/articles/CBMiakFVX3lxTE5CaGVyVUNxSkc3bTdIeEZDV2xyeHBwcXBiaHhwQUpZdE1SdjJPYUI2RnV3eHJhSE9mR190YzRQUWdnbUNRS3ZRM2Flc3lnWEVqel9zb2lhamphODVNTnpjLXREa19PTExLQ3c?oc=5) | - | 비즈워치 |
| 일반 | 게임 | 크래프톤 | ["아이브 올까?"…크래프톤 지스타 부스, 신작 시연에 팬 체험까지 '북적' ](https://news.google.com/rss/articles/CBMiVkFVX3lxTE1mYWJCMnR4V3FIX1M4dUhiYzBjRUVyMnRaTU1OUkhYZHE3TWRrbDhNQ2lIcnhzZEhrZFVnQjBBRWhVWjVjNFRUd3NhbkJ4N2JNRDhZVnV3?oc=5) | - | 지디넷코리아 |
| 일반 | 게임 | 크래프톤 | [[지스타 2026] 아이브의 핑크빛 저택 옆 검붉은 판타지…크래프톤 부스 '](https://news.google.com/rss/articles/CBMiT0FVX3lxTE5Zb1laX3o4dFl1VmJfZHZsclhTSXNYc0ZHd09CeEwxTkVqY2lWbFdBUDlTcmhPYVNkTFV2ZlBCTXBPZmZsM3BfTHB4WVRPbmM?oc=5) | - | 딜사이트 |
| 일반 | 게임 | 펄어비스 | [펄어비스, '붉은사막' 3분기에 68만장 판매…차기작 '도깨비' 내후년 출시](https://news.google.com/rss/articles/CBMiZkFVX3lxTE5hSWxzT3NBLWdJVExITjFlVy01WkxsSTkyWnV0dkU3aG16V2xka3h6VFB1Q252Q0ZWUXMwNFBtMjJpOFBnaGVUWXVxMWJNNjV3VXNReXBoSk12XzZOYlY5Nmt6U2tmZw?oc=5) | - | 디일렉 |
| 일반 | 게임 | 펄어비스 | [펄어비스 ‘붉은사막’, 대한민국 게임대상 수상 - YTN](https://news.google.com/rss/articles/CBMiXkFVX3lxTE9jZGQ5Y0NiNXdYM3lOVGRVZ3pwSWZQWDhDOXd5SGttRzJsNWpsRG5lcWQ3SkoxTlBMRHkyNk10ZGhlTzZJT2NoZUw0M3FrNGs4X24wTjdCd1pub0c4M3c?oc=5) | - | YTN |
| 일반 | 게임 | 펄어비스 | ['붉은사막' 역대 최다 8관왕…펄어비스, 8년 만에 대상 - 비즈워치](https://news.google.com/rss/articles/CBMiakFVX3lxTFA4dDZVTnh6ZmY2Q1AyQTBMMUpTVUdSXy1sX2tNZWcwUWQ0VWNmamJ4ZDFlbHdjdkozTlZuMTNTTEk5eHQ4dmwzSEs4S3lLZWdIU3o0cDl6VXBBbThSY21WVGFrVVptRFc2LVE?oc=5) | - | 비즈워치 |
| 일반 | 게임 | 펄어비스 | [펄어비스 '붉은사막', 2026 대한민국 게임대상 석권…역대 최다 8관왕 -](https://news.google.com/rss/articles/CBMiTkFVX3lxTE4wZjRSRk9tRnprQ1RjN3lzVFd5aEJIT0gxeTNwREl2LWpMYjFzaGhpaXNVczdwRm9GM2Y3aW9UQzM3UVZ0YmFkRmJkbkVTUQ?oc=5) | - | 전자신문 |
| 일반 | 게임 | 펄어비스 | [펄어비스 '붉은사막', 대한민국 게임대상 8관왕‥역대 최다 - MBC 뉴스](https://news.google.com/rss/articles/CBMid0FVX3lxTE80TDZENjVfcWozb3lmbk1vS0VPMWw1bS0yZnBYeTBkRk81MjI3Z0ZVaHIyUENHOTJ2dG50WUxUZm9OUU5yZy0wTzN0bWZvNVJSMlJCQ0lrM0t6QzhZbDJwY1c1TnRudS1rOXBPdXB0MW5uS0ZLM1Bn0gF3QVVfeXFMTWZtSFdTaUZGcGJDN0hKVVZla1h0UGxXU01vTGxDUGhsZlQ5Q21VRnNoNFZWTW5wTWZoV3FDSWlqTjZWRGM2RlRxUml4OUlqS0tSTW5HWlVxa2djLVRQVlluanNMbE9JRi16MEFHc3JvUUtTV0hjaEE?oc=5) | - | MBC 뉴스 |

### 🏢 회계법인 산업 리포트
**최근 수집된 발간물**

| 법인 | 리포트 |
|---|---|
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
