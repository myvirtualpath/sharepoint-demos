# QCPH Vision Rehab & Development Center (formerly 88 Optical)
## Business analysis and SharePoint intranet fit: EHR, confidential patient records, fluid data entry

Prepared December 2026. Concept work; all patient data in the prototype is fictional.

---

## 1. What the business is

**How the research was done.** The details below were read directly from the clinic's site, 88optical.com.ph, on 18 December 2026. Where the site is silent, public directory listings are noted as such. Confirm open items with the clinic before using them in a proposal.

| Item | What the clinic's site shows (directory data marked) |
|---|---|
| Legal / trading name | **QCPH Vision Rehab & Development Center**, presented on 88optical.com.ph as *formerly 88 Optical* |
| Not to be confused with | *Optical 88*, the Hong Kong eyewear chain owned by Stelux (Hong Kong, Singapore, Malaysia, Thailand). It is a separate business. |
| Location | Ground Floor, Topy's Place Commercial Building, Calle Industria cor. Calle Economia, Bagumbayan, Quezon City 1110. One location; no other branch is mentioned. |
| Phone | **0917 143 2900** (mobile), the only number on the site. A landline, (02) 8638-4007, appears only in directories (one shows a +65 prefix, a typo for +63); confirm whether it is still active. |
| Hours | Not on the site. Directories conflict: Vivid Vision listing says Mon – Sat, 10 AM – 6 PM, closed on holidays; Yelp says 10 AM – 8 PM. Confirm with the clinic. |
| Contact channels | A web contact form only: no email address, social links or online booking on the site |
| Team | Led by **Dr. Mamiko Fenella P. Sy, OD, FPCO, FCOVD, FACBO** (in private practice since 2003). The site names a second optometrist (primary care) and two therapy staff (head vision therapist; patient coordinator and assistant vision therapist). |
| Clinical focus | Vision therapy and binocular vision: amblyopia, strabismus, convergence disorders, visual-perceptual problems |
| Services (8 on the site) | Comprehensive eye examination (from 6 months old); vision development / therapy; vision rehabilitation (neuro-optometric, with monthly reviews alongside the patient's occupational therapist); sports vision training; optical services (spectacles, contact lenses, prostheses); vision for children with special needs; **Syntonics** (light therapy); other assessments (athlete vision, neuro-optometric, visual processing) |
| Technology already in use | The site names **Binovi** for home exercise videos and therapy activities. The clinic also appears in the **Vivid Vision** VR provider directory, but its own site does not mention Vivid Vision; confirm whether both are in use. |
| Access | Not stated on the site. Yelp lists walk-ins and wheelchair access; the Vivid Vision listing asks patients to book through a form. Confirm with the clinic. |

### Business model, in short
A **specialty optometry and rehabilitation clinic**, with optical retail alongside it. Revenue comes from:

1. **Assessments.** Comprehensive, neuro-optometric, visual processing and athlete vision exams are high-value and document-heavy.
2. **Therapy programmes.** A plan typically runs 12 to 36 weekly sessions plus home exercises. This is the recurring revenue core, and it depends on adherence and measured progress.
3. **Optical dispensing.** Spectacles, contact lenses and prosthetics: orders, labs, pick-ups.
4. **Sports vision.** Packages for athletes or teams.
5. **Specialty therapies.** Syntonics (light therapy) and programmes for children with special needs.

### What this means for the system
- The patients are mostly **children**, so every record has a **guardian**, and consent is given by a parent or guardian.
- Records are **longitudinal**: baseline, then progress re-tests every 8 to 12 sessions, then discharge. Progress charts matter more than single visits.
- **A small team** works it: two optometrists and two therapy staff are named on the site, plus likely front desk and optical staff. Data entry must be fast and work on a tablet in the therapy room.
- **Records are referred in and out**: from pediatricians, developmental pediatricians, occupational therapists, ophthalmologists and schools.
- **Home therapy** (Binovi home exercises) leads naturally to a **patient and parent portal**.

---

## 2. Regulatory frame (Philippines)

| Requirement | Source | Design consequence |
|---|---|---|
| Health information is **sensitive personal information** | RA 10173, Data Privacy Act 2012 | Lawful basis and consent captured per patient; access limited to people with a need to know; encryption at rest and in transit |
| Appoint a **Data Protection Officer**; register with the NPC where thresholds apply; report breaches within **72 hours** | NPC Circulars | DPO role in SharePoint; incident list with workflow; audit log retention |
| Processing children's data | DPA plus NPC guidance on minors | Guardian consent records; the portal shows a child's record only to verified guardians |
| Optometric records retention | RA 8050 (Optometry Law), DOH and PhilHealth practice. Assume **at least 10 years** from last visit, and **until 10 years after the age of majority** for minors (confirm with counsel) | Purview retention labels on records and documents, with disposition review |
| Right to access, correct and port data | DPA | Export of a patient summary (PDF) from the portal |

---

## 3. Recommended architecture: what "SharePoint intranet" should mean here

**Recommendation.** Do not build the EHR as plain SharePoint lists. Use the **Microsoft 365 / Power Platform stack, with SharePoint as the intranet and document layer**:

| Layer | Product | Why |
|---|---|---|
| **Intranet** (staff home, news, SOPs, training, forms) | **SharePoint Online** communication site | What SharePoint is best at: policies, clinical protocols, therapy activity library, HR |
| **Clinical documents** (consents, referral letters, scanned forms, VR reports, topography images) | **SharePoint document libraries** in a separate, restricted **Patient Records** site | Versioning, Purview sensitivity and retention labels, eDiscovery, metadata (Patient ID, Doc Type, Date) |
| **Structured EHR** (patients, guardians, encounters, refraction, binocular vision, therapy plans, sessions) | **Dataverse** (with Power Apps), or SharePoint lists with **strict item-level design** for a minimum viable version | Dataverse has row-level and field-level security, relational data, auditing and no 5,000-item view threshold. SharePoint lists strain with unique permissions per item and relational EHR data. |
| **Fluid front end** (this prototype) | **SPFx web part** (React) on the intranet, or a custom-page **Power App**. Data comes from Dataverse or SharePoint via PnPjs / Web API. | iOS-style UI, fast entry on tablets |
| **Scheduling** | **Microsoft Bookings** (connects to Teams and Outlook), or an appointments table in Dataverse | Walk-ins plus bookings; SMS and email reminders through Power Automate |
| **Workflows** | **Power Automate** | Consent expiry alerts, referral letter generation, re-test reminders, breach incident routing |
| **Client front end (phase 2)** | **Power Pages** (authenticated portal on Dataverse), or a separate web app using Entra External ID | Parents see appointments, Rx, home exercises, progress, invoices. Power Pages table permissions give each guardian their own child only. |
| **Compliance** | **Microsoft Purview**: sensitivity labels (*Confidential – Patient Health Information*), DLP (blocks external sharing of PHI and detects PH IDs such as PhilHealth numbers), retention labels, audit (Premium), Customer Key optional | Covers DPA safeguards |
| **Identity** | **Entra ID** with MFA, Conditional Access (compliant devices only for the Patient Records site), Privileged Identity Management for admins | Need to know, device trust |

### Information architecture (SharePoint)
```
QCPH Intranet (Communication site, hub)
├── Home: today's schedule, announcements, clinic KPIs
├── Clinical Protocols: exam SOPs, VT activity library (videos), referral templates
├── Optical: frame & lens catalogue, lab turnaround, inventory SOP
├── People & Training: CPD tracking, onboarding, policies (DPA, infection control)
└── Data Privacy Office: privacy notice, consent templates, breach register (DPO only)

QCPH Patient Records (Team site, NOT associated to the hub's nav, restricted)
├── Libraries: Consents · Referrals In · Referrals Out · Assessment Reports · Imaging · VR Session Exports
│   └── Default label: Confidential – Patient Health Information (encrypt, no external share)
└── Permissions: Clinicians (Contribute) · Front Desk (Read demographics docs only) · Optical (Rx docs only) · DPO (Read + audit)
```

### Core data model (Dataverse tables, or SharePoint lists for an MVP)
| Table | Key fields |
|---|---|
| **Patient** | MRN (QV-YYYY-####), name, DOB, sex, school/grade, PhilHealth / HMO, referral source, **sensitivity flag**, primary clinician |
| **Guardian** | name, relation, mobile, email, portal access (Y/N), consent signatory |
| **Consent** | type (treatment, data processing, photo/video, portal), signed by, date, expiry, file link (SharePoint) |
| **Encounter** | type (comprehensive, neuro-optometric, progress test, VT session, optical, sports), date, clinician, chief complaint, status, signed-off |
| **Refraction / VA** | OD/OS sphere, cylinder, axis, add, VA distance/near (6/x), PD |
| **Binocular Vision** | NPC (break/recovery cm), cover test (deviation in prism dioptres), stereo acuity (arc-sec), vergence ranges, accommodative amplitude, DEM/NSUCO tracking scores, CISS symptom score |
| **Therapy Plan** | diagnosis (ICD-10, e.g. H50.0, H51.1, H53.0), goals, planned sessions, frequency, home programme (Binovi), status |
| **Therapy Session** | session #, activities done, levels reached, compliance (home %), clinician notes, CISS re-score |
| **Optical Order** | Rx link, frame, lens type, lab, status (ordered → at lab → ready → released), balance due |
| **Access Log** | who, patient, action (view sensitive / export / print), timestamp. Comes from Purview or Dataverse auditing and is shown to the DPO. |

### Security model (need to know)
| Role | Demographics | Clinical notes | Rx | Documents | Export |
|---|---|---|---|---|---|
| Optometrist | ✔ | ✔ edit, sign | ✔ | ✔ | ✔ (logged) |
| Therapy assistant | ✔ | session notes only | read | therapy docs | ✗ |
| Front desk | ✔ | ✗ | ✗ | consents only | ✗ |
| Optical staff | name + contact | ✗ | ✔ read | Rx only | ✗ |
| DPO | masked | audit only | ✗ | audit | audit reports |
| Guardian (portal) | own child | summary only | ✔ | shared reports | own data PDF |

In the prototype, sensitive values (PhilHealth number, guardian contact, diagnosis detail) are **masked by default**. Revealing one adds an entry to the **access log**.

---

## 4. UI/UX direction: iOS 18, clean and minimal

| Decision | Choice | Rationale |
|---|---|---|
| Typeface | **SF Pro** on Apple devices (`-apple-system`), with **Inter** as the web fallback. Inter was designed for screens; its tall x-height and open apertures read well at small sizes. Numbers use **tabular figures** so Rx values line up. | The closest web match to iOS 18. A highly readable sans for long data-entry sessions. (Atkinson Hyperlegible is a good alternative if low-vision staff or patients matter; this is a vision clinic.) |
| Type scale | 34 large title · 22 title · 17 body · 15 secondary · 13 caption (the iOS Dynamic Type defaults) | Familiar hierarchy; body text never below 15 px |
| Color | iOS system palette: background #F2F2F7, grouped cells #FFFFFF, label #000 / secondary #3C3C43 at 60%, tint **Teal #30B0C7** (calm and clinical), red for alerts. Full dark mode. | High contrast (WCAG AA or better), restrained accent |
| Layout | iPad-style **split view**: sidebar → list → detail. On phones it collapses to a single column with a tab bar. | Matches how clinicians move: today → patient → encounter |
| Surfaces | **Inset grouped lists**, 10–12 px radii, frosted ("glass") navigation bars, bottom **sheets** for data entry | iOS 18 look and feel |
| Data entry | **Steppers** for Rx (0.25 D steps, axis 1–180), **segmented controls** for OD/OS and result categories, **toggles**, smart defaults that copy last values, **autosave** with a "Saved" status, inline validation | Fewer keystrokes, fewer errors, works by touch in the therapy room |
| Confidentiality cues | Sensitivity label pill on every record; masked fields with tap-to-reveal; lock icon on restricted documents | Makes privacy visible without friction |

---

## 5. Roadmap

| Phase | Weeks | Scope |
|---|---|---|
| 0. Foundations | 1–2 | M365 Business Premium tenant, Entra MFA and Conditional Access, Purview labels and DLP, DPO role, sites provisioned |
| 1. Intranet + documents | 3–5 | Communication site, protocol library, Patient Records site with labelled libraries, consent templates |
| 2. EHR MVP | 6–10 | Dataverse tables, the fluid SPFx / Power Apps front end (this prototype), exam and therapy forms, progress charts, audit view |
| 3. Scheduling + automation | 11–13 | Bookings, reminders, re-test alerts, optical order tracking |
| 4. Client portal | 14–20 | Power Pages for guardians: appointments, Rx, home programme and adherence, progress, documents, payments |
| 5. Integrations | later | Binovi (and Vivid Vision, if used) data import, PhilHealth / HMO claims export, Power BI clinic analytics |

**Licensing estimate** (small team of about 8): Microsoft 365 Business Premium (Purview, Intune, Defender), plus Power Apps Premium for clinicians who use Dataverse, plus Power Pages authenticated capacity for the portal. A SharePoint-lists-only MVP avoids Premium licences, but gives up field-level security and scales less well.

---

## 6. Prototype

`qcph-vision/index.html` is a single-file, iOS 18-style concept of the clinician front end:
Today dashboard · Patient list with search · Patient record (Summary / Exam / Therapy / Documents / Audit) · **New exam sheet** with steppers and autosave · Therapy session logging with a progress chart · Masked sensitive fields with an access log · **Guardian portal preview** (the phase 4 client front end) in a phone frame · Light and dark mode.

### Sources
- [88optical.com.ph home](https://88optical.com.ph/), [About](http://88optical.com.ph/about/) and [Contact](http://88optical.com.ph/contact/), read directly on 18 Dec 2026
- [88optical.com.ph services page](https://88optical.com.ph/services/)
- [Yelp listing, Calle Industria, Quezon City](https://www.yelp.com/biz/optical-88-quezon-city-2)
- [Vivid Vision provider listing: QCPH Vision Rehab and Development Center](https://www.seevividly.com/clinic/558/QCPH_Vision_Rehab_and_Development_Center)
- [Optical 88 (the unrelated Hong Kong chain), Wikipedia](https://en.wikipedia.org/wiki/Optical_88)
