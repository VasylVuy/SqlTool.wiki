# Clone
 git clone https://github.com/VasylVuy/SqlTool.git
# Make sure that JAVA_HOME is set to JDK 
eg. JAVA_HOME equals C:\Program Files\Java\jdk1.8.0_161
# build with maven
mvn install
# Go to target folder and run the tool example:
C:\SqlTool\sql-tool\target>java -jar sql-tool-1.0-SNAPSHOT.jar [LocalWork].[dbo].[Person] [LocalWork].[dbo].[Person1] [Name],Age [Name],Age [Name],Age,SSN [Name],Age,SSN

# Parameters: 
1. left table name
2. right table name
3. left table comma separated list of primary keys
4. right table comma separated list of primary keys
5. left table comma separated list of all columns (including primary keys)
6. right table comma separated list of all columns (including primary keys)

# Generates sql scripts in c:/temp/left_right_time.txt
