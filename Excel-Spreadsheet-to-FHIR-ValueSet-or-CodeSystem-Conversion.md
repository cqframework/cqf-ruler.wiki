Command line tool that converts Excel spreadsheet of terminology information into FHIR ValueSets or CodeSystems.

## Usage
- Build project: `mvn install`
- Call from command line:
  - Flags (default value):
    - -b - beginning row of terminology content (0)
    - -o - oid column index (0)
    - -s - code system column index (1)
    - -v - version column index (2)
    - -c - code column index (3)
    - -d - display column index (4)
    - -u - code system url column index (1) 
    - -cs - specify CodeSystem conversion (false)
    - -outDir - directory where files are saved (src/main/resources/valuesets/)
  - Example calls: 

    For ValueSet Conversion
    ```
    mvn exec:java -Dexec.mainClass="org.opencds.cqf.helpers.XlsxToValueSet" -Dexec.args="src/test/resources/org/opencds/cqf/test.xlsx -b=1 -s=3 -v=4 -c=5 -d=6"
    ```
    For CodeSystem Conversion
    ```
    mvn exec:java -Dexec.mainClass="org.opencds.cqf.helpers.XlsxToValueSet" -Dexec.args="src/test/resources/org/opencds/cqf/test.xlsx -b=1 -o=8 -u=7 -v=4 -c=5 -d=6 -cs -outDir=src/main/resources/codesystems/"
    ```