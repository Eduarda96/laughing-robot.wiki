#Install Java

Open Windows PowerShell and type:

> java -version
If the message is similar to this one:

java version "1.8.0_144"
Java(TM) SE Runtime Environment (build 1.8.0_144-b01)
Java HotSpot(TM) 64-Bit Server VM (build 25.144-b01, mixed mode)
Go to the next step. If Java is not installed, abort this testing!

Get latest release

#Go to:

https://github.com/Eduarda96/laughing-robot/wiki/Testing/_editand 
download the latest release.

#Run

java -cp sum-0.0.2-SNAPSHOT.jar s2b.tst.sum.App


##Test Case

#Test Case 001

|Action|Expected|
|----------|--------------|
|Type '0' in first | |
|Type '0' in second |Total soma:0.0|

#Test Case 002

|Action|Expected|
|----------|--------------|
|Type '1' in first | |
|Type '0' in second |Total soma:1.0|

#Test Case 003

|Action|Expected|
|----------|--------------|
|Type '0.5' in first | |
|Type '0.5' in second |Total soma:1.0|

#Test Case 004

|Action|Expected|
|----------|--------------|
|Type '-10' in first | |
|Type '0' in second |Total soma:ERRO|

#Test Case 005

|Action|Expected|
|----------|--------------|
|Type '0' in first | |
|Type '-10' in second |Total soma:ERRO|

