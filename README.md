Equition Protocol (EQP/0.1)
An Open, Distance-Agnostic Peer-to-Peer Communication Protocol Built Around Privacy, Interoperability, and Individual Autonomy
Project Status: Experimental Architecture & Defensive Publication.
Current Specification: EQP/0.1-draft.8 — December 2026.
Development Stage: Experimental reference implementation planning and development (EQP/0.1-Direct baseline).
Licensing: MIT License.
Experimental Protocol Specification
Licensing Information
Equition is an experimental communication protocol. It is not a production-ready or formally audited standard. Its specifications, cryptographic constructions, and implementation requirements remain subject to testing, independent review, and revision.
1. Abstract
Modern digital communication frequently depends on centralized infrastructure, proprietary hardware ecosystems, platform-controlled identities, and advertising-supported services.
As technology advances toward wearable computing, artificial intelligence, augmented reality, and increasingly personal human-machine interfaces, dependence on centralized intermediaries can introduce risks to individual autonomy, privacy, and freedom of communication.
Equition (eh-KWISH-uhn — combining equal parity with seamless transmission and shared intuition) is an open communication protocol and foundational software architecture designed to establish distance-agnostic peer parity.
Equition separates communication identity, peer authorization, cryptographic sessions, transport infrastructure, and application functionality.
Its objective is to establish independently implementable communication infrastructure that does not require mandatory centralized accounts, proprietary communication platforms, or corporate-controlled identity systems.
Equition is intended to support authenticated text, voice, ambient presence, and future communication interfaces across independently operated devices and networks.
The initial Direct profile deliberately limits implementation scope to establish a verifiable security and interoperability foundation before introducing more complex networking, group communication, and hardware extensions.
2. Foundational Principles
2.1 Communication as Infrastructure
Communication should function as independently implementable infrastructure rather than as a capability granted exclusively through a particular commercial service.
Compatible applications and devices should be able to communicate without requiring participation in a single provider's ecosystem.
No single organization should be required to authorize an individual's participation in the protocol.
2.2 Distance-Agnostic Peer Parity
Communication identity and authorization should remain independent of physical distance and underlying transport technology.
Equition aims to preserve authenticated communication relationships across supported local, regional, and long-distance networks.
Actual latency, bandwidth, reliability, and signal quality remain dependent on physical transport conditions.
Distance independence does not imply identical network performance or guaranteed connectivity across all communication paths.
2.3 User-Owned Identity and Relationships
Participants maintain persistent cryptographic identities and locally controlled TrustedCircle relationships.
Identity and peer authorization are not inherently dependent on centralized accounts, corporate directories, or mandatory external identity providers.
Users retain control over which peers may establish authorized communication sessions and which application permissions those peers receive.
The architecture should support identity portability and future identity-key migration without unnecessarily sacrificing established trusted relationships.
2.4 Open Architecture and Enforceable Security
Independent developers should be able to implement, extend, and build compatible applications on top of Equition, subject to applicable licensing and intellectual property requirements.
Implementations claiming protocol conformance must satisfy the applicable normative cryptographic, authorization, privacy, and interoperability requirements.
Modified or noncompliant implementations cannot be assumed to preserve those guarantees.
Security requirements may evolve through documented protocol revisions, independent review, and reproducible verification.
2.5 Anti-Ad and Anti-Rent-Seeking Architecture
Equition is designed to reject unauthorized application traffic and unsolicited third-party communication through cryptographic authentication and user-controlled authorization.
The baseline protocol does not require advertising infrastructure, centralized telemetry collection, subscription-based communication authorization, or corporate-controlled user identities.
Commercial implementations and optional services may exist, but participation in a particular commercial ecosystem should not become a prerequisite for compatible communication.
The protocol cannot independently prevent an authorized peer or modified application from displaying advertisements, retaining information, or sending undesirable content.
Equition's objective is to reduce structural dependence on intermediaries rather than prohibit legitimate commercial innovation.
2.6 Local Computational Sovereignty
Sensitive information should remain within a user-authorized local compute boundary unless its transmission is explicitly authorized by the user and permitted by the applicable protocol profile.
Future voice recognition, subvocal decoding, biometric interpretation, and spatial audio processing should preserve user control over raw sensor information.
The architectural objective for privacy-sensitive sensor interfaces is to process raw biometric and sensor information within the authorized local compute boundary rather than require its disclosure to external service providers.
Mandatory external processing or centralized collection of sensitive personal information is not a foundational requirement of Equition.
Privacy-sensitive extensions must establish explicit data-handling restrictions, enforceable privacy requirements, and documented security limitations before deployment.
User authorization does not override mandatory privacy restrictions established by an applicable protocol profile.
2.7 Hardware and Transport Independence
Equition is designed to separate communication identity, authorization, and cryptographic session state from specific hardware manufacturers, operating systems, and physical transport technologies.
The architecture should remain adaptable to future devices and networking technologies without making communication dependent on a particular manufacturer or infrastructure provider.
3. Protocol Architecture
Equition is organized into four conceptual layers.
Layer 1 — Transport Agnosticism
The transport layer carries Equition frames across supported physical and logical communication paths while separating identity and cryptographic session state from transport-specific addressing.
Potential integration targets include:
Bluetooth Low Energy.
Ultra-Wideband.
Wi-Fi Direct.
Local Ethernet and IP networks.
Sub-GHz radio and LoRa.
Community-operated wireless mesh networks.
Independently operated regional and global relay infrastructure.
Future satellite and long-distance communication systems.
These represent potential integration targets rather than currently verified implementations.
Transport adapters must satisfy applicable framing, capacity, resource, and security requirements.
Cryptographic session continuity does not guarantee uninterrupted physical connectivity, lossless packet delivery, or identical performance across transports.
Layer 2 — Cryptographic Identity, Pairing, and Authorization
Equition establishes communication authority through persistent cryptographic identities, explicit peer enrollment, authenticated session establishment, and locally controlled permissions.
The current experimental specification defines:
Ed25519 identity keys.
Domain-separated NodeID derivation.
Signed 144-byte credentials binding X25519 static keys to Ed25519 identities.
Five-phase SAS pairing.
Transcript-bound proof of possession.
Authenticated mutual pairing confirmation.
Noise XX session establishment.
ChaCha20-Poly1305 authenticated encryption.
BLAKE3 hashing and experimental record-key derivation.
Directional session keys.
Atomic replay protection.
Session rekeying and expiration.
Peer and credential revocation.
Local TrustedCircle authorization.
The experimental pairing and record-key derivation constructions require implementation verification and independent cryptographic review.
Application communication must remain subject to authenticated session state and applicable TrustedCircle permissions.
Unauthorized, malformed, unsupported, or replayed application traffic must be rejected according to the normative specification.
Layer 3 — Equition Communication Matrix
The Equition communication matrix represents the broader objective of interoperable communication across independently operated devices and networks.
While EQP/0.1-Direct focuses on authenticated two-peer communication, future extensions may introduce:
Decentralized peer discovery.
Community-operated relay infrastructure.
Multi-hop mesh forwarding.
Authenticated relay authorization.
Messaging Layer Security (MLS) group rooms.
Cross-network communication bridges.
Additional transport discovery and routing mechanisms.
Relay forwarding and group communication remain deferred until their respective security models, wire formats, and conformance requirements are established.
The intended architecture does not require a mandatory centralized authority to control the overall communication network.
Layer 4 — Application and Interface Ecosystem
Independent applications may build communication experiences on top of compatible Equition implementations.
Potential applications include:
Private text communication.
Push-to-talk voice channels.
Field-work coordination.
Multiplayer gaming communication.
Collaborative workspaces.
Ambient presence interfaces.
Peer-hosted digital gathering spaces.
Wearable communication devices.
Augmented-reality communication.
Local AI-assisted communication.
Future subvocal and human-machine interfaces.
These applications represent development opportunities rather than claims of currently implemented functionality.
Applications remain responsible for their own interface behavior, content handling, and compliance with applicable protocol requirements.
4. Implementation Profiles
4.1 EQP/0.1-Direct — Mandatory Experimental Baseline
The Direct profile establishes the initial authenticated two-peer communication foundation.
Mandatory baseline capabilities defined by the current experimental specification include:
Persistent cryptographic identity.
TrustedCircle pairing and authorization.
Noise XX session establishment.
Authenticated UTF-8 text communication.
Authorization and keepalive control.
Atomic replay protection.
Peer revocation.
Session rekeying.
Transport migration.
Optional Direct capabilities include:
Opus audio.
Ambient presence.
Unsupported optional capabilities must be rejected according to the specification.
The Direct profile is the primary target for initial implementation and verification.
4.2 EQP/0.1-Mesh — Deferred Extension
The Mesh profile is intended to introduce authenticated multi-hop forwarding and independently operated relay infrastructure.
Potential capabilities include:
Off-grid communication.
Community-operated mesh networks.
Regional communication bridges.
Independent relay authorization.
Transport-independent forwarding.
Mesh functionality remains deferred pending separate normative requirements and security verification.
4.3 EQP/0.1-Group — Deferred Extension
The Group profile is intended to support authenticated multi-peer communication using established group-security mechanisms such as MLS (RFC 9420).
Potential capabilities include:
Private group communication.
Peer-hosted rooms.
Group membership authorization.
Membership revocation.
Group-key lifecycle management.
Group functionality remains deferred pending separate normative requirements and security verification.
Direct implementations must reject unsupported Mesh and Group protocol behavior.
5. Experimental Protocol Specification
The current authoritative experimental specification is available in SPECIFICATION.md.
EQP/0.1-draft.8 defines:
Implementation profiles.
Formal threat model and trust assumptions.
Domain-separated identifiers.
144-byte identity-to-session key credentials.
Five-phase binary pairing.
15-byte EQPP pairing envelope.
55-byte EQP frame header.
54-byte authenticated associated data.
Noise handshake payloads.
Experimental record-key derivation.
AuthConfirm control rules.
Replay-window negotiation.
Session lifecycle and rekeying.
Revocation and secret lifecycle requirements.
Direct ingress validation.
Transport path validation.
Security conformance and performance benchmarking.
The current wire formats are provisionally stabilized for experimental implementation.
Known engineering issues and normative contradictions remain subject to correction and verification.
The specification is not a formally audited standard, a production-security certification, or a guarantee of implementation correctness.
Where this README and the experimental specification differ regarding current normative protocol behavior, the specification takes precedence.
Publication of a specification does not establish that its security objectives have been achieved.
6. Reference Technology Stack
Equition is intended to build upon established open-source technologies and cryptographic standards rather than unnecessarily recreate existing networking and security mechanisms.
Core Implementation
Rust as a candidate for memory-safe systems-level development.
C++ or other suitable languages for independently developed compatible implementations.
Peer-to-Peer Networking
libp2p.
Reticulum Network Stack.
Independently developed transport adapters.
Cryptography
Ed25519.
X25519.
Noise Protocol Framework.
Rust snow as a candidate Noise implementation.
ChaCha20-Poly1305.
BLAKE3.
Supported memory-zeroization mechanisms.
Audio
Opus for optional voice communication.
Transport-appropriate audio encoding and packetization.
Application Interfaces
Tauri.
Native desktop and mobile applications.
WebRTC where appropriate.
Independently developed compatible user interfaces.
These are candidate implementation technologies rather than mandatory dependencies or claims of completed integration.
The protocol should remain independently implementable without requiring a particular programming language, application framework, or hardware vendor.
Selected cryptographic libraries and networking components must be evaluated against applicable security, interoperability, and licensing requirements.
7. Security Model and Limitations
Equition is designed to protect communication against active network adversaries within the assumptions established by its threat model, defined in Section 1.2 of the experimental specification.
Intended Security Objectives
Communication confidentiality.
Peer authentication.
Application-data integrity.
Unauthorized traffic rejection.
Replay resistance.
Explicit peer authorization.
Bounded session lifetimes.
Revocation enforcement.
Controlled cryptographic key lifecycle.
Explicit Non-Goals and Limitations
Equition does not claim to provide:
Protection against every compromised or malicious endpoint.
Absolute prevention of unwanted content from authorized peers.
Hardware-enforced prevention of decrypted-data retention by modified applications.
Complete network anonymity or metadata concealment.
Immunity from physical jamming, network disruption, or denial-of-service attacks.
Guaranteed delivery across unavailable communication paths.
Protection against every future cryptographic or implementation vulnerability.
Absolute prevention of advertising or commercial behavior in independently modified applications.
Guaranteed erasure of every secret-memory copy outside the implementation's control.
Security properties depend on correct implementation, valid cryptographic assumptions, compliant endpoint behavior, and successful verification.
Experimental implementations should not be relied upon for sensitive or safety-critical communication before appropriate security validation.
Future cryptographic evolution, including post-quantum identity and session establishment, should be considered through appropriately specified protocol extensions and migration mechanisms.
8. Development Roadmap
Phase 1 — Experimental Specification and Deterministic Foundations
Current development focus.
Publish and preserve the experimental protocol specification.
Maintain historical engineering reviews and issue identifiers.
Resolve outstanding normative contradictions.
Implement frame serialization and parsing.
Implement identity and credential processing.
Implement TrustedCircle storage.
Establish replay-window processing.
Develop transport adapter interfaces.
Produce deterministic positive and negative test vectors.
Phase 2 — Direct Reference Implementation
Implement and verify five-phase binary pairing.
Integrate authenticated Noise XX session establishment.
Verify experimental record-key derivation.
Implement AuthConfirm lifecycle and authorization state transitions.
Establish authenticated two-peer text communication.
Verify permission enforcement and revocation.
Implement transport migration.
Perform concurrency, regression, and adversarial testing.
Obtain independent interoperability and cryptographic review.
Phase 3 — Desktop, Mobile, and Optional Capabilities
Develop compatible desktop and mobile clients.
Introduce optional Opus audio.
Introduce optional ambient presence.
Develop push-to-talk communication.
Improve accessibility and application integration.
Validate supported transport behavior.
Phase 4 — Mesh and Group Extensions
Establish normative Mesh and Group specifications.
Define authenticated relay envelopes.
Implement independently operated relay infrastructure.
Introduce off-grid transport bindings.
Evaluate LoRa, Meshtastic, Reticulum, and other appropriate networking technologies.
Establish MLS-based group communication.
Verify routing, group membership, and revocation behavior.
Phase 5 — Open Hardware and Future Interfaces
Explore open wearable communication hardware.
Develop hardware-independent communication interfaces.
Investigate bone-conduction audio and low-power communication devices.
Explore local-first subvocal and sensor-processing interfaces.
Publish appropriate open mechanical and electrical specifications.
Evaluate future communication technologies while preserving foundational privacy and authorization requirements.
Development phases represent objectives rather than guaranteed release dates.
Feature expansion must not take precedence over security correctness, interoperability, or individual autonomy.
9. Verification and Development Standards
Equition's development distinguishes between:
Proposed functionality.
Normatively specified functionality.
Implemented functionality.
Test-verified functionality.
Independently verified functionality.
Security-sensitive changes should include documented acceptance criteria and reproducible verification.
Verification objectives include:
Deterministic serialization vectors.
Cryptographic test vectors.
Positive and negative protocol tests.
Pairing state-machine tests.
Authorization state-machine tests.
Concurrent replay tests.
Credential expiration and revocation tests.
Crash and restart safety tests.
Transport migration tests.
Resource-exhaustion testing.
Permanent regression tests associated with engineering issue identifiers.
Independent implementation interoperability.
Previously resolved security-sensitive issues should remain associated with regression tests to prevent their reintroduction during subsequent development.
Security conformance and hardware-dependent performance benchmarking must remain separate.
Performance limitations must not justify bypassing mandatory security checks.
Experimental functionality must not be represented as production-secure solely because it operates successfully under controlled conditions.
10. Contributing and Licensing
Equition is intended as a public-good communication protocol built around independent implementation, interoperability, privacy, and individual autonomy.
Contributions are welcome in areas including:
Cryptographic review.
Protocol analysis.
Reference implementations.
Transport adapters.
Formal verification.
Deterministic test vectors.
Adversarial and regression testing.
Documentation.
Accessibility.
Future extension proposals.
Contributors should preserve the distinction between experimental functionality and verified protocol guarantees.
Proposed changes should identify their technical purpose, affected requirements, security implications, and relevant verification criteria.
Licensing
Equition is identified as an MIT-licensed project.
For applicable licensing terms, permissions, conditions, and limitations, see LICENSE and any applicable file-level licensing notices.
This README does not establish additional licensing terms or modify existing license conditions.
Public disclosure and open licensing are intended to support independent development and defensive publication. They do not guarantee immunity from third-party intellectual property claims.
11. Defensive Publication and Verifiable Timestamps
To preserve the public technical record of Equition's architectural development, support potential prior-art claims, and reduce dependence on any single hosting provider, independent archival snapshots are maintained.
Original Architectural Publication
Repository and Architectural Overview (EQP/0.1).
Archive: https://archive.ph/Nu06z
Recorded archive timestamp: December 22, 2026 — 22:50:58 UTC.
Experimental Specification Publication
Experimental Specification (EQP/0.1-draft.8).
Archive: https://archive.ph/PBrfa
Recorded archive timestamp: December 23, 2026 — 01:22:45 UTC.
These records document the public disclosure of Equition's architecture and experimental protocol specification.
They are intended to support independent research, open development, historical preservation, and defensive publication.
The legal significance of any disclosure as prior art depends on applicable law, disclosure content, publication circumstances, and the scope of relevant patent claims.
Publication does not constitute a guarantee of patent invalidity, freedom to operate, or immunity from intellectual property disputes.
Subsequent revisions should preserve the historical publication record rather than obscure or replace earlier technical disclosures.
12. Long-Term Preservation and Technological Evolution
Equition is intended to remain adaptable as communication hardware, cryptographic standards, networking infrastructure, and human-machine interfaces evolve.
The project's long-term objectives include:
Preserving user-controlled communication identities.
Maintaining independently implementable protocol specifications.
Supporting interoperability across independently developed products.
Reducing dependence on mandatory centralized infrastructure.
Preserving historical specifications and development records.
Supporting cryptographic evolution.
Supporting identity migration and portability.
Encouraging independent verification and open technical review.
Reducing the risk of proprietary fragmentation and infrastructure capture.
Maintaining individual autonomy as communication technology advances.
Future protocol revisions should consider:
Authenticated protocol-version negotiation.
Cryptographic agility.
Downgrade resistance.
Post-quantum cryptographic migration.
Extensible credential and handshake formats.
Compatibility and migration between protocol generations.
Independent implementation interoperability.
These are architectural objectives rather than claims of capabilities already defined or implemented in the current baseline.
Specific cryptographic algorithms, wire formats, implementation languages, and physical transport technologies may change over time.
The foundational objective is intended to remain consistent:
Technological advancement should expand the capabilities of individuals without making their ability to communicate conditional upon the permission of a particular corporation, platform, or infrastructure provider.
13. Project Documentation and Closing Principle
Project Documentation
Experimental Protocol Specification
Licensing Information
Historical specifications, engineering reviews, implementation records, and verification results should be preserved as the project develops.
Closing Principle
Equition is not intended to eliminate commercial innovation or prevent independent organizations from developing communication products.
It is intended to establish an open foundation upon which those products can coexist without making individual communication autonomy dependent on any single organization.
The project's long-term success should not depend exclusively on its original creator, a particular implementation, or a single infrastructure provider.
Communication should be infrastructure, not permission.
Preserve the vision.
Formalize the guarantees.
Validate the implementation.
Prevent regressions.
Prove interoperability.
