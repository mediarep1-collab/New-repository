# New-repository — 톤28 리포트 자동화

톤28(Toun28) 네이버 SA/GFA 데일리 리포트를 자동으로 작성하기 위한 저장소.

## 워크플로: rd 업데이트

매일 RD(스프레드시트)를 업데이트한 뒤 **"rd 업데이트"** 를 트리거하면
`.claude/skills/rd-update` 스킬이 실행되어 확정 양식으로 데일리 리포트를 자동 작성한다.

- 스킬 정의: `.claude/skills/rd-update/SKILL.md`
- 대상 스프레드시트, 컬럼 매핑, 계산 규칙(매체+GA 합산 Total 기준), 출력 양식이 스킬에 문서화되어 있음.
- 효율화: 전체 데이터를 읽지 않고 **리포트 대상일·직전일·전주 동요일 3개 날짜만** 읽는다.

## 디렉터리
- `.claude/skills/rd-update/SKILL.md` — 리포트 자동화 스킬
- `reports/` — 생성된 리포트 보관
