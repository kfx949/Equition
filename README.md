Equition Protocol (EQP/0.1)
An Open, Distance-Agnostic Peer-to-Peer Communication Protocol Built Around Privacy, Interoperability, and Individual Autonomy
Project Status: Experimental Architecture & Defensive Publication
Current Specification:EQP/0.1-draft.8 — December 2026 (see SPECIFICATION.md)
Development Stage: Experimental reference implementation planning and development (EQP/0.1-Direct baseline)
Licensing: MIT License (see LICENSE)
Equition is an experimental communication protocol. It is not a production-ready or formally audited standard. Its specifications, cryptographic constructions, and implementation requirements remain subject to testing, independent review, and revision.

───

1. Abstract
Modern digital communication frequently depends on centralized infrastructure, proprietary hardware ecosystems, platform-controlled identities, and advertising-supported services. As technology advances toward wearable computing, artificial intelligence, augmented reality, and increasingly personal human-machine interfaces, dependence on centralized intermediaries can introduce risks to individual autonomy, privacy, and freedom of communication.
Equition (eh-KWISH-uhn — combining equal parity with seamless transmission and shared intuition) is an open communication protocol and foundational software architecture designed to establish distance-agnostic peer parity. Equition separates communication identity, peer authorization, cryptographic sessions, transport infrastructure, and application functionality. Its objective is to establish independently implementable communication infrastructure that does not require mandatory centralized accounts, proprietary communication platforms, or corporate-controlled identity systems.
Equition is intended to support authenticated text, voice, ambient presence, and future communication interfaces across independently operated devices and networks. The initial Direct profile deliberately limits implementation scope to establish a verifiable security and interoperability foundation before introducing more complex networking, group communication, and hardware extensions.

───

2. Foundational Principles
2.1 Communication as Infrastructure
Communication should function as independently implementable infrastructure rather than as a capability granted exclusively through a particular commercial service. Compatible applications and devices should be able to communicate without requiring participation in a single provider's ecosystem, and no single organization should be required to authorize an individual's participation in the protocol.
2.2 Distance-Agnostic Peer Parity
Communication identity and authorization should remain independent of physical distance and underlying transport technology. Equition aims to preserve authenticated communication relationships across supported local, regional, and long-distance networks. Actual latency, bandwidth, reliability, and signal quality remain dependent on physical transport conditions; distance independence does not imply identical network performance or guaranteed connectivity across all communication paths.
2.3 User-Owned Identity and Relationships
Participants maintain persistent cryptographic identities and locally controlled TrustedCircle relationships. Identity and peer authorization are not inherently dependent on centralized accounts, corporate directories, or mandatory external identity providers. Users retain control over which peers may establish authorized communication sessions and which application permissions those peers receive. The architecture should support identity portability and future identity-key migration without unnecessarily sacrificing established trusted relationships.
2.4 Open Architecture and Enforceable Security
Independent developers should be able to implement, extend, and build compatible applications on top of Equition, subject to applicable licensing and intellectual property requirements. Implementations claiming protocol conformance must satisfy the applicable normative cryptographic, authorization, privacy, and interoperability requirements. Modified or noncompliant implementations cannot be assumed to preserve those guarantees. Security requirements may evolve through documented protocol revisions, independent review, and reproducible verification.
2.5 Anti-Ad and Anti-Rent-Seeking Architecture
Equition is designed to reject unauthorized application traffic and unsolicited third-party communication through cryptographic authentication and user-controlled authorization. The baseline protocol does not require advertising infrastructure, centralized telemetry collection, subscription-based communication authorization, or corporate-controlled user identities. Commercial implementations and optional services may exist, but participation in a particular commercial ecosystem should not become a prerequisite for compatible communication. The protocol cannot independently prevent an authorized peer or modified application from displaying advertisements, retaining information, or sending undesirable content. Equition's objective is to reduce structural dependence on intermediaries rather than prohibit legitimate commercial innovation.
2.6 Local Computational Sovereignty
Sensitive information should remain within a user-authorized local compute boundary unless the user explicitly authorizes its transmission. Future voice recognition, subvocal decoding, biometric interpretation, and spatial audio processing should preserve user control over raw sensor information. Mandatory external processing or centralized collection of sensitive personal information is not a foundational requirement of Equition. Privacy-sensitive extensions must define their own enforceable data-handling requirements and security limitations before deployment.
2.7 Hardware and Transport Independence
Equition is designed to separate communication identity, authorization, and cryptographic session state from specific hardware manufacturers, operating systems, and physical transport technologies. The architecture should remain adaptable to future devices and networking technologies without making communication dependent on a particular manufacturer or infrastructure provider.

───

3. Protocol Architecture
Equition is organized into four conceptual layers:
• Layer 1 — Transport Agnosticism: Carries Equition frames across supported physical and logical communication paths while separating identity and cryptographic session state from transport-specific addressing. Potential integration targets include Bluetooth Low Energy, Ultra-Wideband, Wi-Fi Direct, local Ethernet/IP networks, Sub-GHz radio and LoRa, community-operated wireless mesh networks, regional/global relay infrastructure, and future satellite systems. These represent integration targets rather than currently verified implementations.Layer 2 — Cryptographic Identity, Pairing, and Authorization: Establishes authority through persistent Ed25519 keys, domain-separated NodeID derivation, signed 144-byte credentials binding X25519 static keys, five-phase SAS pairing with transcript-bound proof of possession and mutual confirmation, Noise_XX session establishment, ChaCha20-Poly1305 encryption, BLAKE3 hashing, directional session keys, atomic replay protection, rekeying, revocation, and local TrustedCircle permissions.Layer 3 — Equition Communication Matrix: Represents the broader objective of interoperable communication across independently operated devices and networks. While EQP/0.1-Direct focuses on two-peer communication, future extensions may introduce decentralized discovery, multi-hop mesh forwarding, authenticated relay authorization, and Messaging Layer Security (MLS) group rooms.Layer 4 — Application and Interface Ecosystem: Independent applications may build private text, push-to-talk voice, field coordination, multiplayer gaming comms, collaborative workspaces, ambient presence interfaces, peer-hosted gathering spaces, wearable devices, AR interfaces, and local AI-assisted or subvocal interfaces on top of compatible implementations.
───

4. Implementation Profiles
• 4.1 EQP/0.1-Direct — Mandatory Experimental Baseline: Direct two-peer communication foundation covering persistent identity, TrustedCircle pairing, Noise_XX sessions, authenticated UTF-8 text, authorization/keepalive control, atomic replay protection, peer revocation, session rekeying, and transport migration (with optional Opus audio and ambient presence).4.2 EQP/0.1-Mesh — Deferred Extension: Authenticated multi-hop forwarding, off-grid mesh networks, and independent relay authorization. Deferred pending separate normative requirements and security verification.4.3 EQP/0.1-Group — Deferred Extension: Authenticated multi-peer rooms using established group-security mechanisms such as MLS (RFC 9420). Deferred pending separate normative requirements and security verification.
───

5. Experimental Protocol Specification
The current authoritative experimental specification is available in SPECIFICATION.md (EQP/0.1-draft.8), defining implementation profiles, formal threat model, domain-separated identifiers, 144-byte credentials, five-phase binary pairing, the 15-byte EQPP envelope, the 55-byte EQP header, 54-byte authenticated associated data, Noise handshake payloads, experimental record-key derivation, AuthConfirm control rules, replay-window negotiation, session lifecycle, revocation, direct ingress validation, transport path validation, and conformance testing.

7. Security Model and Limitations
Equition is designed to protect communication against active network adversaries within the assumptions established by its threat model (SPECIFICATION.md Section 1.2).
• Intended Security Objectives: Communication confidentiality, peer authentication, application-data integrity, unauthorized traffic rejection, replay resistance, explicit peer authorization, bounded session lifetimes, revocation enforcement, and controlled cryptographic key lifecycle.Explicit Non-Goals & Limitations: Equition does not claim protection against compromised or malicious endpoints, prevention of unwanted content from authorized peers, hardware-enforced prevention of decrypted-data retention by modified applications, complete network anonymity or metadata concealment, immunity from physical jamming or denial-of-service attacks, guaranteed delivery across unavailable paths, prevention of ads in independently modified clients, or guaranteed erasure of secret-memory copies outside the implementation's OS control.Experimental implementations should not be relied upon for sensitive or safety-critical communication before appropriate security validation. Future cryptographic evolution, including post-quantum identity and session establishment, should be considered through appropriately specified protocol extensions.

───

8. Development Roadmap
• Phase 1 — Experimental Specification and Deterministic Foundations (Current Focus): Publish and preserve the experimental specification, maintain historical engineering reviews and issue identifiers, implement frame serialization/parsing, identity/credential processing, TrustedCircle storage, replay-window processing, transport adapter interfaces, and produce deterministic positive and negative test vectors.Phase 2 — Direct Reference Implementation: Implement and verify five-phase binary pairing, Noise_XX session establishment, experimental record-key derivation, AuthConfirm lifecycle, authenticated two-peer text communication, permission enforcement, revocation, transport migration, adversarial testing, and independent interoperability review.Phase 3 — Desktop, Mobile, and Optional Capabilities: Develop compatible desktop/mobile clients, optional Opus audio, ambient presence, and push-to-talk communication.Phase 4 — Mesh and Group Extensions: Establish normative Mesh and Group specifications, authenticated relay envelopes, off-grid radio bindings (LoRa/Meshtastic/Reticulum), and MLS-based group rooms.Phase 5 — Open Hardware and Future Interfaces: Explore open wearable communication hardware, bone-conduction audio, low-power devices, local-first subvocal/sensor processing, and publish open mechanical and electrical pinout specifications.
───

9. Verification and Development Standards
Equition's development distinguishes between proposed, normatively specified, implemented, test-verified, and independently verified functionality. Verification objectives include deterministic serialization and cryptographic vectors, positive/negative protocol tests, pairing and authorization state-machine tests, concurrent replay tests, credential expiration/revocation tests, crash/restart safety tests, transport migration tests, resource-exhaustion testing, permanent regression tests linked to issue identifiers, and independent implementation interoperability. Security conformance and hardware-dependent performance benchmarking remain strictly separate.

───

10. Contributing and Licensing
Contributions are welcome in cryptographic review, protocol analysis, reference implementations, transport adapters, formal verification, deterministic test vectors, adversarial/regression testing, documentation, accessibility, and extension proposals. Contributors should preserve the distinction between experimental functionality and verified guarantees.
• Licensing: For applicable licensing terms, permissions, conditions, and limitations, see LICENSE. This README does not establish additional licensing terms or modify existing license conditions. Public disclosure and open licensing are intended to support independent development and defensive publication; they do not guarantee immunity from third-party intellectual property claims.
───

11. Defensive Publication and Verifiable Timestamps
To preserve the public technical record of Equition's architectural development, support potential prior-art claims, and reduce dependence on any single hosting provider, independent archival snapshots are maintained:
• Original Architectural Publication (EQP/0.1): https://archive.ph/Nu06z — Recorded archive timestamp: December 22, 2026 — 22:50:58 UTC.Experimental Specification Publication (EQP/0.1-draft.8): https://archive.ph/PBrfa — Recorded archive timestamp: December 23, 2026 — 01:22:45 UTC.These records document the public disclosure of Equition's architecture and experimental protocol specification. The legal significance of any disclosure as prior art depends on applicable law, disclosure content, publication circumstances, and the scope of relevant patent claims. Subsequent revisions will preserve the historical publication record rather than obscure or replace earlier technical disclosures.

───

12. Long-Term Preservation and Technological Evolution
Equition is intended to remain adaptable as communication hardware, cryptographic standards, networking infrastructure, and human-machine interfaces evolve—preserving user-controlled identities, independently implementable specifications, historical records, authenticated version negotiation, cryptographic agility, downgrade resistance, and future post-quantum migration.
Foundational Objective: Technological advancement should expand the capabilities of individuals without making their ability to communicate conditional upon the permission of a particular corporation, platform, or infrastructure provider.

───

13. Project Documentation & Closing Principle
• Experimental Protocol Specification:SPECIFICATION.mdLicensing Information:LICENSEEquition is not intended to eliminate commercial innovation or prevent independent organizations from developing communication products. It is intended to establish an open foundation upon which those products can coexist without making individual communication autonomy dependent on any single organization. The project's long-term success should not depend exclusively on its original creator, a particular implementation, or a single infrastructure provider.
Communication should be infrastructure, not permission.
Preserve the vision. Formalize the guarantees. Validate the implementation. Prevent regressions. Prove interoperability.
