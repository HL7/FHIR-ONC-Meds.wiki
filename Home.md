ONC Medication IG Outline:
1.	Use Cases:
a.	Patient and Provider access to a patient’s (“active”) medication list (see 3. Below on defining what the list is)
i.	Part of this use case is access to patient’s medication Administration list.
1.	MU 2015 § 170.302(d).Maintain active medication list.Enable a user to electronically record, modify, and retrieve a patient's active medication list as well as medication history for longitudinal care.
2.	Regulation Text Medication list. Enable a user to record, change, and access a patient's active medication list as well as medication history: (i) Ambulatory setting. Over multiple encounters; or (ii) Inpatient setting. For the duration of an entire hospitalization.
a.	Active Medication List – A list of medications that a given patient is currently taking. 
b.	“medication history” -include a record of prior modifications to a patient’s medications
c.	Reference
i.	https://www.healthit.gov/sites/default/files/2015Ed_CCG_a7-Medication-list.pdf
ii.	https://www.healthit.gov/sites/default/files/170_315_a7_medication_list_v10_1.pdf

ii.	Actors: Providers/Patient/EHR
iii.	Resources
1.	Potentially all med resources
2.	Realistically med, medstatement and maybe medrequest
iv.	Terminology:  RXNorm
b.	Patient or Provider adding new medication to patient’s (“active”) medication list
i.	Involves write access
ii.	Actors: Providers/Patient/HER
iii.	Resources
1.	Potentially all med resources
2.	Realistically med, medstatement and maybe medrequest
iv.	Terminology:  RXNorm
c.	<new use case> ( from Friday’s discussion?)
These last two are not likely to be implemented soon so are low priority.
d.	Dispense medication from Pharmacy
i.	Actors: Providers/EHR
ii.	Resources
1.	MedDispense
iii.	Terminology:  RXNorm
e.	Create new outpatient Prescription
i.	Actors: Providers/EHR
ii.	Resources
iii.	MedRequest, Using Workflow (Task) resource for instance?
iv.	Terminology:  RXNorm
2.	Guidance and Profiles for
a.	MedicationAdministration and MedicationDispense

i.	Use DSTU2 DAF as template
1.	Narrow to mandatory elements like in Argonaut: 
e.g. Each MedicationAdministration/Dispense must have: 
1.	a patient
2.	a status
3.	a date or date range – likely whenHandedOver for Dispense
4.	a medication
5.	? who administrated – not sure this would be a must – may depend on who was able to view
6.	Quantity
7.	Days Supply
May have
8.	who dispensed – practitioner and organization
9.	Dosage Instruction
10.	

( is very much like MedicationStatement)
ii.	Context:

1.	MedAdmin:
a.	Primary use:  InPatient setting recording of administration by “filler”
i.	What does it replace in V2 and CCDA? – in V2 – RAS event type
b.	Secondary use:  re-reporting the event (in lieu of MedicationStatement )
i.	When to do this instead of MedicationStatement
2.	MedDispense
a.	Primary use: 
i.	 InPatient hospital setting recording of dispense by “filler”
1.	Replaces V2 RXD message
2.	New prescription request • Change of new prescription • Cancel of prescription • Refill/renewals
ii.	Community Pharmacy setting recording of dispense by “filler”
1.	US mandate to use NCPDP Script
2.	Not a FHIR use case
b.	Secondary use:  re-reporting the event  ( in lieu of MedicationStatement )
i.	When to do this instead of MedicationStatement?
ii.	Need NCPDP mapping to at least the mandatory elements.
iii.	How does this wind up as a MedicationStatement – see workflows below
iv.	How does this wind up on a MedicationList – medication List below
3.	Guidance on Medication List
a.	Active vs Medication History vs All medications
i.	Active: see above
ii.	History: see above
iii.	All   = active, ordered but not given, past
iv.	Clarify if OK to just use medication Statement for "active" meds
v.	Guidance on who responsible for ‘deciding’ active – the server and client.
b.	How to deal with the “Not-Given” medications
4.	Lifecycle Diagrams for Medication Resources
a.	Transition from Order to Dispense/Admin to Statement
b.	How to treat the not given.

Notes:

MAR details include:
•	Administrative/Demographics
•	Patient Name (often Surname, First name or similar)
•	Treating team details
•	Allergies
•	Other, variable - weight, special diet, oxygen therapy, application time of topical local anaesthetic e.g. EMLA
•	Prescription Details
•	Drug name
•	Dosage strength
•	Route
•	Frequency
•	Medication indication / Diagnosis
•	Prescribing doctor details, signature
•	Day by day chart where carers/nurses administering medications can sign when medication has been given

