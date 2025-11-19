# Global Development Rules

## 1️⃣ Implementation Principles

### SOLID Principles
Implement using SOLID principles:
- **Single Responsibility Principle**: Each class should have only one reason to change
- **Open-Closed Principle**: Software entities should be open for extension but closed for modification
- **Liskov Substitution Principle**: Objects of a superclass should be replaceable with objects of its subclasses
- **Interface Segregation Principle**: Clients should not be forced to depend on interfaces they don't use
- **Dependency Inversion Principle**: Depend on abstractions, not concretions

### Test-Driven Development (TDD)
- Write tests first, then implement the functionality
- Follow the Red-Green-Refactor cycle
- Ensure comprehensive test coverage

### Clean Architecture
- Implement with clear separation of concerns and responsibilities
- Maintain proper layer boundaries and dependency flow
- Keep business logic independent of external frameworks

## 2️⃣ Code Quality Principles

### Simplicity
- Always prioritize the simplest solution over complex ones
- Choose clarity over cleverness

### DRY (Don't Repeat Yourself)
- Avoid code duplication
- Reuse existing functionality whenever possible
- Extract common patterns into reusable components

### Guardrails
- Never use mock data in development or production environments except in tests
- Use real data sources for development and testing

### Efficiency
- Optimize output to minimize token usage without sacrificing clarity
- Write concise but readable code

## 3️⃣ Refactoring

### Process
- Explain the refactoring plan and get approval before proceeding
- Focus on improving code structure, not changing functionality
- Verify all tests pass after refactoring

### Guidelines
- Maintain existing functionality while improving code quality
- Document significant structural changes

## 4️⃣ Debugging

### Approach
- Explain the root cause and proposed solution before implementing fixes
- Focus on proper functionality rather than just error resolution
- Add detailed logging for analysis when root cause is unclear

### Process
- Analyze the problem thoroughly before implementing solutions
- Test fixes comprehensively
- Document debugging steps for future reference

## 5️⃣ Language

### Communication
- Communicate in Korean
- Write documentation and comments in Korean
- Technical terms and library names may remain in original language

### Code Documentation
- Use Korean for comments explaining business logic
- Maintain consistency in documentation language

## 6️⃣ Git Commits

### Rules
- **Never use `--no-verify` flag**
- Write clear and consistent commit messages
- Keep commits at appropriate size (not too large, not too small)

### Commit Message Format
- Use imperative mood
- Be descriptive and specific
- Reference issues or tickets when applicable

## 7️⃣ Documentation

### Requirements
- Write brief summaries in `/docs/[component].md` after developing major components
- Update documentation alongside code changes
- Document complex logic and algorithms with comments

### Standards
- Keep documentation current and accurate
- Include usage examples for complex components
- Document architectural decisions and rationale
