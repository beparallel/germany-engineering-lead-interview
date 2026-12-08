# Engineering Lead, Germany: Product Build Case

This repository holds the material for Parallel's Product Build Case. The brief itself
is sent to you by email: read it first.

## What is here

`records/` contains 4 synthetic inpatient records from a German hospital. They are written
in English so that everyone can read them, but they follow German practice: ICD-10-GM codes,
German lab units, German hospital organisation. Each record is a folder of documents, as they
would sit in the hospital information system (KIS) for a patient **who is still in the hospital**:

| Folder | Patient | Admission reason |
| --- | --- | --- |
| [`records/case-01`](records/case-01) | 78, female | Pneumonia |
| [`records/case-02`](records/case-02) | 82, male | Femoral neck fracture after a fall |
| [`records/case-03`](records/case-03) | 67, male | Acute cholecystitis |
| [`records/case-04`](records/case-04) | 74, female | Shortness of breath, leg oedema |

Every folder has the same kinds of documents, though not all of them in every case:

- `00_case_header.md`: admission date, ward, diagnoses already documented
- `01_admission.md`: admission note
- `02_labs.md`: lab results, with dates
- `03_physician_notes.md`: physician progress notes
- `04_nursing_notes.md`: nursing notes
- `05_medication.md`: medication plan
- other reports (microbiology, imaging, operation report, nutrition assessment, echocardiography)

The records stop on the current day of the stay: there is no discharge letter yet.
Dates use the German format (day.month.year).

## Important

- **All data is fictitious.** Patients, physicians and the hospital ("Klinikum
  Musterstadt") are invented. Any resemblance to real people is a coincidence.
- The records are deliberately imperfect, like real ones: abbreviations, repetitions,
  routine notes with nothing to find.
- Use these files as they are. You are free to convert them to any format you need.
- During the on-site session, we will run your prototype on a record you have not seen,
  in the same format.

## Submitting

Send your memo and your code as explained in the email that came with the brief, at least
24 hours before the on-site session. Questions: reply to that email.
