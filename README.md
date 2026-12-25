# SMART Patient App

This SMART on FHIR app is intended for patients who want to access their health information in one location. Its main feature is a patient summary that brings available information, such as vitals, test results, medications, visits, and appointments, together in one view. The app retrieves the selected patient's FHIR data from the SMART Health IT R4 sandbox and displays it in organized sections. At the user's request, it refreshes that data to create an encrypted SMART Health Link to a patient-record document.

**Launch the app:** https://chanda1207.github.io/PatientCentral1207/

**Repository:** https://github.com/Chanda1207/PatientCentral1207

The app is a demonstration for exploring sample patient records and sharing a snapshot; it is not intended for clinical use or as a substitute for medical advice.

## Launch instructions

1. **URL:** Open `https://chanda1207.github.io/PatientCentral1207/launch.html` to start patient sign-in.
2. **Sandbox:** The app connects to the SMART Health IT R4 sandbox (`launch.smarthealthit.org`) using sample patient data.
3. **Launch mode:** Standalone patient launch.

## FHIR data retrieval and use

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

When the user selects **Create health link**, the app refreshes the record, builds a FHIR document from the retrieved resources, resolves included references, and encrypts the document before uploading it to the SMART Health Link demo service. It reports an error if required data cannot be loaded or a referenced resource is missing.

## SMART workflow and settings

The app uses a standalone SMART launch. It requests patient access through the sandbox, returns to the app after authorization, and retrieves the selected patient's data using the authorized FHIR client. The launch configuration is built into the app; no manual setup is needed for the hosted version.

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

## Accurate and understandable information

- Records come from the selected patient's sandbox data. A missing reading or an empty category means none was returned; it does not prove that the patient has no such condition or history. The app does not invent missing measurements.
- Results and other dated records are grouped by date, with future appointments listed first. Some displayed numeric values are rounded for readability; the shared document's structured FHIR resources preserve the source values.
- Height, weight, BMI and temperature have unit selectors where matching readings are available. Height in inches also shows feet and inches. BMI in lb/in² is a literal unit conversion and is much smaller than the familiar BMI value in kg/m².
- Shared Card Details presents height, weight, BMI and temperature in both supported units when their source units are recognized. A health link is a snapshot: create a new link after the underlying record changes.

## Responsible development

- **Use sample data only.** This app uses a public sandbox and demonstration services; it is not intended for real patient information or clinical decisions.
- **Share carefully.** The app encrypts shared documents, but the health link and QR code contain the information needed to open them. Anyone who receives the link can access the shared record; share it only with intended recipients.
- **Know the limits.** The app depends on the sandbox, external libraries, the public [SMART Health Link demo API](https://api.vaxx.link), and the [viewer](https://viewer.tcpdev.org/). Availability, data completeness, and compatibility depend on those services. Do not assume this demonstration meets production security or regulatory requirements.
- **Review changes.** The [source repository](https://github.com/Chanda1207/PatientCentral1207) makes the implementation available for review. Test changes with sample data, verify launch and shared-card behavior, and avoid committing credentials or real patient data.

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

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation, Encounter, DiagnosticReport, Procedure, CarePlan, Goal, Practitioner, Organization, and Appointment. Practitioner and Organization records are included only to resolve references on the selected patient's Encounters and Appointments. The app builds a FHIR patient-record document from the loaded patient resources and resolves references to entries within that document before creating a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html). The encrypted link is hosted on the public [SHL demo API](https://api.vaxx.link) and can be opened in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
