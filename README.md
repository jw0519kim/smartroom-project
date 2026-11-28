# Smart Room
리모컨 → 허브 → 장치(조명·여닫이문·콤비 블라인드), ESP-NOW, ESP-IDF + C++

## 어디에 무엇이 있나
| 폴더 | 내용 | 원본 여부 |
|---|---|---|
| docs/00_spec.md | 확정 사양(지침 최신본) | 사양의 유일한 원본 |
| docs/01_status.md | 현재 단계, 미결 사항 | |
| docs/decisions/ | 결정 기록(ADR), 1건 1파일 | |
| docs/measurements/ | 측정 CSV + 조건 | |
| docs/datasheets/ | PDF + summary.md(핵심값·페이지) | |
| docs/hardware/ | BOM, 전력 예산, 회로도, 핀맵 | |
| docs/learning-notes/ | 학습 노트 | |
| docs/journal.md | 날짜별 작업 일지 | |
| docs/templates/ | 각 문서 양식 | |
| config/ | 핀·임계값 헤더 | 값의 유일한 원본 |
| firmware/ | 공통·장치별 코드 (구조는 5단계에서 확정) | |
| cad/ | 3D 모델 원본과 STL | |
| tools/ | 측정·분석 스크립트(Python) | |

## 값 출처 태그
- `[DS 문서명 p.N]` 데이터시트  - `[M 날짜]` 측정  - `[A]` 가정  - `[E]` 추정
- 코드: `[미검증]` 빌드·실행 전, `[검증 날짜]` 실기 확인 후

## 커밋·태그 규칙
- 단계 승인 시 `git tag stage-N-이름` (예: `stage-1-measure`)
- 커밋 메시지 접두어: `docs:`, `hw:`, `fw(hub):`, `fw(common):`, `cad:`, `meas:`
