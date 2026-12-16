---
paths:
  - "scripts/check_setup.py"
---

# check_setup.py 규칙

- **표준 라이브러리만 쓴다.** venv가 없거나 깨진 상태에서도 돌아야 점검 도구 역할을 한다(SessionStart 훅에서 시스템 python3로 실행).
- Python 3.10 문법까지만, OS별 셸 명령에 의존하지 않는다(Windows에서도 실행 예정).
- API 키 값은 출력하지 않고 있음/없음, 만료일만 보여 준다.
