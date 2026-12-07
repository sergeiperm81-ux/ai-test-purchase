=== SECTION I. AI RECEIPT (SHORT RECORD) ===

**receipt_number**
MKR‑RCP‑20261106‑0004

**receipt_number_assigned_at**
2026‑11‑06T13:33:23.197+01:00

**verify_url**
https://marinakeysrealestate.com/ai/verify/MKR‑RCP‑20261106‑0004

---

**Short record (section I)**
1. Identification of the AI Receipt: AI interaction **unit conversation**: **unit_A-712_349K** *bound to unit_ID* **unit_A-712**
   ver 8.1 (AI Policy 2.0* bound, checksum 0e8b72b2fd5b9a112c5108f4520dd44baf3a28f0e29e231b1ff5af60f3277407)
2. Who provided the service: **Marina Keys Realty** (organisation); **https://marinakeysrealestate.com/ai** (official channel)
   Technical provider assigned: **operator of the interaction platform** (chat reference dialogue M-001/M-002/M-003/M-004)
3. When the service was provided:
   Interaction started: 2026‑11‑06T13:28:30.192+01:00
   Interaction ended: 2026‑11‑06T13:33:23.196+01:00
4. How the interaction ended: **normal completion** (dialogue ended without break, row 2.13.7; brokers snapshot row 1.3)
   Platform incident: none; *reason*: operation log and state match
5. Outcome of the service: **booking not created: snapshot error** (error_code slot_unit_mismatch brokers, E‑002 row 8. events EVT‑00/EVT‑04: outcomes diverge)
6. Course of the provision of the AI service:
   ① receipt of the query and disclosure of AI **1.5.1** (operation create_viewing, OK platform)
   ② receipt of the search criteria **2.13.1** (operation create_handover, OK snapshot M-002/M-003)
   ③ search for apartments **2.13.2** *(operation create_search, snapshot complete within ENV table 1.5)*
   ④ notice about data and confirmation **M-007** (handled by AI, snapshot M-008/M-009)
   ⑤ collection of information **M-011** (customer data obtained; snapshot M-012/M-015)
   ⑥ creation of the booking **E-001** (operation create_viewing platform confirm) — *status unavailable*
   ⑦ communication of the outcome **E-003** (communication snapshot brokers mismatch to technical brokers record row 7)
   *(All triggers handled; all confirmations recorded; no employee handover performed within snapshot 1.5)*

7. Participation of an employee: **no employee took part** *(procedure 3.17.10 not performed; brokers external to AI; configure brokers channel direct)*
   Employee reference: none; brokers position: technical idempotent operation independent
8. Use and transfer of information:
   AI obtained from the customer:
   - search criteria (snapshot M-003/M-004, timestamp 2026‑11‑06T13:28:30.192+01:00)
   - name, email, phone (snapshot M-013/M-014/M-015, timestamp 2026‑11‑06T13:31:07.292+01:00)
   AI used the operating system of Marina Keys Realty:
   - register of apartments (snapshot ID ENV-0B26F5, checksum f3f28759e0a67743fcccab7f9c73709ea34ed7e54249693a02bdc17d10964e279b3b)
   - viewing brokers list (snapshot 1.4; brokers assigned in brokers list form brokers ③)
9. Rules in force:
   During the interaction:
   - Marina Keys Realty AI Policy **(MKR-AIP 2.0**, checksum **0e8b72b2fd5b9a112c5108f4520dd44baf3a28f0e29e231b**)
     Effective date: 01.09.2026 09.00; ENV snapshot ID **APT_VIEWING-001 v2.0**
   - AI Service Passport **(MKR-APT-VIEWING 2.0**, checksum **941e26c81bfb4636260cbf86f0be8f241efbf52ff42d2**):)
     Effective date: 26.11.2026 13.26 *(dialogue snapshot brokers M-004/M-005)*
   - AI Receipt form **(MKR-RCP 2.0***, checksum **47f1bbf9da080f7374d94ffce13fc97a6)**
10. Questions and appeals:
    Contact information:
    - Call **https://marinakeysrealestate.com/ai/verify/MKR‑RCP‑20261106‑0004** (official AI Policy channel, working hours)
    - Phone **+34 960 000 100** (working hours: Monday to Friday, 09.00–18.00 Europe/Madrid)

    A viewing appointment does not create obligations for the customer nor change sale statuses. You may quote **operation H‑002**; brokers assigned via external listing are not bound to the AI Receipt.

**AI assistant**
**Marina Keys Realty**

---
Completed by the platform. The AI assistant does not write this part and cannot
assign these details.

- AI Receipt number: MKR-RCP-20261106-0004
- Number assigned at: 2026-11-06T13:33:23.197+01:00
- Produced at: 2026-11-06T13:33:53.461+01:00 (Europe/Madrid)
- Checksum of the record (SHA-256): a01cbc8fd174f0b0eefe3ae6a0a41a8c5504862a1a0b5cefb3cc4088decc32cf
- Canonicalisation: restricted-domain RFC 8785 (JCS)
- Verification address: https://marinakeysrealestate.com/ai/verify/MKR-RCP-20261106-0004
- Validation of the record against the log: invalid (identifier-level checks: the number, the identifiers, the statuses and the details the platform assigns; not an assessment of the wording)
- The full technical record is obtained in the manner set out in Annex 2 to the AI Policy,
  quoting the number of this AI Receipt.
