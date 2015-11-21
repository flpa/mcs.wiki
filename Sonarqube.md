## About Sonarqube
Sonarqube is a tool for static code analysis. That means it analyzes source code without executing and detects problems and bad practices based on a set of defined rules.

For more information, see
http://www.sonarqube.org/

## Our Configuration
We're using Sonarqube via Gradle and for now, running local Sonarqube instances should suffice. 

## Running Sonarqube checks
Running the checks requires a local Sonarqube server instance. It can be downloaded at http://www.sonarqube.org/downloads/. After unpacking, the server can be started without any further configuration (in evaluation mode, without a real database-backend)

The command
```
gradle sonarqube
```
runs the checks, results are available at http://localhost:9000

## Initial tests

Initially, our Sonarqube dashboard looks quite good. No critical issues has been found in our sample code :-)
![Initial status](http://stud14.technikum-wien.at/~if14b048/itp3/mcs-sonar_001.png)
![Initial status detailed](http://stud14.technikum-wien.at/~if14b048/itp3/mcs-sonar_002.png)

After adding an artificial blocker issue, Sonarqube complains:
![Added blocker bug](http://stud14.technikum-wien.at/~if14b048/itp3/mcs-sonar_003.png)

However, standard Sonarqube code duplication detection does not seem to work as good as expected. Apparently, only repeating statements of 10+ lines are detected. (Source: https://stackoverflow.com/questions/32633108/sonarqube-doesnt-generate-duplications-information)

This means that these two methods are not detected as duplications:
```java
        public int calco() {
                int i = 1;
                int j = 2;
                int res = 0;
                res = i * j;
                res += i;
                res *=5;

                res -=j;
                res*=res;
                return res;
        }

        public int calci() {
                int i = 1;
                int j = 2;
                int res = 0;
                res = i * j;
                res += i;
                res *=5;

                res -=j;
                res*=res;
                return res;
        }
```

These are detected as duplications:

```java
        public int calco() {
                int i = 1;
                int j = 2;
                int res = 0;
                res = i * j;
                res += i;
                res *=5;

                res -=j;
                res*=res;
                res++; 
                res++;
                res++;
                res++;
                return res;
        }

        public int calca() {
                int i = 1;
                int j = 2;
                int res = 0;
                res = i * j;
                res += i;
                res *=5;

                res -=j;
                res*=res;
                res++;
                res++;
                res++;
                res++;
                return res;
        }
```

It might be possible to improve duplication detection via plugins (e.g. https://stackoverflow.com/a/23487452) but for now we'll just try working with Sonarqube standards.