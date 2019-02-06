## Avro for serializing and deserializing data using Avro Java API without code generation.

### 1. Defining a Schema

Avro schemas are defined using JSON. The avro schema for our sample data is defined as below (StudentActivity.avsc):

{
    "namespace": "com.rishav.avro",
    "type": "record",
    "name": "StudentActivity",
    "fields": [
        {
            "name": "id",
            "type": "string"
        },
        {
            "name": "student_id",
            "type": "int"
        },
        {
            "name": "university_id",
            "type": "int"
        },
        {
            "name": "course_details",
            "type": {
                "name": "Activity",
                "type": "record",
                "fields": [
                    {
                        "name": "course_id",
                        "type": "int"
                    },
                    {
                        "name": "enroll_date",
                        "type": "string"
                    },
                    {
                        "name": "verb",
                        "type": "string"
                    },
                    {
                        "name": "result_score",
                        "type": "double"
                    }
                ]
            }
        }
    ]
}

### 2. Now we will use Avro Java API for serializing and deserializing data.

		public class AvroExampleWithoutCodeGeneration {
		
			public void serialize() throws JsonParseException, JsonProcessingException, IOException {
		
				InputStream in = new FileInputStream("resources/StudentActivity.json");
		
				// create a schema
				Schema schema = new Schema.Parser().parse(new File("resources/StudentActivity.avsc"));
				// create a record to hold json
				GenericRecord AvroRec = new GenericData.Record(schema);
				// create a record to hold course_details 
				GenericRecord CourseRec = new GenericData.Record(schema.getField("course_details").schema());
				// this file will have AVro output data
				File AvroFile = new File("resources/StudentActivity.avro");
				// Create a writer to serialize the record
				DatumWriter<GenericRecord> datumWriter = new GenericDatumWriter<GenericRecord>(schema);		         
				DataFileWriter<GenericRecord> dataFileWriter = new DataFileWriter<GenericRecord>(datumWriter);
		
				dataFileWriter.create(schema, AvroFile);
		
				// iterate over JSONs present in input file and write to Avro output file
				for (Iterator it = new ObjectMapper().readValues(
						new JsonFactory().createJsonParser(in), JSONObject.class); it.hasNext();) {
		
					JSONObject JsonRec = (JSONObject) it.next();
					AvroRec.put("id", JsonRec.get("id"));
					AvroRec.put("student_id", JsonRec.get("student_id"));
					AvroRec.put("university_id", JsonRec.get("university_id"));
		
					LinkedHashMap CourseDetails = (LinkedHashMap) JsonRec.get("course_details");
					CourseRec.put("course_id", CourseDetails.get("course_id"));
					CourseRec.put("enroll_date", CourseDetails.get("enroll_date"));
					CourseRec.put("verb", CourseDetails.get("verb"));
					CourseRec.put("result_score", CourseDetails.get("result_score"));
		
					AvroRec.put("course_details", CourseRec);
		
					dataFileWriter.append(AvroRec);
				}  // end of for loop
		
				in.close();
				dataFileWriter.close();
		
			} // end of serialize method
		
			public void deserialize () throws IOException {
				// create a schema
				Schema schema = new Schema.Parser().parse(new File("resources/StudentActivity.avsc"));
				// create a record using schema
				GenericRecord AvroRec = new GenericData.Record(schema);
				File AvroFile = new File("resources/StudentActivity.avro");
				DatumReader<GenericRecord> datumReader = new GenericDatumReader<GenericRecord>(schema);
				DataFileReader<GenericRecord> dataFileReader = new DataFileReader<GenericRecord>(AvroFile, datumReader);
				System.out.println("Deserialized data is :");
				while (dataFileReader.hasNext()) {
					AvroRec = dataFileReader.next(AvroRec);
					System.out.println(AvroRec);
				}
			}
		
			public static void main(String[] args) throws JsonParseException, JsonProcessingException, IOException {
				AvroExampleWithoutCodeGeneration AvroEx = new AvroExampleWithoutCodeGeneration();
				AvroEx.serialize();
				AvroEx.deserialize();
			}
		}

## Avro for serializing and deserializing data using Avro Java API with code generation.

The java code for serializing and deserializing data with generating the code for schema is similar to above code except that in previous code we were assiging values to a GenericRecord and in this one we are assigning values to the generated Avro object:

[
Note: We need to use either Avro command line tools or Maven Avro plugin to generate the avro objects from its SCHEMA.
]

`public class AvroExampleWithCodeGeneration {`
	`public void serialize() throws JsonParseException, JsonProcessingException, IOException {`

		`InputStream in = new FileInputStream("resources/StudentActivity.json");`

		`// create a schema`
		`Schema schema = new Schema.Parser().parse(new File("resources/StudentActivity.avsc"));`
		`// create an object to hold json record`
		`StudentActivity sa = new StudentActivity();`
		`// create an object to hold course_details`
		`Activity a = new Activity();`
		
		`// this file will have AVro output data`
		`File AvroFile = new File("resources/StudentActivity.avro");`
		`// Create a writer to serialize the record`
		`DatumWriter<GenericRecord> datumWriter = new GenericDatumWriter<GenericRecord>(schema);		         `
		`DataFileWriter<GenericRecord> dataFileWriter = new DataFileWriter<GenericRecord>(datumWriter);`

		`dataFileWriter.create(schema, AvroFile);`

		`// iterate over JSONs present in input file and write to Avro output file`
		`for (Iterator it = new ObjectMapper().readValues(`
				`new JsonFactory().createJsonParser(in), JSONObject.class); it.hasNext();) {`

			`JSONObject JsonRec = (JSONObject) it.next();`
			`sa.setId((CharSequence) JsonRec.get("id"));`
			`sa.setStudentId((Integer) JsonRec.get("student_id"));`
			`sa.setUniversityId((Integer) JsonRec.get("university_id"));`

			`LinkedHashMap CourseDetails = (LinkedHashMap) JsonRec.get("course_details");`
			`a.setCourseId((Integer) CourseDetails.get("course_id"));`
			`a.setEnrollDate((CharSequence) CourseDetails.get("enroll_date"));`
			`a.setVerb((CharSequence) CourseDetails.get("verb"));`
			`a.setResultScore((Double) CourseDetails.get("result_score"));`

			`sa.setCourseDetails(a);`

			`dataFileWriter.append(sa);`
		`}  // end of for loop`

		`in.close();`
		`dataFileWriter.close();`

	`} // end of serialize method`

	`public void deserialize () throws IOException {`
		`// create a schema`
		`Schema schema = new Schema.Parser().parse(new File("resources/StudentActivity.avsc"));`
		`// create a record using schema`
		`GenericRecord AvroRec = new GenericData.Record(schema);`
		`File AvroFile = new File("resources/StudentActivity.avro");`
		`DatumReader<GenericRecord> datumReader = new GenericDatumReader<GenericRecord>(schema);`
		`DataFileReader<GenericRecord> dataFileReader = new DataFileReader<GenericRecord>(AvroFile, datumReader);`
		`System.out.println("Deserialized data is :");`
		`while (dataFileReader.hasNext()) {`
			`AvroRec = dataFileReader.next(AvroRec);`
			`System.out.println(AvroRec);`
		`}`
	`}`

	`public static void main(String[] args) throws JsonParseException, JsonProcessingException, IOException {`
		AvroExampleWithoutCodeGeneration AvroEx = new AvroExampleWithoutCodeGeneration();
		AvroEx.serialize();
		AvroEx.deserialize();
	`}`

`}`