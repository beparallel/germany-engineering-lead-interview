# Engineering Lead, Germany: Product Build Case

This repository holds the material for Parallel's Product Build Case. The brief itself
is sent to you by email: read it first.

## What is here

`records/` contains 4 synthetic inpatient records, written in German, in the style of a
German hospital. Each record is a folder of documents, as they would sit in the hospital
information system (KIS) for a patient **who is still in the hospital**:

| Folder | Patient | Admission reason |
| --- | --- | --- |
| [`records/fall-01`](records/fall-01) | 78, female | Pneumonia |
| [`records/fall-02`](records/fall-02) | 82, male | Femoral neck fracture after a fall |
| [`records/fall-03`](records/fall-03) | 67, male | Acute cholecystitis |
| [`records/fall-04`](records/fall-04) | 74, female | Shortness of breath, leg oedema |

Every folder has the same kinds of documents, though not all of them in every case:

- `00_stammdaten.md`: case header (admission date, ward, diagnoses already documented)
- `01_aufnahme.md`: admission findings
- `02_labor.md`: lab results, with dates
- `03_aerztlicher_verlauf.md`: physician progress notes
- `04_pflegebericht.md`: nursing notes
- `05_medikation.md`: medication plan
- other findings (microbiology, imaging, surgery report, nutrition screening)

The records stop on the current day of the stay: there is no discharge letter yet.

## Important

- **All data is fictitious.** Patients, physicians and the hospital ("Klinikum
  Musterstadt") are invented. Any resemblance to real people is a coincidence.
- The records are deliberately imperfect, like real ones: abbreviations, repetitions,
  routine notes with nothing to find.
- Use these files as they are. You are free to convert them to any format you need.
- During the on-site session, we will run your prototype on a record you have not seen,
  in the same format.

## Submitting

Upload your memo and your code on the form linked in the brief, at least 24 hours before
the on-site session. Questions: reply to the email the case came with.
