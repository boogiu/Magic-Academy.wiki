# Contributing — 브랜치 & 커밋 규칙
 
---
 
## 브랜치 구조
 
```
main
  └─ develop
       └─ feature/설명
```
 
| 브랜치 | 용도 |
|--------|------|
| `main` | 출시 빌드 전용. 직접 push 금지 |
| `develop` | feature 브랜치들이 머지되는 통합 브랜치 |
| `feature/xxx` | 기능 단위 작업 브랜치 |
 
## 브랜치 네이밍
 
```
feature/phase1-project-setup
feature/phase1-tilemap
feature/phase1-student-movement
feature/phase1-gameclock
feature/phase2-class-system
...
```
 
`feature/phase{번호}-{기능명}` 형식을 따른다.
 
## 작업 흐름
 
```
develop에서 feature 브랜치 생성
      ↓
기능 작업 & 커밋
      ↓
PR 생성 → 본문에 "Closes #이슈번호" 작성
      ↓
develop에 머지
      ↓
연결 이슈 자동 Close → 마일스톤 진행률 갱신
      ↓
feature 브랜치 삭제
```
 
---
 
## 커밋 메시지 규칙
 
### 구조
 
```
type: 작업 내용 (#이슈번호)
```
 
### type 목록
 
| type | 용도 |
|------|------|
| `feat` | 새 기능 추가 |
| `fix` | 버그 수정 |
| `design` | UI/아트 작업 |
| `refactor` | 기능 변화 없이 코드 정리 |
| `docs` | 문서, 주석 |
| `chore` | 설정, 패키지, 에셋 추가 |
 
### 예시
 
```
feat: GameClock 학기 전환 로직 구현 (#5)
feat: NavMesh 2D 학생 이동 목적지 설정 (#4)
fix: 학기 말 이벤트 중복 트리거 수정 (#5)
design: 속도 조절 버튼 UI 배치 (#6)
chore: 2D URP 프로젝트 초기 세팅 (#2)
chore: 탑다운 에셋 임포트 및 Tilemap 팔레트 등록 (#1)
refactor: GameClock 싱글톤 구조 분리 (#5)
docs: GameClock 클래스 주석 추가 (#5)
```
 
### 규칙
 
- `(#이슈번호)` 항상 붙이기 → GitHub에서 커밋이 이슈에 자동 연결됨
- 한 커밋에 한 가지 작업만
---
 
← [Wiki 홈](Home)
