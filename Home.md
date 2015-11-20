# Running Ontology Example
This particular example is implemented in Java(A high-level programming language).

### Cloning Ontology example project
Clone the Ontology repository on your machine

`git clone https://github.com/project-spinoza/ontology.git`
### How to build the application

Navigate to the ontology directory and run the following command

`mvn clean compile package`
### Running the application
Run the following command from the root directory

`java -jar target/ontology-v1.0-jar-with-dependencies.jar tweets.txt ontologies.json`

### Result
The final result will be stored in `results.txt` file, at root directory of project 


