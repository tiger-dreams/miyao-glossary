# Miyao Glossary · 미야오 기본 용어집

미야오의 한국어 받아쓰기에 쓸 공개 기본 용어집 데이터입니다. 첫 릴리즈는 특정 업종이나 전공에 치우치지 않는 두 세트로 구성합니다.

| 세트 | 대상 | 예시 |
| --- | --- | --- |
| `office-worker` | 회사원 · 직장인 | 인수인계, 결재, 작업분류체계 |
| `university-student` | 대학생 | 수강 정정, 졸업 요건, 예상 문제 |

[최신 용어집 JSON 받기](https://github.com/tiger-dreams/miyao-glossary/releases/latest/download/miyao-glossary-ko.json) · [릴리즈 기록](https://github.com/tiger-dreams/miyao-glossary/releases)

## 데이터 형식

- `schemaVersion`은 JSON 형식 버전, `version`은 용어집 배포 버전입니다.
- `locale`은 음성 인식 대상 언어입니다. 최초 배포는 `ko-KR`입니다.
- `packs[].terms[]`는 음성 인식에 전달할 표기 힌트입니다. 인식 결과를 강제로 바꾸는 규칙이 아닙니다.
- `manifest.json`은 배포 파일 이름, 버전 및 SHA-256을 담습니다. 특정 버전에 고정하려면 버전별 릴리즈 자산을 사용하세요.

앱 코드, 개인이 추가한 용어, 회의 자료는 이 저장소에 포함하지 않습니다. IT 같은 업종별 용어집과 전공별 세트는 최초 릴리즈 범위에 포함되지 않습니다.

## 개선 제안

용어가 부정확하거나 자주 쓰는 표현이 빠져 있다면 [GitHub Issues](https://github.com/tiger-dreams/miyao-glossary/issues)에 알려주세요. 업무 자료나 개인 정보 대신 공개 가능한 용어와 짧은 예시만 적어주세요.
