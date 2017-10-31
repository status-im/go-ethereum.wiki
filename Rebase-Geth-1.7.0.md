****Branch****: [status/1.7.0-stable](https://github.com/status-im/go-ethereum/tree/status/1.7.0-stable)

### List of commits

****Commit status values****:
- ✅ - commited
- ❌ - not needed
- ⚠️ - to investigate

|SHA|Comment|Status|Comments|
|---|-------|------|--------|
|[5f08767](https://github.com/status-im/go-ethereum/commit/5f0876740653a64f6dbfcdf75ae4c66de8f84f2d)|whisper v2; key management methods; WhisperEnabled flag|❌|skipped as we support Whisper V5 only|
|[e976b1e](https://github.com/status-im/go-ethereum/commit/e976b1e007821a7de5cd99d02c778f57d16ccbaf)|accounts: support for extended/HD Keys|✅|`ImportExtendedKey` found in status-go|
|[b939a56](https://github.com/status-im/go-ethereum/commit/b939a561e547c6815d302ade11812c069f3e3cbb)|internal, eth, les: StatusBackend introduced|✅|most of the code is not needed as we removed the transaction queue|
|[6a653d5](https://github.com/status-im/go-ethereum/commit/6a653d5bab42abf2ab941bed9945e898ecc2b8ac)|light: fix txpool signer|❌|not needed, it's fixed in upstream|
|[f8e4d3a](https://github.com/status-im/go-ethereum/commit/f8e4d3a994c9ebaa5dd655701eeb7786048591f4)|swarm: fixes to run swarm w/i Status node|❌|not needed; we will revise swarm in the future milestones|
|[454faf1](https://github.com/status-im/go-ethereum/commit/454faf1afe4c5d8f1be7adcf1a87aca299957d5c)|whisper: ver.5 adapted for status-go|✅|required|
|[33c54bf](https://github.com/status-im/go-ethereum/commit/33c54bf6467716749cf89f82b0aa3038bbf60ccf)|status: better in-code documentation|✅|required but be careful as some methods in StatusBackend does not exist anymore|
|[c7eb4dd](https://github.com/status-im/go-ethereum/commit/c7eb4ddff7b27968d7c75af1c3f09d2db6ab0e54)|build, containers: geth, swarm, wnode|✅|may be required|
|[b01495a](https://github.com/status-im/go-ethereum/commit/b01495a6282574055b606052648025c616b88955)|light: CHT root updated|❌|outdated, not needed|
|[433ab1](https://github.com/status-im/go-ethereum/commit/433ab1ce49e82cd8c5183b5e8b8894224b3f4a33)|whisper: push notification service|✅|needed but might be outdated by newer code|
|[887d500](https://github.com/status-im/go-ethereum/commit/887d500f19d8a6ce9cd4ee679567db52e41cd141)|status: refactoring (linters added on status-go side)|❌|not needed, outdated|
|[a81a39e](https://github.com/status-im/go-ethereum/commit/a81a39e811736112bd154a693486d7f2617255ec)|rebase fixes|✅|needed|
|[7b9e516](https://github.com/status-im/go-ethereum/commit/7b9e51673392cb3f371a97732ec5d21917957ef5)|containers: geth:dev updated to 0.9.7|✅|needed|
|[fa1a75a](https://github.com/status-im/go-ethereum/commit/fa1a75a2d66f2445d463f04a450f2bd0a0c29585)|les: WriteTrustedCht method exposed|✅|needed|
|[0c9fcd1](https://github.com/status-im/go-ethereum/commit/0c9fcd136a853cfa7f97ad98b29f529af8468356)|txqueue: fix deadlock on enqueue|❌|not needed; txqueue got removed|
|[1c06c68](https://github.com/status-im/go-ethereum/commit/1c06c68933cf23c8226d0cf5650a9b97ff3c03c6)|node: expose in-proc server (for CallRPC)|❌|not needed|
|[f533a48](https://github.com/status-im/go-ethereum/commit/f533a488e42fecc85b6b48b1cc56ce502ff9792a)|txqueue: make sure that panics are logged|❌|not needed|
|[80fcb22](https://github.com/status-im/go-ethereum/commit/80fcb222a213a33869ebbfdb8585c086fc0e8ccf)|rebase: fixes after rebasing 1.6.7|❌|not needed|
|[82b369136](https://github.com/status-im/go-ethereum/commit/82b369136bd4ba66c2a550244db5521d79ffe006)| whisper v5; Add DeliveryServer|✅|Allows tracking of message delivery state
|[198930](https://github.com/status-im/go-ethereum/commit/198930dbcf98370ab5ded87088579817ebd7ca06)| whisper v5; Fixed logic issue with delivery message method|✅|Fixes `traceDelivery` method bug
|[05ba0b](https://github.com/status-im/go-ethereum/commit/05ba0b314e0e11bc6339087798cb5cbe13ba618c)| whisper v5; Add timestamp to MessateState|✅|Adds timestamps for message delivery notifications