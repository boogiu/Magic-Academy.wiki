# Magic Academy Wiki

> "건물을 경영하는 것이 아니라, 사람을 선택하고 그 결과를 감당한다."

Magic Academy는 폐교 위기의 마법학교를 맡은 교장이 되어 학생을 선발하고 수업과 교사를 배정하며 학교를 운영하는 데스크형 2D 경영 시뮬레이션입니다. 이 위키는 게임의 시스템 설계와 설계 결정 근거를 정리하는 공간입니다.

## 위키 사용 안내

각 시스템 페이지는 두 부분으로 구성됩니다.

- **시스템 설명** — 무엇을, 어떻게 작동하는지
- **설계 결정** — 왜 그렇게 결정했는지, 어떤 대안을 검토했는지

프로젝트 개요와 개발 로드맵은 [README](https://github.com/boogiu/Magic-Academy)를 참고해 주세요. 이 위키는 시스템 설계 문서로만 사용합니다.

## 문서 목록

### 프로젝트 개요

- [기획 변경 기록](Design-Change-Log) — 초기 탑다운 기획에서 데스크형 구조로 재설계한 배경과 근거
- [핵심 게임 루프](Core-Game-Loop) — 하루 단위 3페이즈 진행 구조와 행동력 경제
- [프로토타입 범위](Prototype-Scope) — 최초 검증 사이클의 구현 범위와 목표

### 시스템 설계

- [학생 시스템](Student-System) *(작성 예정)*
- [교사 및 수업 시스템](Teacher-and-Course-System) *(작성 예정)*
- [사건 시스템](Encounter-System) *(작성 예정)*
- [졸업생 시스템](Graduate-System) *(작성 예정)*
- [외부 조직 및 라이벌 학교](Organizations-and-Rival-School) *(작성 예정)*

## 컨셉 이미지
![메인 컨셉](images/MainConcept.png)
![보고서 컨셉](images/ReportConcept.png)

## 문서화 원칙

- 각 페이지는 구현 이전이 아니라 **구현과 함께 채워집니다**. 실제 구현 없이 미리 확정된 문서는 대부분 다시 고쳐야 하기 때문입니다.
- 설계 결정은 **채택한 안**과 **검토했으나 채택하지 않은 안**을 함께 기록합니다. 근거 없는 결정은 나중에 되돌아왔을 때 판단이 어렵습니다.
- 시스템 간 상호작용은 각 시스템 페이지가 아니라 별도 문서 또는 [핵심 게임 루프](Core-Game-Loop) 페이지에서 다룹니다.

**개발 문서**
 
- [네이밍 컨벤션](https://github.com/boogiu/Magic-Academy/tree/develop_project.v2/docs/naming-convention.md)

