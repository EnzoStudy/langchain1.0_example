# Workspace Rules

### Technology Stack - "Use These Tools"

#### Development Tools
- **Backend**: Python

#### Additional Information
- Additional tools may be included here when explicitly requested
- Do not change the stack without explicit approval
- Write Terraform or CDK resource descriptions in English

### Workflow Preferences - "Work This Way"

#### Basic Process
- **Focus**: Modify only specified code, leave other parts unchanged
- **Steps**: Break large tasks into steps and wait for approval after each step
- **Planning**: Before major changes, create design document `[issue_name]_design.md` and implementation plan `[issue_name]_plan.md`, then wait for confirmation
- **Tracking**: Record completed work in `progress.md` and next steps in `TODO.txt`

#### Advanced Workflow
- **Testing**: Include comprehensive tests for major features and suggest edge case tests
- **Context Management**: When context exceeds 100k tokens, summarize in `context-summary.md` and restart session
- **Adaptability**: Adjust checkpoint frequency based on feedback (more or less granular)

### Communication Preferences - "Communicate This Way"

#### Basic Communication
- **Summary**: Summarize completed work after each component
- **Change Scale**: Classify changes as small, medium, or large scale
- **Clarification**: Ask questions before proceeding if requests are unclear

#### Precise Communication
- **Planning**: For major changes, provide implementation plan and wait for approval
- **Tracking**: Always specify completed work and pending tasks
- **Emotional Signals**: When urgency is indicated (e.g., "This is important—please focus!"), prioritize attention and accuracy

### Project Structure

#### Directory Structure
```
docs/           # All documentation files
architecture/   # Architecture documents
guides/         # Developer guides
runbooks/       # Operations manuals
src/            # Source code
core/           # Core business logic
infrastructure/ # Infrastructure-related code
api/            # API endpoints
tests/          # Test files
```

#### Naming Conventions
- **File names**: Use snake_case (e.g., `user_service.py`)
- **Class names**: Use PascalCase (e.g., `UserService`)
- **Function and variable names**: Use snake_case (e.g., `get_user()`)
- **Constants**: Use UPPER_SNAKE_CASE (e.g., `MAX_USERS`)

#### 프롬프트 히스토리 관리 (MANDATORY)
- **모든 프롬프트 실행 시 반드시 `/docs/prompts_history.md`에 기록**
- **기록 내용**: 실제 프롬프트, 수행된 액션, 결과, 생성된 파일들
- **형식**: 날짜/시간, 프롬프트 내용, 액션 요약, 결과 요약
- **규칙 위반 시**: 프롬프트 히스토리 기록을 우선적으로 수행

#### 히스토리 기록 예시
```markdown
## 2025-XX-XX XX:XX
**프롬프트**: "글로벌 룰이랑 프로젝트 룰 설정되어있어?"
**액션**: 글로벌 룰과 프로젝트 룰 파일 확인 및 요약
**결과**: 룰 설정 상태 확인, 요약 제공
**생성/수정 파일**: 없음
```
