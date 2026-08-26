---
name: handoff
description: 현재 Agent가 요청과 대화의 처리 책임을 알맞은 전문 Agent에게 넘겨야 할 때 사용합니다.
---

# Handoff Skill

1. 요청의 전문 영역과 필수 입력을 확인합니다.
2. 넘길 전문 Agent와 Handoff 이유를 정합니다.
3. 필요한 Context만 전달하고 민감 정보는 제외합니다.
4. 공통 금지 행동과 사람 확인 정책을 함께 전달합니다.
5. 전문 Agent가 이후 처리와 사용자 응답을 책임하도록 표시합니다.
6. 담당이 불명확하면 `needs_input`, 고위험 행동이면 `human_review`로 끝냅니다.
