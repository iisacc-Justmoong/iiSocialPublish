# iiSocialIntegration

[Windows build and execution](docs/WindowsBuildAndRun.md)

The former `iiSocialPublish` package is now `iiSocialIntegration`. Native destination review, lossless
media grouping, UTF-8 text splitting and sequential reply-chain execution are
available through `Review.h`. See [destination review](docs/Review.md).

`Migration.h` also converts supplied external posts into editable Society draft
objects. Native JSON conversion covers X, Facebook, Instagram, Threads,
Pinterest, Tumblr NPF, Mastodon, LinkedIn and YouTube; an `ExternalPost` adapter
accepts normalized data from any platform. The caller retains source provenance,
converts HTML where needed, registers media, and provides Society asset IDs before
serializing a private draft. See [migration contracts and examples](docs/Migration.md).
The optional `UrlImport.h` API fetches a page, discovers media in its static
DOM, and streams selected assets to an application-owned sink. A host may also
provide a rendered DOM. See [URL discovery and asset retrieval](docs/UrlImport.md).
The SDK does not assign Society authors, register assets, or publish imports.

Qt-free C++23 publishing objects for X, Facebook Pages, Instagram Professional,
Threads, Pinterest, Tumblr, Mastodon, LinkedIn and YouTube. Pixiv and ArtStation have
explicit unsupported objects because no official public publishing contract was
verified. The module does not use private/mobile APIs or browser automation.

`makePublisher(Platform)` returns a provider object implementing the same
`Publisher::publish(Post, Account, Context)` backend interface. Every supported
provider performs its real HTTP publishing protocol through an injectable
`Transport`; the included `CurlTransport` uses libcurl with mandatory TLS
verification. Objects do not contact providers when constructed.

YouTube uses the official Data API v3 `videos.insert` resumable protocol:
metadata POST, streamed video PUT, 308 acknowledgements and bounded recovery
queries within the same upload session. It supports one local video, title,
description, tags, category and public/unlisted/private visibility. See the
[YouTube upload API](docs/YouTube.md) for OAuth setup, C++ usage and acceptance
versus subsequent video processing.

```cpp
#include <iiSocialIntegration/Publishing.h>
using namespace iiSocialIntegration;

Account account;
account.accessToken = obtainUserGrantFromTrustedAccountService();
account.instanceUrl = "https://your-instance.example";
account.scopes = {"write:statuses", "write:media"};
Post post;
post.text = "Created with Dreamscapes";
post.idempotencyKey = "a-stable-application-intent-id";
post.media.push_back({MediaKind::Image, "/absolute/export.png", {},
                      "image/png", "An accessible image description"});
CurlTransport transport;
Context context{transport}; // Run on a backend worker.
auto result = makePublisher(Platform::Mastodon)->publish(post, account, context);
if (result.requiresReconciliation()) {
    // Inspect the provider before attempting another publication.
}
```

The sample's credential function belongs to the consumer; this SDK does not
acquire, persist, refresh or expose account credentials. The caller must provide
a valid **user-context** OAuth access token, verified scopes and explicit
destination. An app-only token is insufficient for publishing. No client secret
or account password belongs in this module. Revocation/refresh remain in the
account service that owns the OAuth grant.

Build and install:

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 4
ctest --test-dir build --output-on-failure
cmake --install build --prefix "$PWD/build/staged-integration"
```

Consumers use `find_package(iiSocialIntegration 0.2 CONFIG REQUIRED)` and
`iiSocialIntegration::iiSocialIntegration`. Existing source consumers can use
the `iiSocialPublish` headers, namespace and CMake package compatibility aliases
when rebuilt against the new installation; binary ABI compatibility is not
promised. Consumers with a hard-coded old installation prefix must point CMake
at the new prefix; an existing old installation does not acquire the new API.
The static native target depends on libcurl 7.68+, libxml2 2.9+ and privately
vendored nlohmann/json 3.12.0; no Qt, Python interpreter or
browser is needed at runtime. Tests additionally use Python/OpenSSL for a
disposable loopback HTTPS server. The package includes third-party licensing.
`./install.sh [prefix]` builds, tests, and installs to the supplied prefix; its
default is `~/.local/SDK/iiSocialIntegration`.

See [provider API contracts](docs/Providers.md),
[execution and failure contracts](docs/Execution.md) and
[verification](docs/Verification.md). Local fixture tests establish request
construction and transport behavior, not successful live publication to any
social account.

The C++23 and Python [GraphQL integration](docs/GraphQL.md) exposes publishing
and caller-selected official social APIs through a bounded in-process GraphQL
bridge. A separate client forwards unmodified documents to a host-configured
GraphQL server. REST-only providers are never presented as native GraphQL
servers; provider permissions and API availability still apply.

## License

SPDX-License-Identifier: Apache-2.0

The iiSDK module in this repository is licensed under the
[Apache License, Version 2.0](LICENSE) (SPDX `Apache-2.0`).
The copyright notice is `Copyright (c) 2026 iisacc`. Attribution for this
distribution is in [NOTICE](NOTICE). The Korean statement of the same policy
is [docs/License.md](docs/License.md).

Third-party and vendored code, libraries, fonts, tools, and model weights
keep their original licenses.

The installed CMake package exposes iiSDKCore Contracts as a public dependency.

## Source header layout

Public headers and implementations live together in responsibility-specific directories under `src/`; see [source layout](docs/SourceLayout.md).
There is no separate authored `include/` tree. Legacy forwarding headers are
provided under `src/Compatibility/`. Generated export headers belong to
`build/`, not to the authored source tree.

Validate this layout from the SDK workspace with
`python3 -B tests/test_source_header_layout.py`. Reconfigure, build, run CTest,
and verify a staged installed consumer after changing source/header paths.

<!-- workspace-docs:readme:start -->
## Documentation entry points

- Human overview: this English `README.md`.
- Agent instructions: [AGENT.md](AGENT.md).
- Human documentation: [documentation index](docs/README.md).
- Structured agent documentation: [agent index](docs/agent-index.json).
<!-- workspace-docs:readme:end -->

---
수정: Codex (GPT-6) · 2026-12-10 00:16 KST · 라이선스 충돌 및 공통 기반 의존성 동기화

## 작성·변경 기록

- 변경: Codex | 2026-12-10T00:16:37+09:00 | 라이선스 충돌 및 공통 기반 의존성 동기화.
