Assuming you have already got the ISAcreator code in your repository...

### Download Maven
Maven is a dependency management system. You should download version 2.2.1 from the Maven site. [[http://www.apache.org/dyn/closer.cgi/maven/source/apache-maven-2.2.1-src.zip]]. Follow the instructions in the README.txt file to install it on your system...don't worry, it's not difficult.

### Run Commands 
To build the tool you should run this maven command
```
mvn clean assembly:assembly
```

This command will also run the tests on the code. You can skip the tests by adding _-Dmaven.test.skip=true_ to the command. 