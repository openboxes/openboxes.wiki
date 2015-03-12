If you have any issues with installing (or using) OpenBoxes, please send an email to support@openboxes.com.  We will document all installation issues here, linking to relevant issue where necessary.

## Problem: Error executing git describe
```
grails.mail.enabled: 'false'
2015-03-12 18:45:58,335 [main] INFO cfg.Environment - Hibernate 3.3.1.GA
2015-03-12 18:45:58,350 [main] INFO cfg.Environment - hibernate.properties not found
2015-03-12 18:45:58,355 [main] INFO cfg.Environment - Bytecode provider name : javassist
2015-03-12 18:45:58,370 [main] INFO cfg.Environment - using JDK 1.4 java.sql.Timestamp handling
[copy] Copying 1 file to C:\Users\Hemanth kumar.P\.grails\1.3.7\projects\openboxes-master
2015-03-12 18:46:09,857 [main] INFO warehouse._Events - Setting build date, build number, and revision number ...
2015-03-12 18:46:09,869 [main] ERROR warehouse._Events - Error executing git describe 
java.io.IOException: Cannot run program "git": CreateProcess error=2, The system cannot find the file specified
```

## Solution(s): 
* Install git (recommended) 
* Comment out line 42 in scripts/_Events.groovy (hack)