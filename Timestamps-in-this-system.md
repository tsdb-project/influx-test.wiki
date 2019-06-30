### Timestamps in this system

There are several timestamps used in this system such as the timestamp of every EEG record, the test time of each CSV file, the arrest time of each patient, the chart time of every medication record. They are not in the same time zone. This part shows how the system handles the time zone problem.

#### Timestamp of EEG record

The timestamp of EEG record is an series number which represents UTC time in the CSV file，the integer part represent the number of days after 1899/12/30, and the decimal part represent the proportion of the time in a day, you can change the format of cells in excel to see the actual timestamp. It is saved as UTC time in both MySQL and Influx database. When it is shown on the frontend, it would be transformed into ET (Eastern Time). It would also be transformed into ET for export.

#### Test time of each CSV file

The test time of each CSV file which is also called as header time is eastern time. It is the time when this CSV file is created. Generally, the time difference between the header time and the timestamp of the first EEG record should not be longer than an hour.

#### Arrest time of each patient

The arrest time is when the patient is sent to ICU. It is also eastern time. This time should be earlier than any other timestamps of this patient.

#### Chart time of every medication record

In the MySQL database, we saved medication records about every patient. They include the name, dose, time of every medicine a patient took. The timestamp of this record is also eastern time. For medication query which can export the aggregation result of EEG records around one medication record, the timestamp of EEG records would be transformed to ET.