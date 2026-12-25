# SMART Patient App

**1. Working app and clear purpose:** This SMART on FHIR app is intended for patients who want to access their health information in one location. Its main feature is a patient summary that brings available information, such as vitals, test results, medications, visits, and appointments, together in one view. The app retrieves the selected patient's FHIR data from the SMART Health IT R4 sandbox and displays it in organized sections. At the user's request, it refreshes that data to create an encrypted SMART Health Link to a patient-record document.

**Changes from the starter app:**

- Added more information from the patient record.
- Organized the information into a patient-friendly dashboard with updated formatting and colors.
- Added dropdowns so patients can switch between familiar measurement units.

**Launch the app:** https://chanda1207.github.io/PatientCentral1207/

**Repository:** https://github.com/Chanda1207/PatientCentral1207

The app is a demonstration for exploring sample patient records and sharing a snapshot; it is not intended for clinical use or as a substitute for medical advice.

## Launch instructions

1. **First URL to open:** `https://chanda1207.github.io/PatientCentral1207/launch.html` (starts patient sign-in).
2. **Sandbox:** The app connects to the SMART Health IT R4 sandbox (`launch.smarthealthit.org`) using sample patient data.
3. **Launch mode:** Standalone patient launch.
4. **Sign in:** Select the sample patient and follow the sandbox sign-in and authorization prompts.
5. **View the app:** After the redirect, open a section of the patient summary to view its information.
6. **Create a SMART Health Link:** Return to the full summary, select **Create health link** near the bottom of the page, then scan the QR code or open the link to view the shared record.

## 2. FHIR data retrieval and use

After authorization, the app reads the selected patient and searches the sandbox for patient-scoped FHIR R4 resources. It follows pagination links to retrieve available results.

The requests below are relative to the sandbox FHIR base URL; `{patient-id}` is the selected patient's ID. Searches also request `_count=20` and follow any next-page links.

| FHIR resource | Requests | How the app uses it |
| --- | --- | --- |
| Patient | `GET Patient/{patient-id}` | Name, date of birth, demographics and contact information |
| Observation | `GET Observation?patient={patient-id}&_sort=-date` | Vitals and test results |
| Condition | `GET Condition?patient={patient-id}` | Problems |
| AllergyIntolerance | `GET AllergyIntolerance?patient={patient-id}` | Allergies |
| MedicationRequest | `GET MedicationRequest?patient={patient-id}` | Medications |
| Immunization | `GET Immunization?patient={patient-id}` | Immunizations |
| Encounter | `GET Encounter?patient={patient-id}` | Visits |
| Appointment | `GET Appointment?patient={patient-id}` | Appointments, including future appointments |
| DiagnosticReport | `GET DiagnosticReport?patient={patient-id}` | Diagnostic reports |
| Procedure | `GET Procedure?patient={patient-id}` | Procedures |
| CarePlan | `GET CarePlan?patient={patient-id}` | Care plans |
| Goal | `GET Goal?patient={patient-id}` | Health goals |
| Practitioner, Organization | Included in Encounter and Appointment searches when returned by the server | Provider and facility details linked to visits and appointments |

Encounter searches request `_include=Encounter:participant` and `_include=Encounter:service-provider`; appointment searches request `_include=Appointment:actor` to retrieve linked resources.

**Resource relationships:** Searches are scoped to the selected Patient. Encounter and Appointment references can link visits to practitioners and facilities, whose details are shown when available. DiagnosticReport `result` references are matched to retrieved Observation resources so their results can appear within the report; those observations also remain visible in their own category.

When the user selects **Create health link**, the app refreshes the record, builds a FHIR document from the retrieved resources, resolves included references, and encrypts the document before uploading it to the SMART Health Link demo service. It reports an error if required data cannot be loaded or a referenced resource is missing.

## 3. SMART workflow and settings

The app uses a standalone SMART launch. It requests patient access through the sandbox, returns to the app after authorization, and retrieves the selected patient's data using the authorized FHIR client. The launch configuration is built into the app; no manual setup is needed for the hosted version.

The app uses the SMART on FHIR JavaScript client library, [**fhirclient.js**](https://docs.smarthealthit.org/client-js/) and [**3.0.1**](https://docs.smarthealthit.org/client-js/), for authorization and FHIR requests.

| Component | In the app |
| --- | --- |
| Launch type | Standalone patient launch |
| FHIR version | R4 |
| Sandbox | SMART Health IT R4 simulator |
| Client ID | `my_web_app` (public client; no client secret) |
| Scopes | `launch/patient openid fhirUser` and patient read access for Patient, AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation, Encounter, DiagnosticReport, Procedure, CarePlan, Goal, Practitioner, Organization, and Appointment |
| Redirect URL for the default launch | `https://chanda1207.github.io/PatientCentral1207/index.html` |
| Starting authorization | `launch.html` calls `FHIR.oauth2.authorize()` to begin sign-in with the sandbox |
| Completing authorization | `index.html` calls `FHIR.oauth2.ready()` after the redirect to obtain the authorized FHIR client |

## 4. Accurate and understandable information

- Records come from the selected patient's sandbox data. A missing reading or an empty category means none was returned; it does not prove that the patient has no such condition or history. The app does not invent missing measurements.
- Results and other dated records are grouped by date, with future appointments listed first. Some displayed numeric values are rounded for readability; the shared document's structured FHIR resources preserve the source values.
- Height, weight, BMI and temperature have unit selectors where matching readings are available. Height in inches also shows feet and inches. BMI in lb/in² is a literal unit conversion and is much smaller than the familiar BMI value in kg/m².
- Shared Card Details presents height, weight, BMI and temperature in both supported units when their source units are recognized. A health link is a snapshot: create a new link after the underlying record changes.

## 5. Responsible development

### Synthetic patient data

The SMART Health IT sandbox provides synthetic sample patient records for testing and demonstration. These records are not a substitute for real clinical records and may be incomplete or contain unrealistic information. Use sample data only; this app is not intended for real patient information or clinical decisions.

### Secret protection

The app starts SMART sign-in through the sandbox and uses a public client ID; it does not require a client secret. The FHIR client handles authorization in the browser rather than placing access tokens or passwords in the app's source code. Signing out clears session storage for the app's origin in the current browser tab.

Do not commit access tokens, passwords, private keys, or other secrets to the public repository. Before submitting or sharing screenshots, logs, URLs, or other materials, remove credentials, authorization codes, tokens, and sensitive information. Keep any credentials needed for development tooling in an appropriate secret manager or protected environment, not in browser code or submitted files. If a secret is exposed, revoke or rotate it.

### Limitations

- The app reads available resources for one selected patient from the configured sandbox; it does not combine records from multiple health systems or modify the source record.
- The displayed record depends on what the sandbox returns. Missing data is not proof that a condition, medication, or measurement does not exist.
- A SMART Health Link is a snapshot, not a live record. The encrypted document is hosted on the public demo API (`https://api.vaxx.link`) and opened through the viewer (`https://viewer.tcpdev.org/`); the app depends on those services and external libraries being available.
- The health link and QR code contain the information needed to open the shared record. Anyone who receives the link can access it, so share only with intended recipients.
- This demonstration should not be assumed to meet production security or regulatory requirements. Test changes with sample data and verify both launch and shared-card behavior.

## 6. Demonstrating “Kill the Clipboard”

This feature is intended to make available patient information easier to share instead of repeatedly copying it onto forms.

1. Follow the launch instructions and sign in with a sandbox sample patient.
2. Open the summary sections to show the information available for that patient.
3. Select **Create health link** and wait for the QR code and link to appear.
4. Scan the QR code or open the link, then review the shared Card Details in the viewer.

**Information used and shared:** The app uses the selected patient's available FHIR records, including demographics, vitals, results, conditions, allergies, medications, immunizations, visits, appointments, and other listed record categories. The shared document can also include linked providers and facilities. The contents depend on what the sandbox returns.

**How it works:** The app refreshes the patient data, assembles and encrypts a FHIR document, and uploads the encrypted document to a demonstration hosting service. The QR code opens a viewer link containing the information needed to retrieve and decrypt that snapshot.

**How it reduces repeated entry:** A patient can share the same summary for someone else to review instead of manually copying available details each time. This is a demonstration of sharing: a recipient may still need to verify information or enter it into their own system.

**What works now:** A patient can view sandbox data and create a QR code or link to a shared snapshot when the required services are available. The structured view preserves source values.

**Possible future improvements:** Support secure connections to real healthcare systems, combine information from multiple organizations, and enable compatible provider systems to import shared data. These capabilities are not currently implemented.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Shows a patient summary and can create a SMART Health Link to a patient-record document. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. Follow the [launch instructions](#launch-instructions) to sign in with a sample patient. Open a dashboard card to view its records, then use **Back to full summary**, **Previous**, **Next**, or the browser navigation buttons to move between sections. To verify sharing, create a health link and open the resulting link or QR code.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
