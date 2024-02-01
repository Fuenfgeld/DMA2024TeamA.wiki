### Patients
| | Column Name | Data Type | Required? | Description |
|-|-------------|-----------|-----------|-------------|
🔑 | Id | UUID | true | Primary Key. Unique Identifier of the patient.
  | BirthDate | Date (YYYY-MM-DD) | true | The date the patient was born.
  | DeathDate | Date (YYYY-MM-DD) | false | The date the patient died.
  | Age | Integer | true | Patients Age
  | Race | String | true | Description of the patient's primary race.
  | Gender | String | true | Gender. M is male, F is female.
  | BirthPlace | String | true | Name of the town where the patient was born.
  | County | String | false | Patient's address county.
  | Income | Numeric | true | Annual income for the Patient.

### County
| | Column Name | Data Type | Required? | Description |
|-|-------------|-----------|-----------|-------------|
 🔑 | County | String | true | County the patient lives in.
  | Population | integer | true | Population of the county.
  | Density | integer | true | Population density in the county in XXX.
  | Seaside | Bool | true | Information if the county has a seaside.


### Covid
| | Column Name | Data Type | Required? | Description |
|-|-------------|-----------|-----------|-------------|
 🔑| Start | Date (YYYY-MM-DD) | true | The date the patient was infected with Covid.
  | Stop | Date (YYYY-MM-DD) | false | The date the Covid infection was over.
  | duration | days | true | The duration the patient was infected.

### SEVITScore
| | Column Name | Data Type | Required? | Description |
|-|-------------|-----------|-----------|-------------|
 🔑 | Beatmung | bool | true | The information if the usage of a ventilator was needed.|
|  | Sauerstoff |bool | true | The information if oxygen was supplied.|
|  | Death | bool | true | The information if the patient died.|
|  | Medications | bool | true | The information if the patient got Medications|
|  | Symptome |string | true | The symptoms a patient had.|
|  | Laborwerte | string | true | The laboratory values.|
|  | Encounter | string | true | Encounter class.|





