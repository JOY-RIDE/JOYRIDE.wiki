## Git

### 브랜치 전략

#### Git Flow

| 브랜치 종류 | 설명 |
| --- | --- |
| `main` | 배포 코드 관리 브랜치 |
| `develop` | 배포 이전 통합 브랜치 |
| `feature` | 기능 개발 브랜치 |
| `fix` | 버그 수정 브랜치 |
| `hotfix` | 긴급한 버그 수정 브랜치 |

![Git Flow](https://user-images.githubusercontent.com/78777461/183014551-24e1c15b-d1d9-4f62-9c73-464fbbd662c0.png)

### 브랜치 네이밍 컨벤션

> 브랜치종류/#이슈번호

ex) `feature/#1`, `fix/#2`

<br>

### 커밋 메시지 컨벤션

> 태그명: 메시지

ex) `feat: 로그아웃 기능 구현`

| 태그명 | 설명 |
| --- | --- |
| `feat` | 기능 구현 |
| `fix` | 버그/오타 수정 |
| `hotfix` | 긴급한 버그 수정 |
| `design` | CSS 등 UI 디자인 변경 |
| `style` | 코드 포맷팅/세미콜론 누락 등 코드 변경이 없는 경우 |
| `refactor` | 코드 리팩토링 |
| `rename` | 파일/폴더명을 수정하거나 옮기는 경우 |
| `docs` | 문서 작업 |
| `test`  | 테스트 코드 추가 |
| `chore`  | 라이브러리 설치 등 기타 작업 |

<br>

## 코드 컨벤션

### Frontend

참고: [Airbnb React/JSX Style Guide](https://github.com/apple77y/javascript/tree/master/react)

### Backend