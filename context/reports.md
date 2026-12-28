# Prior disclosures and reports

This catalogue locates source documents. Engagement decisions and their levels remain in [statements.json](statements.json); known-status standards are in [judging guidelines §3.3](judging-guidelines.md#33-known). Historical report severity labels are distinct from the [engagement severity definitions](severity-set.json), under [guidelines §2](judging-guidelines.md#2-order-of-authority).

## Transit (Terminal)

[Sherlock collaborative audit — original PDF](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf>) · [unchanged supplied Markdown](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.md>)

The report identifies audited commit f2994306200f7fde2fbc9462a7349e849d057eea. The current-revision cross-reference is in [protocol documentation §5, Previous Audits](AUDIT_ENGINE_FINAL_PAXOS.md#5-previous-audits). That section also contains the supplied Pashov audit references; a standalone Pashov report is not present. The separate disclosure is in [§6.2, Known Issues](AUDIT_ENGINE_FINAL_PAXOS.md#62-known-issues-will-not-be-fixed).

The following labels and page ranges are from the collaborative report. They locate its complete root cause, path and impact descriptions.

| Report issue | Source heading | Report status | PDF pages |
| --- | --- | --- | --- |
| M-1 | Facilitated fee transfers can silently move zero tokens and grief solver's CCIP bridge fees | RE-SOLVED | [5–6](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=5>) |
| M-2 | Messages from spokes revert during large Ethereum gas spikes due to CCIP's fee cap | RESOLVED | [7–8](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=7>) |
| L-1 | Freezing DelayedSettlementSwapConductor locks escrowed funds for 48 hours and forces honest collateralized users to forfeit collateral | ACKNOWLEDGED | [9–10](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=9>) |
| L-2 | Unbounded permit gas forwarding lets EIP-7702 depositors grief solver facilitate batches and drain solver ETH | ACKNOWLEDGED | [11–13](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=11>) |
| L-3 | Turnstile._dispatchGeneric omits a source-chain deadline check and burns CCIP bridge fees on already-expired spoke actions | RESOLVED | [14–15](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=14>) |
| L-4 | Per-fill collateral rounding in DelayedSettlementSwapConductor reverts settlement for users funding exact 1% collateral | ACKNOWLEDGED | [16–17](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=16>) |
| L-5 | Turnstile.quote encodes msg.sender instead of action.owner for Deposit and Generic actions | RE-SOLVED | [18–19](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=18>) |
| L-6 | TransitDeployLib maps Depot.advanceEpoch to Roles.CONDUCTOR without granting ADMIN access, preventing admin epoch advances alongside rule changes | RESOLVED | [20–21](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=20>) |
| L-7 | 15-block finality on the spokes allows un-backed hub credit after a reorg | ACKNOWLEDGED | [22–23](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=22>) |
| L-8 | Order with partiallyFillable = false can end up partly swapped in DelayedSettlementSwapConductor | ACKNOWLEDGED | [24–25](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=24>) |
| L-9 | Changing requestedFinality takes 48 hours, even when a CCIP lane rejects every send | ACKNOWLEDGED | [26–27](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=26>) |
| L-10 | reclaim takes collateral even when a freeze caused the missed repayment | ACKNOWLEDGED | [28–29](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=28>) |
| L-11 | A Turnstile pause blocks order cancellations from spokes, but not fills | ACKNOWLEDGED | [30](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=30>) |
| L-12 | Splitting a collateralized order into many matches multiplies a spoke owner's bridge fees | RESOLVED | [31–32](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=31>) |
| L-13 | Missing source check on Withdrawal messages and one-to-one check in setPeer | ACKNOWLEDGED | [33–34](<2026.12.27 - Final - Paxos Labs Collaborative Audit Report 1798378657.pdf#page=33>) |

## Repository disclosure documents

These original files remain in the repository. Their statement IDs and source lines are available through the [inventory](entries.json) and [statements](statements.json).

- [lib/predicate-contracts/OVERVIEW.md](<../paxoslabs__transit-terminal-contracts/lib/predicate-contracts/OVERVIEW.md>)
- [lib/predicate-contracts/PLAN.md](<../paxoslabs__transit-terminal-contracts/lib/predicate-contracts/PLAN.md>)
- [lib/predicate-contracts/src/examples/README.md](<../paxoslabs__transit-terminal-contracts/lib/predicate-contracts/src/examples/README.md>)
- [lib/openzeppelin-contracts/audits/2017-03.md](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2017-03.md>)
- [lib/predicate-contracts/lib/openzeppelin-contracts/audits/2017-03.md](<../paxoslabs__transit-terminal-contracts/lib/predicate-contracts/lib/openzeppelin-contracts/audits/2017-03.md>)
- [lib/predicate-contracts/lib/openzeppelin-contracts-upgradeable/audits/2017-03.md](<../paxoslabs__transit-terminal-contracts/lib/predicate-contracts/lib/openzeppelin-contracts-upgradeable/audits/2017-03.md>)
- [lib/predicate-contracts/lib/openzeppelin-contracts-upgradeable/lib/openzeppelin-contracts/audits/2017-03.md](<../paxoslabs__transit-terminal-contracts/lib/predicate-contracts/lib/openzeppelin-contracts-upgradeable/lib/openzeppelin-contracts/audits/2017-03.md>)

## Dependency PDF reports

All 46 originals remain at their repository paths. The 21 distinct documents are listed below; byte-identical copies share a row. Every original and its readable version has one document entry in [entries.json](entries.json). Conversion paths follow context/derived/&lt;repository-path&gt;.md.

| Document | PDF pages | Original and readable text | Identical copies |
| --- | --- | --- | --- |
| OpenZeppelin v2.0 security audit, Level K (October 2018) | 34 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2018-10.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2018-10.md>) | 4 total locations |
| OpenZeppelin Checkpoints library audit (November 2022) | 9 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2022-10-Checkpoints.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2022-10-Checkpoints.md>) | 4 total locations |
| OpenZeppelin ERC4626 tokenized vault audit (November 2022) | 14 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2022-10-ERC4626.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2022-10-ERC4626.md>) | 4 total locations |
| OpenZeppelin Contracts 4.9 release audit (May 2023) | 25 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2023-05-v4.9.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2023-05-v4.9.md>) | 4 total locations |
| OpenZeppelin Contracts 5.0 release audit (October 2023) | 80 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2023-10-v5.0.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2023-10-v5.0.md>) | 4 total locations |
| OpenZeppelin Contracts v5.1 release audit (October 2024) | 38 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2024-10-v5.1.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2024-10-v5.1.md>) | 2 total locations |
| OpenZeppelin Contracts v5.2 release audit (December 2024) | 22 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2024-12-v5.2.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2024-12-v5.2.md>) | — |
| OpenZeppelin Contracts v5.3 release audit (April 2025) | 12 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2025-04-v5.3.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2025-04-v5.3.md>) | — |
| OpenZeppelin Contracts v5.4 release audit (July 2025) | 27 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2025-07-v5.4.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2025-07-v5.4.md>) | — |
| OpenZeppelin Contracts v5.5 diff audit (October 2025) | 9 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2025-10-v5.5.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2025-10-v5.5.md>) | — |
| OpenZeppelin OIF Broadcaster audit (November 2025) | 19 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2025-11-RLP.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2025-11-RLP.md>) | — |
| OpenZeppelin Contracts v5.6 audit (February 2026) | 28 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2026-02-v5.6.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/audits/2026-02-v5.6.md>) | — |
| Certora OpenZeppelin Governor formal-verification report (October–November 2021) | 11 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/fv/reports/2021-10.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/fv/reports/2021-10.md>) | 4 total locations |
| Certora OpenZeppelin contracts formal-verification report (March–April 2022) | 35 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/fv/reports/2022-03.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/fv/reports/2022-03.md>) | 4 total locations |
| Certora OpenZeppelin formal-verification report (May–June 2022) | 13 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/fv/reports/2022-05.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/openzeppelin-contracts/fv/reports/2022-05.md>) | 4 total locations |
| Fixed Point Solutions Solmate v6 assessment (December 2021) | 10 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/predicate-contracts/lib/solmate/audits/v6-Fixed-Point-Solutions.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/predicate-contracts/lib/solmate/audits/v6-Fixed-Point-Solutions.md>) | — |
| Ackee Blockchain Solady Tokens & Utils Selection audit (May 2023) | 47 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/solady/audits/ackee-blockchain-solady-report.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/solady/audits/ackee-blockchain-solady-report.md>) | — |
| Cantina Solady public-goods security review (September 2023) | 37 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/solady/audits/cantina-solady-report.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/solady/audits/cantina-solady-report.md>) | — |
| Coinbase Solady security review (January 2025) | 46 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/solady/audits/cantina-spearbit-coinbase-solady-report.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/solady/audits/cantina-spearbit-coinbase-solady-report.md>) | — |
| Shung Solady ERC721 security review (July 2023) | 15 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/solady/audits/shung-solady-erc721-audit.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/solady/audits/shung-solady-erc721-audit.md>) | — |
| Solady cbrt and cbrtWad correctness proof (July 2024) | 4 | [PDF](<../paxoslabs__transit-terminal-contracts/lib/solady/audits/xuwinnie-solady-cbrt-proof.pdf>) / [Markdown](<derived/paxoslabs__transit-terminal-contracts/lib/solady/audits/xuwinnie-solady-cbrt-proof.md>) | — |

## Source format and coverage

The supplied collaborative-report Markdown is preserved exactly. Its code blocks contain HTML styling tags, wrap arrows and split identifiers; they are quotations from a report, not executable source. Its cover artwork is available in the original PDF. The right-hand columns of the M-2 table on PDF page 7 and the L-12 table on page 31 are clipped in the original PDF as well as incomplete in the supplied Markdown; missing values are not inferred.

Repository PDF conversions are arranged by PDF page, with fixed-width blocks to preserve table columns. The formal-verification reports include page images because their text layers omit visual status marks. The cube-root proof includes a page-by-page mathematical-notation transcription and original page images. Original PDF links accompany every conversion. The Predicate integration-examples README references integration-patterns.png, which is absent from the repository snapshot.
