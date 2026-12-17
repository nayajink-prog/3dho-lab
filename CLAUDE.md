# 3dho-lab (투자자산운용사 공부 앱) 작업 메모
- 버전 표기는 화면과 코드(sw.js 캐시값 포함)를 같이 올린다.

## 개발 도구 (12/17 개발실, 팀 설치분에서 가져옴)
- 커밋 검사 훅 `.claude/hooks/guard_commit.py` Rev1.0: 커밋에 휴대폰·주민번호·Gmail·API 키·Apps Script/시트 주소·카드번호 형식이나 xlsx·csv·pdf가 새로 들어가면 막는다. 이름은 저장소에 적지 않고 환경 변수 FAMILY_GUARD_WORDS로만. 끄기 = `.claude/settings.json` hooks 삭제.
- 스킬 `diagnosing-bugs`(원인 모를 오류: 재현 명령 → 가설 3~5개 → 하나씩), `prototype`(화면 A/B안을 버릴 코드로 먼저 보여 주기). MIT, mattpocock/skills 61703f8.
- 에이전트 `blind-reviewer`: 내기 전에 결과물 경로와 원래 요청 한 줄만 주고 맥락 없이 다시 보게 한다.
