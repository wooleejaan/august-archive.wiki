### forcing eslint through husky

```
0. `chmod +x .husky/pre-commit` 명령어 실행 (.husky/pre-commit에 실행 권한 부여)
1. node_modules 폴더 삭제 후 다시 npm install
2. npx prettier --write .
3. npm run lint
```

---

### default commit convention

```
feat: 새로운 기능 관련
fix: 버그 수정 관련
perf: 성능 개선 관련
refactor: 리팩토링 관련
docs: 문서 작성 관련
test: 테스트 관련
chore: 패키지 및 기타 관련
design: css 등 ui 관련
style: 코드 포맷팅 등 코드 의미에 영향 주지 않는
```