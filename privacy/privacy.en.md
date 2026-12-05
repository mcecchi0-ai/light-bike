PRIVACY POLICY OF Light-Bike

Last updated: December 5, 2026

1. DATA CONTROLLER

The Data Controller of personal data is:

Marco Cecchi, M. Eng.

Email: mcecchi0@gmail.com

Address:

Via Pegaso n. 1/M, 47923, Rimini, ITALY

2. PURPOSE OF THE APPLICATION

Light-Bike is an application intended for monitoring cycling activity, analyzing sports performance, and displaying fitness and general wellness metrics.

The Application is not intended for medical, diagnostic, or clinical purposes.

3. DATA PROCESSED

Depending on the features used, the Application may process the following categories of data:

Data provided directly by the user

weight;

height;

age;

sex;

FTP (Functional Threshold Power);

resting heart rate (RHR);

maximum heart rate;

API credentials and custom model/endpoint settings voluntarily configured by the user for AI workout generation;

other information voluntarily entered.

Data generated during sporting activities

heart rate;

power;

cadence;

speed;

distance;

altitude;

GPS data;

routes;

training data;

derived metrics and statistics (such as CTL, ATL, and TSB).

Technical data

device model;

operating system version;

information necessary for the operation of the Application.

4. HEALTH DATA

Some information processed locally by the Application (such as heart rate metrics) may be considered health-related data under Article 9 of Regulation (EU) 2016/679 ("GDPR").

Such data is processed locally on the user's device exclusively to enable the functionality requested by the user and is never transmitted to external AI/LLM services for automatic workout generation.

5. PROCESSING METHODS

The Application is designed according to the principle of data minimization.

Except as expressly stated in this notice, processing is carried out locally on the user's device.

Automatic Workout Generation (AI / LLM Feature)

The Application includes an optional feature that generates cycling workouts in .zwo format using a Large Language Model (LLM).

User-initiated activation: This feature is inactive by default and performs no network requests unless the user explicitly configures an API key (and, optionally, a custom model or endpoint) and triggers workout generation.

Minimized payload: When the user initiates workout generation, the Application compiles a request containing only static athlete performance parameters (such as weight and FTP), current training load metrics (CTL, ATL, TSB), and summary metrics of the last five activities over time. Heart rate data (such as resting heart rate, maximum heart rate, or activity heart rate), GPS tracks, and direct personal identifiers are never included in these requests.

Destination: The request is sent directly to the LLM service configured by the user (either the default model selected in the Application using the user's API key, or a custom/self-hosted model or endpoint specified by the user). The generated .zwo file is then saved and displayed locally on the user's device.

6. LEGAL BASIS FOR PROCESSING

Personal data is processed on the basis of one or more of the following conditions:

performance of the service requested by the user (including local tracking and user-initiated .zwo workout generation);

user consent, where required by applicable law;

compliance with legal obligations;

legitimate interests of the Controller, where applicable.

7. DATA SHARING

The Controller does not sell or commercialize users' personal data.

Data is not transmitted to servers managed by the Controller.

Data leaves the user's device only when the user explicitly initiates an external action, such as:

configuring an API key/endpoint and requesting automatic .zwo workout generation through an LLM provider or custom endpoint;

exporting or syncing data with third-party sports platforms.

In such cases, the transmitted data is processed according to the privacy policy and terms of the provider or endpoint chosen by the user.

8. INTEGRATION WITH THIRD-PARTY SERVICES AND AI PROVIDERS

The Application may allow integration with external services such as sports and training platforms, as well as user-configured LLM APIs or custom AI endpoints.

When the user voluntarily authorizes or configures such integrations:

sports platform connections take place through secure authorization protocols (e.g., OAuth);

LLM workout generation requests are authenticated using the API key or endpoint settings provided directly by the user;

shared data is strictly limited to what is necessary for the requested functionality;

subsequent processing by the external provider or endpoint is governed by that provider's policies and terms.

The Controller does not operate or control external LLM providers or user-configured endpoints and is not responsible for processing carried out independently by those services.

9. DATA RETENTION

Data processed locally—including user-configured API credentials and generated .zwo workout files—remains stored on the user's device until deleted by the user or until the Application is uninstalled.

Where the user chooses to transmit data to third-party services or user-configured LLM endpoints, the retention periods established by those providers or endpoints shall apply.

10. SECURITY

The Controller adopts reasonable technical and organizational measures to protect processed data on the device.

However, no IT system can guarantee absolute security.

The user acknowledges that risks may arise from:

hardware failures;

software vulnerabilities;

unauthorized access to the device;

loss or theft of the device;

events beyond the Controller's control.

11. DATA SUBJECT RIGHTS

Where provided by the GDPR, the user may exercise the following rights:

access to personal data;

rectification of inaccurate data;

erasure of data;

restriction of processing;

objection to processing;

data portability;

withdrawal of previously granted consent.

Requests may be sent to the contact details indicated in this notice.

12. COMPLAINTS

The user has the right to lodge a complaint with the competent supervisory authority pursuant to Article 77 GDPR.

For users residing in Italy, the competent authority is the Italian Data Protection Authority.

13. MINORS

The Application is not intended for individuals under 16 years of age.

If the Controller becomes aware of the collection of personal data from minors in violation of applicable law, such data will be deleted to the extent reasonably possible.

14. CHANGES TO THIS PRIVACY POLICY

The Controller reserves the right to modify this Privacy Policy at any time.

Updated versions will be made available through the Application or through the project's official channels.

Continued use of the Application following publication of changes constitutes acknowledgment of the new version of the Privacy Policy.

15. CONTACTS

For any questions regarding this Privacy Policy, please contact the Controller using the details provided in Section 1.
