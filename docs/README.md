# iiSocialIntegration Documentation

## 테스트 리소스

게시와 검토 테스트는 `resources/test-fixtures/`의 재사용 가능한 미디어를 읽는다.
로컬 TLS 검증 인증서와 키는 테스트 전용이며 실제 계정이나 서비스에 사용하지 않는다.
인증서는 10년 유효 기간으로 생성되었으며 만료 전에 갱신해야 한다. 테스트는
빌드 디렉터리에 미디어·인증서 파일을 남기지 않는다.

이전 소비자 검증 소스, 조사 자료 및 출처를 확인하지 못한 파일은
`resources/.recovery/build-history-20261030/`에 보존한다.

<!-- workspace-docs:document-map:start -->
## Human and agent document map

Markdown is the maintained human source. Agent JSON is a structured, source-traceable projection.

- Document: [`AGENT.md`](../AGENT.md); Agent JSON: [JSON](entrypoints/AGENT.generated.agent.json)
- Document: [`docs/documentation-structure.md`](documentation-structure.md); Agent JSON: [JSON](documentation-structure.generated.agent.json)
- Document: [`docs/DynamicLinking.md`](DynamicLinking.md); Agent JSON: [JSON](DynamicLinking.agent.json)
- Document: [`docs/Execution.md`](Execution.md); Agent JSON: [JSON](Execution.generated.agent.json)
- Document: [`docs/GraphQL.md`](GraphQL.md); Agent JSON: [JSON](GraphQL.agent.json)
- Document: [`docs/License.md`](License.md); Agent JSON: [JSON](License.agent.json)
- Document: [`docs/Migration.md`](Migration.md); Agent JSON: [JSON](Migration.agent.json)
- Document: [`docs/Providers.md`](Providers.md); Agent JSON: [JSON](Providers.generated.agent.json)
- Document: [`docs/README.md`](README.md); Agent JSON: [JSON](README.generated.agent.json)
- Document: [`docs/Review.md`](Review.md); Agent JSON: [JSON](Review.generated.agent.json)
- Document: [`docs/SourceLayout.md`](SourceLayout.md); Agent JSON: [JSON](SourceLayout.agent.json)
- Document: [`docs/UrlImport.md`](UrlImport.md); Agent JSON: [JSON](UrlImport.agent.json)
- Document: [`docs/Verification.md`](Verification.md); Agent JSON: [JSON](Verification.generated.agent.json)
- Document: [`docs/WindowsBuildAndRun.md`](WindowsBuildAndRun.md); Agent JSON: [JSON](WindowsBuildAndRun.generated.agent.json)
- Document: [`docs/YouTube.md`](YouTube.md); Agent JSON: [JSON](YouTube.generated.agent.json)
- Document: [`README.md`](../README.md); Agent JSON: [JSON](entrypoints/README.generated.agent.json)
<!-- workspace-docs:document-map:end -->

---
수정: Codex (GPT-6) · 2026-12-10 00:16 KST · 라이선스 충돌 및 공통 기반 의존성 동기화

## 작성·변경 기록

- 변경: Codex | 2026-12-10T00:16:37+09:00 | 라이선스 충돌 및 공통 기반 의존성 동기화.
