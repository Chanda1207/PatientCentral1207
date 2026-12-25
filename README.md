# SMART Patient App

The purpose of this patient-facing SMART on FHIR app is to give patients access to their health information in one location. This demonstration connects to the SMART Health IT R4 sandbox, displays the available patient records, and can create a SMART Health Link to a patient-record document.

**Launch the app:** https://chanda1207.github.io/PatientCentral1207/

**Repository:** https://github.com/Chanda1207/PatientCentral1207

The app is a demonstration for exploring sample patient records and sharing a snapshot; it is not intended for clinical use or as a substitute for medical advice.

## Launch instructions

1. **URL:** Open https://chanda1207.github.io/PatientCentral1207/. It redirects to the patient sign-in page.
2. **Sandbox:** The app connects to the SMART Health IT R4 sandbox (`launch.smarthealthit.org`) using sample patient data. No launcher setup is needed: `launch.html` already contains the sandbox settings.
3. **Launch:** Choose the preselected sample patient, Mrs. Paula Kuvalis, and complete the sandbox sign-in and authorization prompts. The app then opens the patient summary. To use another sample patient, select **Choose a different sample patient** from the app's sign-out screen, or open the [patient picker](https://chanda1207.github.io/PatientCentral1207/launch/launch.html), and follow its instructions.
4. **Settings:** The launch configuration is built into the app; no manual setup is needed for the hosted version:

   | Setting | Value |
   | --- | --- |
   | Launch type | Standalone patient launch |
   | FHIR version | R4 |
   | Sandbox | SMART Health IT R4 simulator |
   | Client ID | `my_web_app` (public client; no client secret) |
   | Redirect URL for the default launch | `https://chanda1207.github.io/PatientCentral1207/index.html` |
   | Patient | Mrs. Paula Kuvalis by default, or another sample patient selected through the picker |
   | Authorization scopes | `launch/patient openid fhirUser` and patient read access for Patient, AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation, Encounter, DiagnosticReport, Procedure, CarePlan, Goal, Practitioner, Organization, and Appointment |

## FHIR data retrieval and use

After authorization, the app reads the selected patient and searches the sandbox for patient-scoped FHIR R4 resources. It follows pagination links to retrieve available results.

| FHIR resource | How the app uses it |
| --- | --- |
| Patient | Name, date of birth, demographics and contact information |
| Observation | Vitals and test results |
| Condition, AllergyIntolerance, MedicationRequest, Immunization | Problems, allergies, medications and immunizations |
| Encounter, Appointment | Visits and appointments, including future appointments |
| DiagnosticReport, Procedure, CarePlan, Goal | Reports, procedures, care plans and health goals |
| Practitioner, Organization | Provider and facility details linked to visits and appointments |

When the user selects **Create health link**, the app refreshes the record, builds a FHIR document from the retrieved resources, resolves included references, and encrypts the document before uploading it to the SMART Health Link demo service. It reports an error if required data cannot be loaded or a referenced resource is missing.

## SMART workflow and settings

The app uses a standalone SMART launch. It requests patient access through the sandbox, returns to the app after authorization, and retrieves the selected patient's data using the authorized FHIR client. The client ID, redirect URL, scopes, and other settings are listed in the [launch instructions](#launch-instructions).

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
