# Running Ontology Example.
Clone the Ontology repository on your machine.

`git clone https://github.com/project-spinoza/ontology.git`
# How to build the application

Navigate to the ontology directory and run the following command

`mvn clean compile package`
#Running the application
Run the following command from the root directory

`java -jar target/ontology-v1.0-fat.jar tweets.txt ontologies.json`

# Result
The final result will be stored in `result.txt` file, at root directory of project. 

`result.txt` file will contain useful information something like `frequency` of term, `overallFrequency` of term etc.

