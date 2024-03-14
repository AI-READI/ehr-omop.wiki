# AI-READi Extension Vocabulary and Concept Table

## AI-READi Vocabulary Table - Entry for AI-READi vocabulary table

|vocabulary_id|vocabulary_name|vocabulary_reference | vocabulary_version|vocabulary_concept_id|
| -------- | ------- |--------| -------- | ------- |
|AI-READI| AI-READI Extension Vocabulary | ai-readi generated |2024-3-13 | 100 |

## AI-READi Extension Concept Table Example
* Each ai-readi custom concept id is created in 2bil range with data element that require extension concepts

| concept_id | concept_name | domain_id| vocabulary_id| concept_class_id| standard_concept| concept_code| valid_start_date| valid_end_date|invalid_reason|
| -------- | ------- |--------| -------- | ------- | -------- | ------- |--------| -------- | ------- |
| 2005200007 | Do you use lifestyle changes to control your A1C and blood glucose levels? Examples: regular exercise, avoiding sugary foods and beverages, eating a balanced diet with lots of vegetables, sticking to a consistent eating schedule | Observation | AIREADI |  screening_survey | S  | 2024-03-01 | 2099-12-31 | null |
|2005200008 | What is your ancestry or ethnic origin? (Examples: Italian, Jamaican, African American, Cambodian, Cape Verdean, Cherokee, Navajo, Nez Pearce, Norwegian, Dominican, French Canadian, Haitian, Korean, Lebanese, Polish, Nigerian, Mexican, Taiwanese, Ukrainian, and so on.) | Observation| AIREADI | screening_survey | S  |2024-03-01 | 2099-12-31 | null |


## Example of Observation domain row using the N3C extension concept 
* Example of the mapped data elements in the observation domain for the N3C:LongCOVIDSpecialtyVisit concept

| observation_id | observation_date| observation_datetime| person_id| provider_id| qualifier_source_value| unit_source_value| value_as_number| visit_detail_id| visit_occurrence_id| value_as_string| observation_source_value| observation_concept_id| observation_source_concept_id| observation_type_concept_id| qualifier_concept_id| unit_concept_id| value_as_concept_id| observation_concept_name| observation_source_concept_name| observation_type_concept_name|qualifier_concept_name|unit_concept_name|value_as_concept_name|data_partner_id |
| -------- | ------- |--------| -------- | ------- | -------- | ------- |--------| -------- | ------- |-------- | ------- |--------| -------- | -------| -------- | ------- |--------| -------- | ------- | -------- | ------- |--------| -------- | ------- |
|{generated is - programmatically} | {clinic_visit_date   from file} | null | {person_id   from file} || null | null | null | null | null| null | null|   2005200007 | 2005200007 | 32817| null| null| null| Do you use lifestyle changes to control your A1C and blood glucose levels? Examples: regular exercise, avoiding sugary foods and beverages, eating a balanced diet with lots of vegetables, sticking to a consistent eating schedule | Do you use lifestyle changes to control your A1C and blood glucose levels? Examples: regular exercise, avoiding sugary foods and beverages, eating a balanced diet with lots of vegetables, sticking to a consistent eating schedule | EHR| null | null| null | < data_partner_id> |









































































