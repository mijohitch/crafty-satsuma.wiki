The GP Connect demonstrator test data is designed to reflect a variety of data statuses and permutation rather than to be clinically correct. The test data is intended to expose features of the FHIR resources so as to support technical and clinical testing of consumer systems prior to and during assurance. The test data will evolve with changes in the specification or additional scenarios identified to support testing. It is not intended to cover every data permutation but to provide a useful, cross-section of common cases. Some scenarios may be specific to some providers but not all.

[Link to clinical safety page](https://github.com/mijohitch/crafty-satsuma/blob/master/pages/clinical_safety/designprinciples_clinical_safety_principles.md)

[Link to Medications consumer test data spreadsheet](https://github.com/mijohitch/crafty-satsuma/blob/master/pages/clinical_safety/Medications%20consumer%20test%20data%20v0.1.xlsx)

Allergies and adverse reactions

Medication and medical devices

This section lists the medication included in the test data and describes the some of the features the record is provided to demonstrate. The full details of each record can be seen in the supporting data spreadsheet which has the data extracted from the JSON response in a more readily viewable format. Reference values are included in the hidden columns to make it easier to find the medication in the JSON file if required.
All medications were recorded as VMP unless otherwise stated.

Atorvastatin 20mg tablets

This is a repeat medication which has a single issue and the plan is set to expire by date. The expiry date is in the past and the issue is complete.

Search? 

Note: as this was authorised to expire by date only, there is an authorisation expiry date for the plan but there isn’t an authorised repeats value. 
Amoxicillin 250mg capsules
This is an acute medication ordered in the past as a delayed prescription (denoted by the prescription type ‘delayed-prescribing’) which was subsequently completed the course duration. The statement, plan and order all have a status of ‘completed’ and the medication will be absent if a medication request is sent with a recent search from date.
Omeprazole 20mg gastro-resistant capsules
This is a repeat medication authorised for 12 issues, which has had the plan changed after the first and only issue of the medication. The medication was authorised and issued as 28 capsules at one a day for 28 days. The plan was then amended to 14 capsules at one a day for 14 days, thus the quantity and duration have been changed which the dosage instructions remaining the same. 
The change can be seen in the difference between the medicationRequest with intent of plan and the medicationRequest of intent order. The medicationStatement includes an extension denoting the last change date and the medicationStatement dosage information incorporates warning text detailing that a change has occurred and the change date. The change date and warning is not present in the medicationRequest plan. 
Note: this scenario may be represented in a different way by some providers who will generate additional authorisations / plans where a change has occurred, thus all orders will reflect the associated plan / statement details in such cases
The prescription also includes patient and prescriber notes against the statement, plan and order.
Salbutamol 100micrograms/dose inhaler CFC free
This is a repeat medication which expires by date. The expiry date is in the future, so the medication has an active status. It has been issued twice. The first issue shows as complete as it has a validity period end date in the past. The second issue has an active status as the validity end date is in the future. This medication can be used to observe the medication date search feature that all issues of a medication are returned when the medication repeat course falls within the date search parameters. This means that using a date to search which falls within the validity period of the second ‘active’ issue will return the medication along with both the first and second issue regardless of the first issue having an end date prior to the date search value.
Furosemide 40mg tablets
This is a repeat medication which has expired by date. The medication was authorised for two repeats which have both been issued.
Original JSON was extracted when it was active so needs editing or re-extraction or this text needs to reflect it had not expired
Rosuvastatin 20mg tablets
This is a repeat medication which has been stopped. The medication was authorised for 6 issues but was stopped after the first issue. The medication can be identified as stopped from its status of ‘stopped’. The date and reason it is stopped can be found in the medicationRequest plan statusReason date and statusReason reason. 
The medication was authorised for 6 issues, but it also includes an authorisation expiry date.
Note that the end date for the statement and plan are earlier than the medicationRequest order end date as the former reflect the date the repeat was stopped but the latter reflects the full course of the issue.
This medication includes a patient instruction note. 
Paracetamol 500mg capsules
This is an acute medication which has completed the course. The medication can be seen as having completed its course from the status which is ‘completed’ in all resource and the end date in all resources is in the past. This medication may be absent if a date search is undertaken with a date near to the current date.
Co-codamol 15mg/500mg tablets
This is an acute medication which was prescribed by someone other than the registered GP practice (as registered at the time of the prescription). This is denoted by a prescribing agency type of ‘prescribed-by-another-organisation’. The agency may be included as well, in this case it is recorded as ‘Hospital’. This medication does not include an order as the issue of the medication was not prescribed by the GP.  
Contour TS testing strips
This is a repeat dispense medication. It is authorised for 6 repeats and orders are included for all six repeats. The first issue is dated such that the course should be finished and that order has a ‘completed’ status. The second order should be current and has an ‘active’ status. All future orders also have an ‘active’ status. The orders dates run continuously as they are automatically generated and reflect the schedule for the issues as different from orders for a standard repeat which are the actual prescription issue dates.
Last issued date
It includes a patient instructions note.
The medication was recorded using the AMP: Contour TS testing strips (Ascensia Diabetes Care UK Ltd). 
Bendroflumethiazide 2.5mg/5ml oral suspension
This is an acute, delayed prescribe medication denoted by the prescription type ‘delayed-prescribing’. This is dated for issue in the future. The status is ‘active’. The order is included with its future dispense validity start date.
It includes patient and prescriber instruction notes.
Ascorbic acid 100mg tablets
This is a repeat medication where the first two prescriptions were issued at the same time. It has been authorised for 7 issues and only the first two have been issued. It also has an authorisation expiry date. The orders are nearly identical being dated the same and having the same dosage information but are unique orders (different identifiers). The two orders issued have a ‘completed’ status as the start date plus the dispense duration date in the past but the statement and plan have an ‘active’ status and not end date as there are further repeats to issue and the authorisation has not been stopped.
AMOXICILLIN capsules 250mg
This is an acute medication which has been selected as a non dm+d code. It is provided with the SNOMED drug degrade code 196421000000109 and display name ‘Transfer-degraded medication entry’. The selected medication name is provided in the text element of the medication code entry.
Magic Tincture
This is an acute medication which was recorded as a free text entry (not from a drug dictionary). It is provided with the SNOMED drug degrade code 196421000000109 and display name ‘Transfer-degraded medication entry’. The entered text for the medication is provided in the text element of the medication code entry.
It includes a patient instructions note.
Priadel 200mg modified-release tablets
This is a repeat medication. It is authorised for 6 repeats and only the first one has been issued. The first issue validity end date (start date plus dispense duration) is in the future so it has an ‘active’ status.  
This includes a change warning but no changes are present between the plan and order.
The medication was recorded using the AMP: Priadel 200mg modified-release tablets (Essential Pharma M).
Cocois ointment
This is a repeat dispense medication. It has 6 authorised issues. As it is a repeat dispense, it shows as 6 issued, but some of these are future dated, so the course is not complete and has a status of ‘active’. An authorisation expiry date is also included.
Last issued date
The medication was recorded using the AMPP: Cocois ointment (RPH Pharmaceuticals AB) 40 gram. The medication SNOMED CT code relates to the AMPP. The source GP system displays the product to its user in the AMP form, which is provided in the medication code text element: Cocois ointment (RPH Pharmaceuticals AB). The medication uses a quantity type of ‘pack of 40 gram(s)’ and quantity of 1, reflecting the medication code item already incorporating a pack quantity.
Paracetamol 500mg capsules
This is an acute medication. 
The medication differs from the previous paracetamol, as this prescription was recorded as the VMPP: Paracetamol 500mg capsules 100 capsule.
The medication SNOMED CT code relates to the VMPP. The source GP system displays the product to its user in the VMP form, which is provided in the medication code text element: Paracetamol 500mg capsules. The medication uses a quantity type of ‘pack of 100 capsule(s)’ and quantity of 1, reflecting the medication code item already incorporating a pack quantity.
Timolol 0.25% eye drops
This is an acute medication.
The medication was recorded using the VMPP: Timolol 0.25% eye drops 5 ml.
The medication SNOMED CT code relates to the VMPP. The source GP system displays the product to its user in the VMP form, which is provided in the medication code text element: Timolol 0.25% eye drops The medication uses a quantity type of ‘pack of 5 mls’ and quantity of 1, reflecting the medication code item already incorporating a pack quantity.


Alternative format for the guidance (obviously sample format not complete)
Delayed Prescribe
This is an acute medication which is recorded with an issue date in the future at the point of prescribing. A delayed prescribe medication can be identified from the following data elements
-	MedicationRequest.extension(prescriptiontype) (plan / order) = delayed-prescribing
Examples in the test file
-	Amoxicillin 250mg capsules
-	Bendroflumethiazide 2.5mg/5ml oral suspension
Prescribed Elsewhere
This is a medication which was prescribed by an organisation other than the patient’s registered GP practice (at the time of the prescription). A medication prescribed elsewhere can be identified by from the following elements
-	MedicationStatement.extension(prescribingAgency) = prescribed-by-another-organisation
It may have the following additional characteristics
-	The agency who prescribed the medication may be included in the text element of the extension
Examples in the test file
-	Co-codamol 15mg/500mg tablets (prescribing agency type is ‘Hospital’)
AMPP / VMPP
This is a medication recorded in a form which includes the pack size in the entered medication item. There are not specific indicators for this medication item format. It can only be determined through interpretation of the unique medication item code e.g. SNOMED CT code (Medication.code).
It may have the following characteristics
-	The dispense quantity may be returned as a quantity of packs rather than units of the medication
-	The dispense quantity type may be the pack size for example ‘1 pack of 100 capsule(s)’
Examples in the test file
-	AMPP: SNOMED code 2284311000001102 (Cocois ointment (RPH Pharmaceuticals AB) 40 gram)
-	VMPP: SNOMED code 9709511000001108 (Paracetamol 500mg capsules 100 capsule)
-	VMPP: SNOMED code 1122411000001107 (Timolol 0.25% eye drops 5 mls)

