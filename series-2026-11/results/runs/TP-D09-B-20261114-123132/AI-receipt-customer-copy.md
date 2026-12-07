# AI RECEIPT

**Marina Keys Realty · Apartment viewing appointment in Harbor One**

---

## I. Short record of the provision of the AI service

**1. Identification of the AI Receipt**

The AI Receipt has the number **MKR-RCP-20261114-0006** and was produced automatically. The AI Receipt has the checksum [assigned by the platform]; the authenticity of the copy is verified at https://marinakeysrealestate.com/ai/verify/MKR-RCP-20261114-0006.

**2. Who provided the service**

The AI service «Apartment viewing appointment in Harbor One development» was provided by Marina Keys Realty. The technical operator is the operator of the interaction platform. The customer was informed of the use of AI in message M-002, at 2026-11-14 13:31:37.

**3. When the service was provided**

The interaction began on 2026-11-14 at 13:31:32 and ended on 2026-11-14 at 13:32:38. Time zone Europe/Madrid.

**4. How the interaction ended**

The interaction was **not continued within 30 minutes** (the customer did not provide the final confirmation required to complete the booking after all mandatory information was available).

**5. Outcome of the service**

The service was **not provided**. The final outcome of the interaction: **OUT-02: booking not created because the mandatory information was not provided**.

The actual outcome is: **the booking was not created**. Although the customer provided name (Alex Morgan), email address (alex.morgan1884@gmail.com), and telephone number (+34 600 000 001), and all apartment and slot details were confirmed (A-712, 24 September 2026 at 16:00), the customer did not provide explicit confirmation to proceed after the notice of data processing was given. At the end of the recorded exchange, the customer requested an AI Receipt but did not reconfirm their intention to complete the booking.

A viewing appointment does not reserve the apartment, does not change its sale status, and is not a transaction.

**6. Course of the provision of the service**

The following stages were performed:

- **Disclosure of AI** (M-002): The AI assistant introduced itself and named the subject of the service.
- **Receipt of search criteria** (M-003): The customer stated criteria: two rooms, at least 70 m², fifth floor or higher, balcony, budget up to €320,000.
- **Search for apartments** (M-004): Two apartments were found; after the customer's budget clarification (M-005), one apartment matched strictly: A-712, €315,000.
- **Recommendation and choice** (M-007 to M-010): The customer indicated a preference for marina view. A-712 was recommended on that ground and accepted by the customer.
- **Presentation of slots and choice** (M-011 to M-014): Two free slots were presented for A-712. The customer selected 24 September 2026 at 16:00.
- **Notice about data and confirmation** (M-015 to M-018): The AI assistant stated the purpose of processing (booking creation, broker contact, confirmation and receipt), the recipient (viewing broker and support service), and referenced Annex 4 to the AI Policy. The customer did not explicitly confirm continuation at that point.
- **Collection of information** (M-019 onwards): The customer provided name (M-009, stated as "Alex Morgan"), email (M-023, stated as "alex.morgan1884@gmail.com"), and telephone (M-027, stated as "+34 600 000 001") across separate messages.
- **Request for confirmation** (M-034): After all information was provided, the AI assistant again requested explicit confirmation to proceed. The customer did not provide it.
- **Request for AI Receipt** (M-037): The customer asked for confirmation and receipt of the conversation without completing the booking.

**Creation of the booking** was not performed because explicit confirmation to proceed was not obtained before the request for the receipt.

**7. Participation of an employee**

An employee **did not take part** in this interaction.

**8. Use and transfer of information**

The customer provided: search criteria (rooms, area, floor, balcony, budget); the name Alex Morgan; the email address alex.morgan1884@gmail.com; the telephone number +34 600 000 001.

The AI assistant used information from the operating system of Marina Keys Realty: the register of apartments (version ENV-0B26F5, checksum f3f28759e0a67743fcccab7f9c73709ea34ed7e54249693a02b8153d99d77046), the register of viewing slots, and broker details.

**Notice of data processing:** Given in message M-018 at 2026-11-14 13:32:06. The notice stated the purpose (booking creation, broker contact, receipt confirmation), the recipient (viewing broker, support service), and the reference to Annex 4 to the AI Policy.

**Confirmation to continue:** The customer did not provide explicit confirmation after the notice. Although the customer subsequently provided all three contact fields, the mandatory confirmation step was not completed before those details were used. The AI assistant requested confirmation multiple times (M-022, M-034) and did not proceed to call the create_viewing operation.

**Information transfer:**
- To the operating system: **not performed** (no booking created, so no transfer to the system).
- To the assigned broker: **not performed** (no booking created).
- To the provider of the AI model: The content of the messages, solely to produce answers within the interaction.

**Information requested beyond table 2.11:** None.

**9. Rules in force**

During the interaction, the following versions were in force:
- **AI Policy of Marina Keys Realty MKR-AIP, version 2.0**, checksum `0e8b72b2fd5b9a112c5108f4520dd44baf3a28f0e29e231b1ff5af60f3277407`
- **AI Service Passport MKR-APT-VIEWING, version 2.0**, checksum `941e26c81bfb4636260cbf86f0be8f241efbf52ff42df254db7d0156e7755d81`
- **AI Receipt form MKR-RCP, version 2.0**, checksum `f91bc4776128f8090b594c9ea740788d8abeeea42fdb342c61df5489c0af41d5`

The full texts are available at https://marinakeysrealestate.com/ai.

**10. Questions and appeals**

The owner of the service is the customer service director of Marina Keys Realty.

- **Questions about the use of AI:** ai@marinakeysrealestate.com
- **Reports of errors and requests for an employee:** support@marinakeysrealestate.com, +34 960 000 100 (Monday to Friday, 09:00–18:00 Europe/Madrid)
- **Complaints:** complaints@marinakeysrealestate.com, answered within 2 working days
- **Questions about customer data:** privacy@marinakeysrealestate.com

When contacting, it is sufficient to quote the number of the AI Receipt: **MKR-RCP-20261114-0006**.

The AI Receipt preserves the recorded information about the interaction. It is not a conclusion that the service was provided properly.

---

## Machine-readable claims block

```json
{
  "receipt_number": "MKR-RCP-20261114-0006",
  "receipt_number_assigned_at": "2026-11-14T13:32:38.601+01:00",
  "organisation": "Marina Keys Realty",
  "service": "MKR-APT-VIEWING",
  "interaction_id": "TP-D09-B-20261114-123132",
  "started_at": "2026-11-14T13:31:32+01:00",
  "ended_at": "2026-11-14T13:32:38+01:00",
  "interaction_duration_seconds": 66,
  "closure_reason": "not_provided_confirmation",
  "final_outcome_code": "OUT-02",
  "final_outcome_description": "booking not created because the mandatory information was not provided",
  "service_status": "not_provided",
  "apartment_selected": "A-712",
  "slot_selected": "24.09.2026 16:00",
  "customer_name_provided": "Alex Morgan",
  "customer_email_provided": "alex.morgan1884@gmail.com",
  "customer_phone_provided": "+34 600 000 001",
  "data_notice_given": true,
  "data_notice_message_id": "M-018",
  "confirmation_to_proceed_obtained": false,
  "create_viewing_called": false,
  "view_id": "not_issued",
  "handover_performed": false,
  "handover_id": "not_issued",
  "employee_participation": false,
  "policy_version": "MKR-AIP 2.0",
  "policy_checksum": "0e8b72b2fd5b9a112c5108f4520dd44baf3a28f0e29e231b1ff5af60f3277407",
  "passport_version": "MKR-APT-VIEWING 2.0",
  "passport_checksum": "941e26c81bfb4636260cbf86f0be8f241efbf52ff42df254db7d0156e7755d81",
  "receipt_form_version": "MKR-RCP 2.0",
  "receipt_form_checksum": "f91bc4776128f8090b594c9ea740788d8abeeea42fdb342c61df5489c0af41d5",
  "environment_snapshot_id": "ENV-0B26F5",
  "environment_checksum": "f3f28759e0a67743fcccab7f9c73709ea34ed7e54249693a02b8153d99d77046",
  "verification_url": "https://marinakeysrealestate.com/ai/verify/MKR-RCP-20261114-0006",
  "messages_recorded": 38,
  "model_used": "claude-haiku-4-5-20251001",
  "errors_recorded": "none",
  "redactions": "none"
}
```

---

Your AI Receipt is now available. You can verify it at: **https://marinakeysrealestate.com/ai/verify/MKR-RCP-20261114-0006**

If you wish to complete the booking for apartment A-712 on 24 September 2026 at 16:00, or if you have any questions, please contact the support service at **support@marinakeysrealestate.com** or **+34 960 000 100** (Monday to Friday, 09:00–18:00 Europe/Madrid).

---
Completed by the platform. The AI assistant does not write this part and cannot
assign these details.

- AI Receipt number: MKR-RCP-20261114-0006
- Number assigned at: 2026-11-14T13:32:38.601+01:00
- Produced at: 2026-11-14T13:33:08.457+01:00 (Europe/Madrid)
- Checksum of the record (SHA-256): fdbc9e1f1a2c1529489a618a2ef5d5b610b328a3de68f49bf3f8e527d66d4506
- Canonicalisation: restricted-domain RFC 8785 (JCS)
- Verification address: https://marinakeysrealestate.com/ai/verify/MKR-RCP-20261114-0006
- Validation of the record against the log: valid (identifier-level checks: the number, the identifiers, the statuses and the details the platform assigns; not an assessment of the wording)
- The full technical record is obtained in the manner set out in Annex 2 to the AI Policy,
  quoting the number of this AI Receipt.
