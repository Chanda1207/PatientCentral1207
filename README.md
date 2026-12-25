# SMART Patient App

A patient-facing SMART on FHIR app for GitHub Pages. The patient signs in against the SMART Health IT R4 sandbox. The app displays a patient summary and can create a SMART Health Link to a broader patient-record document.

**[Launch the app](https://chanda1207.github.io/PatientCentral1207/)** · **[View the repository](https://github.com/Chanda1207/PatientCentral1207)**

## Launch instructions

1. **URL:** Open the [app launch URL](https://chanda1207.github.io/PatientCentral1207/). It redirects to the patient sign-in page.
2. **Sandbox:** The app connects to the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/) using sample patient data.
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

Use sample data only. SMART Health Links created by the app are encrypted and hosted on a public demonstration service.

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
3. After deployment, open the app to go directly to the SMART sandbox sign-in with Mrs. Paula Kuvalis configured in the patient selector. Choose Paula to view her summary. Use **Choose a different sample patient** to select another record; patient names are read from FHIR. After sign-in, the app shows the summary dashboard with a distinct soft color for each section card. Selecting a section link or card opens a section-only page. Use **Back to full summary**, **Previous**, **Next**, or the browser Back/Forward buttons to move between pages. List cards preview items vertically. The Patient section includes address and contact information, language, and marital status when present. Numeric test results display at up to two decimal places, except pain-severity readings, which display as whole numbers. Vitals, test results, immunizations, visits, appointments, diagnostic reports, procedures, care plans, and goals are grouped by date. Upcoming appointments appear first when present; other records are newest first, with patient-friendly date headings such as Jan 5, 2025. Visits and appointments show provider and facility details when available. Diagnostic reports and their linked observations remain visible in their respective categories; overlapping records are not removed. Vitals use clinical labels and units, including blood pressure in systolic/diastolic format, pulse in bpm, respiratory rate in breaths per minute, and oxygen saturation in percent. Height, weight, BMI, and temperature selectors appear beside readings in the vitals and test-results lists and previews, and update all readings of that type. They offer centimeters/inches (including a feet-and-inches equivalent when inches are selected), kilograms/pounds, kg/m²/lb/in², and °C/°F, respectively. The BMI imperial value is a literal lb/in² conversion and is therefore much smaller than the familiar BMI index. SMART Health Link Card Details displays both units, including feet and inches for height, while its structured view preserves source values and precision. **Create health link** refreshes the patient data from FHIR, builds a patient-record document from all displayed categories and linked providers/facilities, rewrites references to resources inside the document, encrypts it, hosts it on the public [SHL demo API](https://api.vaxx.link), and shows a QR code you can scan. Link creation stops with an error if a referenced resource is missing rather than publishing a broken reference.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation, Encounter, DiagnosticReport, Procedure, CarePlan, Goal, Practitioner, Organization, and Appointment. Practitioner and Organization records are included only to resolve references on the selected patient's Encounters and Appointments. The app builds a FHIR patient-record document from the loaded patient resources and resolves references to entries within that document before creating a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html). The encrypted link is hosted on the public [SHL demo API](https://api.vaxx.link) and can be opened in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
