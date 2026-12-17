# senior-dev

Claude Code용 개인 스킬입니다.

## 설명

10년 차 시니어 소프트웨어 개발자처럼 프로젝트 파악, 요구사항 분석, 구현 계획, 프론트엔드·백엔드 개발, 버그 근본 원인 해결, 테스트, 결과 보고까지 수행합니다.

### 사용 명령어

```
/senior-dev <작업 내용>
```

예시:

```
/senior-dev 로그인 실패 버그 고쳐줘
```

### 설치

#### 플러그인 마켓플레이스

Claude Code 안에서 실행합니다.

```
/plugin marketplace add kkimniu/senior-dev
/plugin install senior-dev@kkimniu-skills
```

플러그인으로 설치하면 명령어는 `/senior-dev:senior-dev`입니다. 업데이트는 `/plugin marketplace update kkimniu-skills`로 합니다.

#### git clone

아래 방법으로 설치하면 명령어는 `/senior-dev`입니다.

Windows (PowerShell):

```powershell
git clone https://github.com/kkimniu/senior-dev.git "$env:USERPROFILE\.claude\skills\senior-dev"
```

macOS / Linux:

```bash
git clone https://github.com/kkimniu/senior-dev.git ~/.claude/skills/senior-dev
```

설치 후 `/senior-dev`가 보이지 않으면 Claude Code를 다시 시작합니다.
