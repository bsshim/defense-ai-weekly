# uam-aam (UAM·AAM·eVTOL 주간 동향)

전 세계 **UAM(도심항공교통)·AAM(첨단항공모빌리티)·eVTOL** 관련 기사를 매주 자동 수집·정리하는 서브 프로젝트.
`defense-ai-weekly` repo 안에서 국방 AI 프로젝트와 동일한 파이프라인·근거 원칙을 공유하며 별도 산출물 트리로 운영한다.

## 구조
```
uam-aam/
  context/
    scope.md          수집 스코프·카테고리·검색 쿼리·산출물 스키마 (정본)
  scripts/
    run_weekly.md      클라우드 예약 에이전트 실행 플레이북
    routine_prompt.md  루틴 프롬프트 원본 (루틴 미생성 상태)
  outputs/
    <YYYY-Www>/                주차별 산출물 (파일명에 생성일 포함)
      news_<DATE>.json          기사 목록 (구조화, 항목별 근거·URL)
      briefing_<DATE>.md        분석·근거·출처·한국 UAM 산업 시사점 포함 마크다운 브리핑
      values_<DATE>.json        HWPX 빌더 입력 (아직 미생성)
      briefing_<DATE>.hwpx      풀버전 보고서 (아직 미생성)
```
HWPX 빌더는 repo 루트 `vendor/public-doc-to-hwpx/` 를 국방 AI 프로젝트와 공유한다.

## 카테고리 (5분류)
1. 기체 개발·인증 2. 상용 서비스·버티포트 3. 정책·규제 4. 투자·시장 5. 기술 R&D

## 자동화
- 클라우드 루틴(`trig_01PVcaGJnSFXBkGXD9kAFTxD`)이 매주 일요일 08:00 KST에 `context/scope.md` + `scripts/run_weekly.md` 대로 실행 (국방 AI 루틴 `trig_01R7Ro5nbqss73MrW2TX8cDy` 와 별개, 같은 repo 공유이므로 커밋 전 fetch/pull 필수).
- HWPX 는 repo 루트 `vendor/public-doc-to-hwpx/scripts/build_full.py` 로 빌드.
- 모든 주장은 근거 항목 번호 `[§n]` 로 추적, 브리핑 말미 `## 주요 출처` 에 URL 명시.

## 수집 이력

| 주차 | 생성일 | 창 | 건수 | 산출물 |
|------|--------|-----|------|--------|
| 2026-W52 | 2026-12-27 | 12-21 ~ 12-27 | 4 | [news](outputs/2026-W52/news_2026-12-27.json) · [briefing](outputs/2026-W52/briefing_2026-12-27.md) · [hwpx](outputs/2026-W52/briefing_2026-12-27.hwpx) |
| 2026-W51 | 2026-12-20 | 12-14 ~ 12-20 | 7 | [news](outputs/2026-W51/news_2026-12-20.json) · [briefing](outputs/2026-W51/briefing_2026-12-20.md) · [hwpx](outputs/2026-W51/briefing_2026-12-20.hwpx) |
| 2026-W50 | 2026-12-13 | 12-07 ~ 12-13 | 7 | [news](outputs/2026-W50/news_2026-12-13.json) · [briefing](outputs/2026-W50/briefing_2026-12-13.md) · [hwpx](outputs/2026-W50/briefing_2026-12-13.hwpx) |
| 2026-W49 | 2026-12-06 | 11-30 ~ 12-06 | 5 | [news](outputs/2026-W49/news_2026-12-06.json) · [briefing](outputs/2026-W49/briefing_2026-12-06.md) · [hwpx](outputs/2026-W49/briefing_2026-12-06.hwpx) |
| 2026-W48 | 2026-11-29 | 11-23 ~ 11-29 | 0 | [news](outputs/2026-W48/news_2026-11-29.json) · [briefing](outputs/2026-W48/briefing_2026-11-29.md) · [hwpx](outputs/2026-W48/briefing_2026-11-29.hwpx) |
| 2026-W47 | 2026-11-22 | 11-16 ~ 11-22 | 5 | [news](outputs/2026-W47/news_2026-11-22.json) · [briefing](outputs/2026-W47/briefing_2026-11-22.md) · [hwpx](outputs/2026-W47/briefing_2026-11-22.hwpx) |
| 2026-W46 | 2026-11-15 | 11-09 ~ 11-15 | 5 | [news](outputs/2026-W46/news_2026-11-15.json) · [briefing](outputs/2026-W46/briefing_2026-11-15.md) · [hwpx](outputs/2026-W46/briefing_2026-11-15.hwpx) |
| 2026-W45 | 2026-11-08 | 11-02 ~ 11-08 | 7 | [news](outputs/2026-W45/news_2026-11-08.json) · [briefing](outputs/2026-W45/briefing_2026-11-08.md) · [hwpx](outputs/2026-W45/briefing_2026-11-08.hwpx) |
| 2026-W44 | 2026-11-01 | 10-26 ~ 11-01 | 3 | [news](outputs/2026-W44/news_2026-11-01.json) · [briefing](outputs/2026-W44/briefing_2026-11-01.md) · [hwpx](outputs/2026-W44/briefing_2026-11-01.hwpx) |
| 2026-W43 | 2026-10-24 | 10-18 ~ 10-24 | 5 | [news](outputs/2026-W43/news_2026-10-24.json) · [briefing](outputs/2026-W43/briefing_2026-10-24.md) · [hwpx](outputs/2026-W43/briefing_2026-10-24.hwpx) |
| 2026-W42 | 2026-10-18 | 10-12 ~ 10-18 | 6 | [news](outputs/2026-W42/news_2026-10-18.json) · [briefing](outputs/2026-W42/briefing_2026-10-18.md) · [hwpx](outputs/2026-W42/briefing_2026-10-18.hwpx) |
| 2026-W41 | 2026-10-11 | 10-05 ~ 10-11 | 7 | [news](outputs/2026-W41/news_2026-10-11.json) · [briefing](outputs/2026-W41/briefing_2026-10-11.md) · [hwpx](outputs/2026-W41/briefing_2026-10-11.hwpx) |
| 2026-W40 | 2026-10-04 | 09-28 ~ 10-04 | 6 | [news](outputs/2026-W40/news_2026-10-04.json) · [briefing](outputs/2026-W40/briefing_2026-10-04.md) · [hwpx](outputs/2026-W40/briefing_2026-10-04.hwpx) |
| 2026-W39 | 2026-09-27 | 09-21 ~ 09-27 | 8 | [news](outputs/2026-W39/news_2026-09-27.json) · [briefing](outputs/2026-W39/briefing_2026-09-27.md) · [hwpx](outputs/2026-W39/briefing_2026-09-27.hwpx) |
| 2026-W38 | 2026-09-20 | 09-14 ~ 09-20 | 9 | [news](outputs/2026-W38/news_2026-09-20.json) · [briefing](outputs/2026-W38/briefing_2026-09-20.md) · [hwpx](outputs/2026-W38/briefing_2026-09-20.hwpx) |
| 2026-W38 | 2026-09-17 | 09-11 ~ 09-17 | 8 | [news](outputs/2026-W38/news_2026-09-17.json) · [briefing](outputs/2026-W38/briefing_2026-09-17.md) · [hwpx](outputs/2026-W38/briefing_2026-09-17.hwpx) |
| 2026-W38 | 2026-09-14 | 09-08 ~ 09-14 | 7 | [news](outputs/2026-W38/news_2026-09-14.json) · [briefing](outputs/2026-W38/briefing_2026-09-14.md) · [hwpx](outputs/2026-W38/briefing_2026-09-14.hwpx) |
