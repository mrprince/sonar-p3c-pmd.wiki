**1.Package jar**  
`git clone https://github.com/mrprince/sonar-p3c-pmd.git`  
`mvn package`   
**2.Download sonarqube-7.0**  
`wget https://sonarsource.bintray.com/Distribution/sonarqube/sonarqube-7.0.zip`  
**3.Install puglin**  
put generate sonar-pmd-plugin-2.6.jar into extensions\plugins  
run `bin\linux-x86-64\sonar.sh`  
**3.Config**  
Add new Quality Profiles - "p3c", click "Activate More" button, search keyword "[p3c]", active all rules.  
enjoy!!


