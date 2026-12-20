# Validation status: 3.4.1 release candidate

## Reported in release-candidate testing

| Area | Result | Scope |
| --- | --- | --- |
| Request routing | 2,079 automated checks passed. | Test harness; not a native interface test. |
| PDF revision and restore | The first page remained unchanged, the second got shorter, and restoring returned the original PDF bytes. | Actual exported files checked with an independent reader; test documents, not customer data. |
| Web research | On a 20-question supplemental set, Micro and Light each had 13 direct responses, one partial, one clarification and five without sufficient evidence. | A single evaluation set, not a general accuracy claim. The direct responses came from source processing without a model call. |

## Before public distribution

- Extract the candidate package and reproduce the build from the documented toolchain.
- Run a clean install, first launch and upgrade on Apple silicon and on the target Intel/Ventura Mac. Check the bundled model runtime, local chat, sourced Web research, document export and preservation of local data.
- Sign and notarize the final installer. Download the exact candidate from its intended HTTPS host, verify integrity, and open it normally on both Mac configurations.
- Document the confirmed support matrix and any known limitations before publishing a download.

The compatibility, performance and download labels should follow the completed tests, not precede them.
