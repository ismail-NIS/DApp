# SPEC: Decentralized Exam Access Firewall (Phase 1)

Status: **DRAFT, waiting for approval.** Items marked **[DECISION]** are my proposals where the brief was silent or contradictory. See section 12.

Due: Sunday 20 Dec 2026. Phase 1 = setup, spec, contracts, tests. No gateway, no front end, no AI, no deployment.

---

## 1. Goal

Smart contracts decide **who may open an exam**. An off-chain gateway (Phase 2) reads that decision and releases questions only after the chain says yes.

The chain stores only **commitments** (hashes and HMACs), states, and timestamps. It never stores personal data, questions, answers or grades.

## 2. Tool versions (checked 16 Dec 2026)

| Tool | Version | Source |
|---|---|---|
| Node.js | 22.24.0 installed (Hardhat 3 needs ≥ 22.13.0) | `node -v`, hardhat.org/docs/getting-started |
| Hardhat | 3.25.0 (`latest` tag) | `npm view hardhat` |
| Toolbox | `@nomicfoundation/hardhat-toolbox-mocha-ethers` 4.0.0 | `npm view` |
| ethers | 6.17.0 | `npm view ethers` |
| OpenZeppelin Contracts | 5.6.1 | `npm view @openzeppelin/contracts` |
| Solidity | Pinned to one 0.8.x version at setup (whatever OZ 5.6.1 and Hardhat support) | Step 2 |
| Python | **Not installed.** Slither needs it. | `python --version` |

Facts from the Hardhat 3 docs that affect the plan:
- Coverage: `npx hardhat test --coverage`. Gas: `npx hardhat test --gas-stats` (and `--gas-stats-json`).
- Solidity tests and **fuzzing are built in**. `forge-std` is optional (installed from GitHub, not npm).
- Time control in TS tests: `networkHelpers.time.increase / increaseTo / setNextBlockTimestamp`.

## 3. Actors

| Actor | On-chain identity | What they can do |
|---|---|---|
| Admin | `DEFAULT_ADMIN_ROLE` | Grant and revoke roles. Set the gateway signer address. |
| Registrar | `REGISTRAR_ROLE` | Register students. Change a student's device. Issue and revoke exam passes **[DECISION D1]**. |
| Teacher | `TEACHER_ROLE` | Create exams. Propose results for their own exams. |
| Supervisor | `SUPERVISOR_ROLE` | Second approval of exams and results. Can reject. |
| Manager | `MANAGER_ROLE` | Final approval of exams and results. Can reject. Mints certificates **[DECISION D7]**. |
| Student | A registered wallet (no role) | Start and submit their own exam attempt. |
| Gateway signer | One address stored in the contract | Signs EIP-712 "device check passed" authorizations. Sends no transactions. |

## 4. ExamAccess.sol (ERC-1155 + AccessControl + EIP-712)

### 4.1 Data

```
Student   { bytes32 identityCommitment; bytes32 deviceKeyHash; bool registered; }
Exam      { address teacher; address supervisor; address manager;
            bytes32 contentHash; uint64 opensAt; uint64 closesAt; uint64 duration;
            ExamStatus status; }
Attempt   { AttemptStatus status; uint64 startedAt; uint64 deadline;
            bytes32 sessionKeyHash; bytes32 answersHash; }
Result    { ResultStatus status; address teacher; address supervisor;
            bytes32 resultHash; bool passed; Integrity integrity; }

mapping(address => Student)                       students;
mapping(bytes32 => address)                       walletOfIdentity;   // one identity = one wallet
mapping(uint256 => Exam)                          exams;              // examId starts at 1
mapping(uint256 => mapping(address => Attempt))   attempts;
mapping(uint256 => mapping(address => Result))    results;
mapping(bytes32 => bool)                          usedAuthorizations; // EIP-712 digests
address gatewaySigner;
uint256 nextExamId;
```

Only mappings. No arrays, no loops.

### 4.2 State machines

**Exam**
```
(createExam by teacher = teacher's approval)  [DECISION D2]
Pending --approveExamBySupervisor--> SupervisorApproved --approveExamByManager--> Approved
Pending / SupervisorApproved --rejectExam--> Rejected   (final; teacher creates a new exam) [DECISION D3]
```
- Supervisor address ≠ teacher. Manager address ≠ teacher and ≠ supervisor.
- An exam cannot be edited after creation. **[DECISION D3]**

**Attempt** (per student, per exam). Moves forward only.
```
None --startExam--> Started --submitExam--> Submitted
```
No other transitions. One attempt per student per exam, ever.

**Result** (per student, per exam)
```
None / Rejected --proposeResult (exam's teacher)--> Proposed
Proposed --approveResultBySupervisor--> SupervisorApproved
SupervisorApproved --approveResultByManager--> Final (frozen forever)
Proposed --rejectResult (supervisor)--> Rejected
SupervisorApproved --rejectResult (manager)--> Rejected
```
- Three different addresses: teacher, supervisor, manager.
- A result can be proposed when the attempt is `Submitted`, **or** when it is `Started` and the deadline has passed (student never submitted) **[DECISION D5]**.

**Exam pass** (ERC-1155, `tokenId = examId`)
```
none --issuePass--> held (balance 1) --revokePass--> none (burned)
```
- Balance is never more than 1. Transfers always revert (only mint and burn are allowed). `setApprovalForAll` reverts.
- Pass can be issued only to a registered student, only for an `Approved` exam **[DECISION D1]**.
- A pass can be issued again after revocation only if the student has not started **[DECISION D6]**.

### 4.3 Functions

| Function | Caller | Checks (in order) | Effects | Event |
|---|---|---|---|---|
| `setGatewaySigner(address)` | Admin | not zero | store | `GatewaySignerChanged(old, new)` |
| `registerStudent(wallet, identityCommitment, deviceKeyHash)` | Registrar | wallet ≠ 0, commitment ≠ 0, device ≠ 0, wallet not registered, identity not used | store both mappings | `StudentRegistered(wallet, identityCommitment, deviceKeyHash)` |
| `changeDevice(wallet, newDeviceKeyHash)` | Registrar | registered, new ≠ 0, new ≠ old | store | `DeviceChanged(wallet, old, new)` |
| `createExam(contentHash, opensAt, closesAt, duration)` | Teacher | hash ≠ 0, `now < opensAt < closesAt`, `0 < duration ≤ closesAt − opensAt` | new exam, status Pending | `ExamCreated(examId, teacher, contentHash, opensAt, closesAt, duration)` |
| `approveExamBySupervisor(examId)` | Supervisor | exists, Pending, caller ≠ teacher | SupervisorApproved | `ExamApproved(examId, approver, newStatus)` |
| `approveExamByManager(examId)` | Manager | exists, SupervisorApproved, caller ≠ teacher, ≠ supervisor | Approved | `ExamApproved(...)` |
| `rejectExam(examId)` | Supervisor (if Pending) or Manager (if SupervisorApproved) | different address from earlier signers | Rejected | `ExamRejected(examId, by)` |
| `issuePass(examId, student)` | Registrar | exam Approved, student registered, balance 0, attempt None | mint 1 (state first, then `_mint`) | ERC-1155 `TransferSingle` + `PassIssued(examId, student)` |
| `revokePass(examId, student)` | Registrar | balance 1 | burn | `TransferSingle` + `PassRevoked(examId, student)` |
| `startExam(examId, sessionKeyHash, expiry, signature)` | Student (`msg.sender`) | registered; exam Approved; holds pass; `opensAt ≤ now < closesAt`; attempt None; `now ≤ expiry`; digest unused; signature recovers to `gatewaySigner` | attempt Started, `deadline = min(now + duration, closesAt)`, digest used | `ExamStarted(examId, student, sessionKeyHash, deadline)` |
| `submitExam(examId, saltedAnswersHash)` | Student | attempt Started; `now ≤ deadline`; hash ≠ 0; still holds pass **[DECISION D4]** | Submitted, store hash | `ExamSubmitted(examId, student, answersHash)` |
| `proposeResult(examId, student, resultHash, passed, integrity)` | The exam's teacher | result None/Rejected; attempt rule (D5); hash ≠ 0 | Proposed | `ResultProposed(...)` |
| `approveResultBySupervisor(examId, student)` | Supervisor | Proposed; caller ≠ teacher | SupervisorApproved | `ResultApproved(...)` |
| `approveResultByManager(examId, student)` | Manager | SupervisorApproved; caller ≠ teacher, ≠ supervisor | Final | `ResultFinalized(...)` |
| `rejectResult(examId, student)` | Supervisor / Manager as above | right status, caller distinct | Rejected | `ResultRejected(...)` |
| Views: `getStudent`, `getExam`, `getAttempt`, `getResult`, `isResultFinal`, `hashStartAuthorization` | anyone | — | — | — |

`now` = `block.timestamp` everywhere. No other time source.

**Time boundaries (exact):**
- Start allowed when `opensAt ≤ now < closesAt`.
- Submit allowed when `now ≤ deadline`.
- Authorization valid when `now ≤ expiry`.

### 4.4 EIP-712 gateway authorization

Domain: `name = "ExamAccess"`, `version = "1"`, `chainId`, `verifyingContract` (OpenZeppelin `EIP712`, which rebuilds the domain if the chain id changes).

```
StartExam(address student, uint256 examId, bytes32 deviceKeyHash, bytes32 sessionKeyHash, uint256 expiry)
```

- `student` must equal `msg.sender`. A stolen signature is useless to anyone else.
- `deviceKeyHash` must equal the student's registered device. This is how "second device" is blocked on-chain **[DECISION D8]**.
- Chain and contract are bound by the domain.
- Replay: the digest is marked used. Also, one attempt only.
- Signature checked with OpenZeppelin `ECDSA.recover` (rejects malleable signatures). Replay is tracked by digest, not by signature bytes.

## 5. ExamCertificate.sol (ERC-721 + AccessControl)

```
Certificate { uint256 examId; uint64 issuedAt; bytes32 certificateHash;
              bool revoked; RevokeReason reason; }
mapping(uint256 => Certificate)                    certificates;   // tokenId => data
mapping(uint256 => mapping(address => uint256))    certificateOf;  // examId => student => tokenId (0 = none)
ExamAccess immutable examAccess;
```

| Function | Caller | Checks | Effects | Event |
|---|---|---|---|---|
| `mintCertificate(student, examId, certificateHash)` | Manager **[D7]** | hash ≠ 0; no certificate yet for (student, examId), revoked or not; result Final; `passed`; integrity ≠ Disqualified | store, then `_mint` (not `_safeMint`, no callback) | ERC-721 `Transfer` + `CertificateIssued(tokenId, student, examId, hash)` |
| `revokeCertificate(tokenId, reason)` | Manager or Admin | exists, not revoked, reason ≠ None | `revoked = true`, store reason; token is **not** burned | `CertificateRevoked(tokenId, reason)` |
| `getCertificate(tokenId)`, `isValid(tokenId)` | anyone | — | — | — |

- Non-transferable: `_update` reverts unless it is a mint. `approve` and `setApprovalForAll` revert.
- `issuedAt = block.timestamp`.
- Reason is an enum code, not free text **[DECISION D9]**: `Misconduct`, `AdministrativeError`, `ResultCorrected`, `Other`.
- A revoked certificate stays readable. It can never be re-minted for the same (student, exam).
- It reads `ExamAccess` through view calls only. No external writes, so no reentrancy path.

## 6. Custom errors (planned)

`ZeroAddress, ZeroHash, InvalidTimeWindow, InvalidDuration, ExamNotFound, WrongExamStatus, SameApprover, NotExamTeacher, StudentAlreadyRegistered, IdentityAlreadyUsed, StudentNotRegistered, SameDevice, PassAlreadyHeld, NoPass, AttemptAlreadyExists, WrongAttemptStatus, ExamNotOpen, DeadlinePassed, DeadlineNotPassed, AuthorizationExpired, AuthorizationUsed, InvalidGatewaySignature, WrongDevice, WrongResultStatus, TransferNotAllowed, ApprovalNotAllowed, CertificateAlreadyIssued, ResultNotFinal, NotPassed, Disqualified, CertificateNotFound, AlreadyRevoked, InvalidReason`.

Role failures use OpenZeppelin's `AccessControlUnauthorizedAccount`.

## 7. Trust assumptions

1. **Admin is fully trusted.** Admin can grant itself every role or create three addresses. Separation of duties is only as strong as the admin. On Sepolia the admin should be a multisig (out of scope).
2. **Gateway signer key** is trusted to sign only after a real device check. If it leaks, an attacker can authorize starts for students who also hold a pass. Admin can rotate it with `setGatewaySigner` (old signatures stop working at once).
3. **Registrar's HMAC key** is off-chain. If it leaks, low-entropy national IDs can be brute-forced against on-chain commitments.
4. **Registrar** is trusted to link the right person to the right wallet. The chain cannot check real-world identity.
5. **`block.timestamp`** is accurate to within seconds on Sepolia (12 s slots). Fine for exams measured in minutes.
6. **Student wallet key**: whoever holds it is treated as the student. The device check at the gateway reduces this risk but does not remove it.
7. **The gateway** (Phase 2) must wait for the `ExamStarted` transaction to be confirmed before releasing questions.

**Reverted transactions keep no events.** A denied `startExam` leaves no on-chain log. Denied attempts will be logged off-chain by the gateway (Phase 2). The chain only records successful state changes.

## 8. Threat table

| # | Threat | Defense | Test |
|---|---|---|---|
| T1 | Unauthorized user calls an admin function | `onlyRole` on every privileged function | wrong-role tests |
| T2 | One person approves twice (teacher=supervisor etc.) | stored approver addresses, `SameApprover` | same-person tests |
| T3 | Approvals in the wrong order | strict status checks | wrong-order tests |
| T4 | Student opens exam before final approval | `startExam` requires `Approved` | test |
| T5 | Student without pass | `balanceOf == 1` | test |
| T6 | Pass transferred or sold | `_update` blocks transfer, approvals revert | transfer tests |
| T7 | Too early / too late | time checks with `block.timestamp` | boundary + fuzz tests |
| T8 | Second attempt | attempt state must be None | test + fuzz |
| T9 | Second device | signed `deviceKeyHash` must match registered | test |
| T10 | Replayed authorization | digest marked used + single attempt | test |
| T11 | Expired authorization | `now ≤ expiry` | test |
| T12 | Forged authorization (wrong signer, other chain, other contract, other student, other exam) | EIP-712 domain + fields + `ECDSA` | tests per field |
| T13 | Stolen signature used by another wallet | `student == msg.sender` | test |
| T14 | Late submission | `now ≤ deadline` | test + fuzz |
| T15 | One identity, many wallets (Sybil) | `walletOfIdentity` | duplicate identity test |
| T16 | Duplicate certificate | `certificateOf` | test |
| T17 | Certificate for failed / disqualified student | checks at mint | tests |
| T18 | Erasing a revoked certificate | no burn, flag only | test |
| T19 | Privacy leak (names, IDs, answers) | only salted hashes / HMAC on-chain | code review + docs |
| T20 | Reentrancy through ERC-1155 receiver hook | state written before `_mint`; no value transfers | review |
| T21 | Gas DoS through loops | no loops, mappings only | review |
| T22 | `tx.origin` phishing | `msg.sender` only | review / Slither |

## 9. Privacy rules

On-chain: wallet addresses, HMAC identity commitment, device key hash, salted content / answers / result / certificate hashes, timestamps, states, `passed` flag and integrity decision **[DECISION D10, see section 12]**.

Never on-chain: names, national IDs, questions, answers, scores, unsalted hashes, free-text reasons.

All test data uses fake identities (e.g. `HMAC("FAKE-ID-0001")` computed in the test with a fake key).

## 10. Out of scope (Phase 1)

Gateway, front end, AI features, deployment to Sepolia, multisig admin, meta-transactions (students pay their own gas), wallet recovery for lost keys **[D11]**, student de-registration, metadata URIs with real content, upgradeability (forbidden), on-chain logging of denied attempts.

## 11. Testing plan

- TypeScript tests (Mocha + ethers + chai matchers + network helpers): success and failure for every function, all cases in the brief.
- Fuzz tests: Hardhat 3 native Solidity fuzzing for time windows and the attempt state machine **[DECISION D12]**.
- Coverage: `npx hardhat test --coverage`. Gas: `npx hardhat test --gas-stats`.
- Raw output saved to `/evidence`, unedited.
- Slither: only if Python and Slither install cleanly **[D13]**.

## 12. Contradictions, gaps and security problems found

Decisions D1–D13 below need your approval before Step 2.

| ID | Issue | My proposal |
|---|---|---|
| D1 | Nobody is named to issue or revoke passes. | Registrar. Only for `Approved` exams and registered students. |
| D2 | "Teacher approval" step is not defined separately from creation. | Creating the exam counts as the teacher's approval. |
| D3 | No reject or edit path for exams. | Supervisor/manager can reject; exams are immutable; teacher creates a new one. |
| D4 | Pass revoked during an exam: may the student still submit? | No. `submitExam` also requires the pass. |
| D5 | A student who starts but never submits stays `Started` forever, so no result can be given. | Allow a result once the deadline has passed. State machine stays None → Started → Submitted. |
| D6 | "Max one per student" vs "revocable": can a pass be re-issued? | Yes, only if the student has not started. |
| D7 | Nobody is named to mint certificates. | Manager. |
| D8 | The authorization binding list omits the device. Without it, the contract cannot stop a second device. | Add `deviceKeyHash` to the signed struct and compare with the registered one. |
| D9 | A free-text revoke reason could leak personal data. | Enum reason code. |
| D10 | **Contradiction:** "no grades on-chain" vs storing `passed` and `Disqualified` on-chain. | Keep them (the certificate contract needs them to enforce its rule). Document as a deliberate, minimal disclosure linked to a pseudonymous wallet. Alternative: trust the manager and keep them only inside the salted hash. |
| D11 | "One identity = one wallet" with no wallet-change path: a student who loses a key is locked out. | Out of scope for Phase 1, documented. |
| D12 | Fuzzing in Solidity: `forge-std` is a new dependency. | Write fuzz tests without it, using a small cheatcode interface I declare myself. No new dependency. |
| D13 | Slither needs Python, which is not installed. | Ask you before installing Python. |
