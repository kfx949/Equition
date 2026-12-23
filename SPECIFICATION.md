Equition Protocol Specification (EQP/0.1-draft.8)
Experimental Specification: Normative Wire Format, Cryptographic Handshake, Threat Model & EQP/0.1-Direct Baseline
Document Status: v0.1-draft.8 Experimental Specification (December 2026). Provisionally stabilized 55B EQP header and 15B EQPP pairing envelope for Milestone A/B experimental implementation; subject to change prior to v1.0 freeze. Not a production-ready or formally audited standard.
Normative Keywords: The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHOULD", and "MAY" in this document are to be interpreted as described in RFC 2119 and RFC 8174.
Bit & Byte Notation: Half-open [start..end) indexing (e.g., [0..55) = 55 bytes, indices 0..54). Bit 0 is the Most Significant Bit (MSB) in Big-Endian network order. All ASCII domain separator strings are raw UTF-8 bytes without null terminators.
1. Purpose, Profiles & Threat Model (EQP-054, EQP-056)
1.1 Implementation Profiles (EQP-054)
EQP/0.1-Direct (Mandatory Baseline): Direct two-peer communication over handshake-capable transports (MTU >= 512B). Mandatory capabilities: persistent identity, TrustedCircle pairing, Noise_XX session establishment, authenticated UTF-8 text (0x12, max 4096 bytes plaintext), authorization/keepalive control (0x20, 0x2F), atomic replay protection, peer revocation, rekeying, and transport migration. Optional Direct capabilities: Opus audio (0x10) and ambient presence (0x11); implementations not supporting optional capabilities MUST reject those frame types.
EQP/0.1-Mesh & EQP/0.1-Group (Deferred Extensions): Multi-hop relay forwarding (EQP-039) and MLS group rooms (0x13, 0x14, EQP-037). Direct nodes MUST fail closed and reject deferred frame classes/types (EQP-064).
1.2 Formal Threat Model & Enforceable Invariants (EQP-056, EQP-076)
Protected Assets: Long-term Ed25519 keys, volatile session keys, application plaintext, and TrustedCircle authorization state.
Adversary Capabilities: Active network attackers capable of eavesdropping, injecting, modifying, replaying, reordering, or dropping packets across untrusted links, and flooding pairing endpoints.
Trust Assumptions & Zeroization (EQP-076): Endpoints inside the user's authorized local compute boundary are trusted to execute compliant software. Owned secret buffers (Ed25519 private keys, X25519 secrets, Init_Seed, Resp_Seed, Master_Secret, and record keys) MUST use explicit memory-zeroization primitives (e.g., Rust zeroize::ZeroizeOnDrop) upon expiration or revocation, minimizing copies while acknowledging OS-level swap, allocator, and crash-dump limitations.
Protocol compliance enforces network-level confidentiality, authenticity, and anti-injection; it DOES NOT prevent authorized peers from sending undesirable content, prevent modified endpoints from retaining decrypted data (EPHEMERAL_NO_STORE is a normative handling rule, not hardware DRM), eliminate passive metadata correlation on persistent NodeID headers (EQP-013), or prevent physical link-layer jamming.
2. Identity, Credentials & Five-Phase Binary Pairing (EQP-040, EQP-045, EQP-049, EQP-060, EQP-073, EQP-074)
2.1 Primitives & Domain-Separated Identifiers (EQP-030)
Primitives: Ed25519 (RFC 8032, signing), X25519 (RFC 7748, ECDH), Noise_XX_25519_ChaChaPoly_BLAKE2s (handshake), ChaCha20-Poly1305 (RFC 8439, AEAD), and BLAKE3 (256-bit hashing).
16-Byte Identifiers: Disambiguated by header bit DestType (0 = NodeID, 1 = RoomID). If a distinct public key ever collides with an existing local NodeID (EQP-008), the node MUST reject enrollment and require key rotation.
NodeID = BLAKE3("EQP-v0.1-NodeID" || Ed25519_Public_Key)[0..16]
RoomID = BLAKE3("EQP-v0.1-RoomID" || Host_NodeID || Room_Salt_16B)[0..16]
2.2 Identity-to-Session Key Credential (144 Bytes) (EQP-020, EQP-040, EQP-073)
[0..16) (16 B — NodeID): Must equal BLAKE3("EQP-v0.1-NodeID" || Ed25519_Pub)[0..16].
[16..48) (32 B — X25519_Static_Pub): Must match the static key authenticated by Noise_XX.
[48..56) (8 B — Issued_At): UTC Unix seconds (u64 BE).
[56..64) (8 B — Expires_At): UTC Unix seconds (u64 BE); checked arithmetic MUST enforce Issued_At < Expires_At <= Issued_At + 7_776_000 (max 90 days).
[64..80) (16 B — Credential_Nonce): CSPRNG 128-bit ID tracked in local Credential Revocation Lists (CRLs) for Expires_At - Issued_At + 600s (EQP-073).
[80..144) (64 B — Signature): Ed25519 signature over "EQP-v0.1-Cred" || Bytes[0..80).
Expiration & Revocation Policy (EQP-040, EQP-073):
With trusted wall-clock time, nodes MUST reject credentials where now > Expires_At + 300s or Issued_At > now + 300s.
Without trusted time, nodes MAY accept only previously validated credentials from existing TrustedCircle peers for min(Remaining_Estimated_Validity, 604_800s) via monotonic uptime; reboots or clock rollbacks terminate offline grace until trusted time is restored.
Newly presented credentials MUST be rejected without trusted time.
If an active session's credential expires or is revoked mid-session, Transmit_Enabled MUST immediately drop to false (blocking outbound app traffic) and the peer MUST complete a rekey handshake with a valid, non-revoked credential within 60s or terminate the session immediately (EQP-073).
2.3 Non-Circular Five-Phase Binary Pairing (EQP-045, EQP-049, EQP-060, EQP-074)
Pairing operates over the 15-byte EQPP envelope:
[0x45, 0x51, 0x50, 0x50 ("EQPP") || PairAttemptID (8B CSPRNG, generated by Initiator) || Step (1B) || PayloadLen (2B BE) || Payload]
Active only when local Pairing Mode is explicitly enabled (120s timeout, max 16 global pending pairings, 3 attempts / 10 min per link, oldest unconfirmed entry evicted on flood; unknown/expired PairAttemptID dropped).
Phase 1 — Step 0x01 (PairCommit, 64B payload / 79B frame):
Initiator (Role=0x01) generates CSPRNG Nonce_I (16B) and sends PubKey_I (32B) || Commit_I (32B), where:
Commit_I = BLAKE3("EQP-v0.1-Commit" || 0x01 || PairAttemptID || PubKey_I || Nonce_I)
Responder (Role=0x02) generates CSPRNG Nonce_R (16B) and replies with PubKey_R (32B) || Commit_R (32B), where:
Commit_R = BLAKE3("EQP-v0.1-Commit" || 0x02 || PairAttemptID || PubKey_R || Nonce_R)
Phase 2 — Step 0x02 (PairReveal, 16B payload / 31B frame):
Initiator sends Nonce_I (16B); Responder verifies Commit_I and sends Nonce_R (16B); Initiator verifies Commit_R.
Either node aborts immediately on mismatch.
Phase 3 — Step 0x03 (PairProof, 64B payload / 79B frame):
Both nodes compute:
Transcript = BLAKE3("EQP-v0.1-PairTranscript" || PairAttemptID || PubKey_I || Nonce_I || PubKey_R || Nonce_R)
Both nodes exchange:
PoP_Sig = Sign_Ed25519(Priv_Self, "EQP-v0.1-PoP" || Role_Self || Transcript)
Each node verifies the peer's PoP_Sig before displaying the SAS.
Phase 4 — Local SAS Verification:
Both devices display:
SAS_Code = BigEndian_u32(Transcript[0..4]) mod 1_000_000
Formatted as zero-padded 6 digits (%06d, acknowledging negligible ~0.023% modulo bias).
Phase 5 — Step 0x04 (PairConfirm, 65B payload / 80B frame) or Step 0x05 (PairReject, 65B authenticated post-Phase-3 / 1B unauthenticated pre-Phase-3):
Upon local approval, each node sends:
0x01 || Sign_Ed25519(Priv_Self, "EQP-v0.1-PairConfirm" || Role_Self || Transcript)
Retransmitted up to 3x at 500ms.
Enrollment transitions from PENDING to AUTHORIZED in TrustedCircle only after both local approval and verified peer PairConfirm complete.
3. Authoritative 55-Byte Binary Wire Format (EQP-015, EQP-016, EQP-047, EQP-064)
All multi-byte integers use Big-Endian encoding. Every EQP/0.1 frame begins with a fixed 55-byte header (Bytes [0..55)).
Byte 0, bits 0..3 (MSB, mask 0xF0 — Ver, Immutable): Protocol version (0x1).
Byte 0, bits 4..5 (mask 0x0C — FrameClass, Immutable): 0b00 = Handshake Frame (0x00); 0b01 = Session Data Frame (0x04). Values 0b10 and 0b11 MUST fail closed and drop immediately (EQP-064).
Byte 0, bit 6 (mask 0x02 — DestType, Immutable): 0 = Unicast NodeID; 1 = Group RoomID (MUST be 0 in Direct).
Byte 0, bit 7 (LSB, mask 0x01 — HdrRsv, Immutable): MUST be 0 (Unicast Session Data Frame Byte 0 = 0x14).
Byte 1 (1 B — HopLimit, Mutable): Decremented by 1 per relay hop; dropped if 0 on arrival (EQP/0.1-Direct MUST set HopLimit = 1).
Bytes [2..4) (2 B — PayloadLen, Immutable): Byte length of Payload (0..65535), excluding header & tag.
Byte 4 (1 B — Flags, Immutable): 0x01: ALLOW_RELAY (must be 0 in Direct), 0x02: EPHEMERAL_NO_STORE, 0x04: PRIORITY_REALTIME, 0xF8: Reserved (nonzero reserved bits MUST be rejected).
Byte 5 (1 B — FrameType, Immutable):
For FrameClass == 0b00 (Handshake):
0x01 (Noise Msg 1).
0x02 (Noise Msg 2).
0x03 (Noise Msg 3).
For FrameClass == 0b01 (Session Data):
0x10 (Opus Audio).
0x11 (Ambient Cue).
0x12 (Subvocal/Text).
0x20 (AuthConfirm Control).
0x2F (Keepalive — 8B UTC u64 timestamp payload, max 1/5s).
All other combinations MUST fail closed.
Bytes [6..22) (16 B — SenderID, Immutable): 128-bit NodeID of sender.
Bytes [22..38) (16 B — RecipientID, Immutable): 128-bit target NodeID.
Bytes [38..46) (8 B — SessionID, Immutable): 0 during FrameClass=0b00; non-zero 64-bit ID during FrameClass=0b01.
Bytes [46..54) (8 B — Counter, Immutable): Random Handshake_Attempt_ID during FrameClass=0b00; atomic monotonic 64-bit counter starting at 0 during FrameClass=0b01.
Byte 54 (1 B — Reserved, Immutable): MUST be 0x00; non-zero values MUST be rejected.
Overhead & AAD:
Fixed header = 55 bytes; Poly1305 tag (FrameClass == 0b01) = 16 bytes; total session overhead = 71 bytes (149 bytes payload in a 220B frame).
For FrameClass == 0b01, Additional Authenticated Data (AAD) covers all 54 immutable header bytes:
AAD = Header[0..1] || Header[2..55]
54 bytes (excludes mutable HopLimit at Byte 1).
4. Handshake, Key Derivation & Session Lifecycle (EQP-046, EQP-057–EQP-076)
4.1 Authoritative Handshake Payloads & State Machine (EQP-050, EQP-061, EQP-067, EQP-069, EQP-075)
Handshake frames (FrameClass == 0b00) carry a random non-zero 64-bit Handshake_Attempt_ID in Bytes [46..54) (max 1 active attempt per peer, 30s timeout, 5 handshakes/sec link rate limit, 64 global incomplete limit).
Simultaneous Initiation Tie-Breaker (EQP-050):
Lexicographically lower NodeID retains Initiator and drops incoming Msg 1; higher NodeID aborts its outbound attempt and responds as Responder.
Retransmission & Final-Stage Recovery (EQP-067, EQP-075):
Unacknowledged handshake messages retransmit up to 3x at 1000ms intervals using identical cached bytes.
Duplicate messages for the current stage retransmit the cached response without advancing Noise state.
Responder retains completed-attempt metadata (AttemptID + cached AuthConfirm) for 10s after Msg 3 so a retransmitted Msg 3 triggers cached AuthConfirm retransmission without re-running Noise.
Noise Prologue & Exact Frame Sizes (EQP-061, EQP-069):
Both sides mix:
"EQP-v0.1-NoisePrologue" || Initiator_NodeID || Responder_NodeID || Attempt_ID
Into Noise_XX_25519_ChaChaPoly_BLAKE2s.
Supported replay windows are {256, 512, 1024} (u16 BE); Responder selects min(Proposed_Window, Local_Max_Window) and Initiator MUST reject selections exceeding Proposed_Window.
Msg 1 (0x01, 42B Noise msg / 97B total frame):
e (32B) + plaintext Init_Nonce (8B) || Proposed_Window (2B).
Msg 2 (0x02, 282B Noise msg / 337B total frame):
e (32B) || ee_s_tag (48B) + Noise-encrypted [Resp_Nonce (8B) || Selected_Window (2B) || Resp_Seed (32B CSPRNG) || Identity_Credential (144B)] + tag (16B).
Msg 3 (0x03, 240B Noise msg / 295B total frame):
Initiator verifies Responder's credential against TrustedCircle, sends s_tag (48B) + Noise-encrypted [Init_Seed (32B CSPRNG) || Identity_Credential (144B)] + tag (16B).
4.2 Single Normative Key Derivation (EQP-046, EQP-057)
Implementations MUST use exclusively this single construction from final completed Noise Handshake_Hash (h = state.get_handshake_hash(), 32B) and the two Noise-encrypted 32-byte CSPRNG seeds (Init_Seed generated by Initiator in Msg 3; Resp_Seed generated by Responder in Msg 2):
Master_Secret = BLAKE3("EQP-v0.1-Master" || h || Init_Seed || Resp_Seed)
SessionID = BLAKE3_Keyed(Master_Secret, "EQP-v0.1-SessionID" || Init_Nonce || Resp_Nonce)[0..8]
Abort if 0 or active/draining/provisional collision.
Key_I_to_R = BLAKE3_Keyed(Master_Secret, "EQP-v0.1-RecordKey-I2R")
32-byte ChaCha20 key.
Key_R_to_I = BLAKE3_Keyed(Master_Secret, "EQP-v0.1-RecordKey-R2I")
32-byte ChaCha20 key.
Nodes MUST call into_transport_mode() to obtain final h, immediately drop/zero the snow state object, Init_Seed, Resp_Seed, and Master_Secret (EQP-076), and MUST NOT persist session keys across process restarts (EQP-055).
4.3 Loop-Free AuthConfirm, Symmetric Rekeying & Atomic Revocation (EQP-058, EQP-059, EQP-063, EQP-070, EQP-071)
Loop-Free AuthConfirm (FrameClass=0b01, FrameType=0x20, 103B total) (EQP-058, EQP-070):
Upon verifying Msg 3, Responder sets Receive_Enabled = true, Transmit_Enabled = false, and sends encrypted AuthConfirm (Counter=0, payload h (32B)).
Initiator verifies payload == local_h, sets Receive_Enabled = true and Transmit_Enabled = true, and sends AuthConfirm (Counter=0).
Responder sets Transmit_Enabled = true upon receiving Initiator's AuthConfirm.
Anti-Loop Rule (EQP-070):
Responder retransmits its cached AuthConfirm (3x at 500ms) only while Transmit_Enabled == false; once Transmit_Enabled == true, Responder ignores duplicate AuthConfirm frames.
Initiator retransmits its cached AuthConfirm only in direct response to a duplicate AuthConfirm from Responder (max 3 times within 5s of session start), never advancing replay state.
Symmetric Rekeying & Locking (EQP-059, EQP-063):
Nonce = 0x00000000 || BigEndian_u64(Counter)
Rekey triggers at Counter >= 2^62 or 23h (hard cutoff 2^63 or 24h, terminating immediately if replacement fails).
Prior session remains Transmit_Enabled until replacement Transmit_Enabled == true, then switches to receive-only draining for min(10s, Remaining_Hard_Lifetime).
Lock order is strictly PeerLock -> SessionLock -> AppQueueLock: revocation marks the peer REVOKED, purges undelivered plaintext queues, and zeroes all active/draining keys upon read-lock release.
5. Direct Ingress Pipeline, Path Validation & Conformance (EQP-048, EQP-068, EQP-071, EQP-072)
5.1 Mandatory EQP/0.1-Direct Receive Pipeline (EQP-048, EQP-071)
Validate length (>= 55B; exact 55 + PayloadLen for 0b00 or 71 + PayloadLen for 0b01), Ver == 0x1, FrameClass in {0b00, 0b01}, DestType == 0, HdrRsv == 0, HopLimit == 1, Flags & 0xF9 == 0, and Reserved == 0x00.
Verify RecipientID == Local_NodeID.
Dispatch FrameClass == 0b00 (0x01–0x03) to Handshake Engine.
Lookup (SenderID, SessionID) and verify SenderID matches session peer and peer is not REVOKED.
Check negotiated sliding replay bitmap (256..1024) without mutating state (handling idempotent 0x20 per Section 4.3).
Verify RFC 8439 Poly1305 tag over 54-byte AAD + ciphertext.
Under SessionLock, verify Receive_Enabled == true (EQP-071), re-check replay window, commit bitmap bit, enforce TrustedCircle permissions (0x10: 0x01, 0x11: 0x02, 0x12: 0x04), and deliver plaintext.
5.2 Validated Transport Path Migration (EQP-072)
When an authenticated, replay-accepted frame arrives from a new transport address, it is recorded as a CandidatePath (never overriding active paths on unauthenticated or replayed frames).
The node sends an encrypted Keepalive (0x2F with CSPRNG 8B challenge) over CandidatePath and promotes it to ActivePath only upon receiving an authenticated Keepalive echo containing that challenge.
5.3 Separated Conformance & Benchmarking (EQP-068)
Security conformance (wire serialization, cryptographic vectors, state machine, and negative adversarial tests) is mandatory on all platforms; performance benchmarking (1,000 frames/sec sustained load, p99 malformed drop < 5 ms on reference x86_64/ARM64 hardware) is evaluated separately without bypassing security checks.
