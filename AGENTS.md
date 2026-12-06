# Spec agent instructions

## 작업 전 필수 확인

- 최신 사용자 지시와 이번 작업의 범위·승인을 확인한다.
- 총괄은 준비를 확인하고 지정 담당자에게 넘긴다. 인수한 담당자가 빌드·GUI·검증의 첫 실행을 맡는다.
- 공유 파일은 한 명만 수정한다. 공유 앱·프로필·기기·빌드 자원은 기존 담당의 인계와 잠금을 따른다.
- 유효한 검증 결과를 재사용하고, 이번 변경과 실제 위험에 필요한 검사만 한다.
- 결과와 다음 담당을 기존 이슈에 남긴다. 작업이 끝나면 자원을 반환하고 재생성 가능한 임시 산출물을 정리한다.

This repository owns the public OES, OEX and OED contracts, compatibility policy,
synthetic fixtures and consumer conformance tools. Treat plans and research as
drafts until implementation and checks establish their acceptance criteria.

1. Read README.md, applicable contract documents and task prerequisites before editing.
2. Check branch, remote and working tree; preserve existing edits.
3. Use a `codex/` branch. Keep schemas, examples, validation and documentation in the same change.
4. Avoid build dependencies on operations or private Capture repositories. Consumers must validate public artifacts from this repository alone.
5. Do not require proprietary Capture metadata. Never commit credentials, private artwork, raw datasets or personal information.
6. Keep fixtures synthetic, deterministic and covered by explicit redistribution rights. Hash the exact file bytes; do not equate a rendered image with its source file.
7. Validate both accepted and rejected inputs. JSON Schema validation alone does not establish binary integrity, reference consistency, rights validity or archive safety.
8. Record contract versions and migration behavior. Reject unsupported versions explicitly; do not silently reinterpret them.
9. State tested environments and limitations precisely. No inferred mobile/device support or invented performance measurements.
10. Include checks, consumer impact, remaining work and recovery path in every handoff. Prerequisites and checks must pass before claiming task completion.
