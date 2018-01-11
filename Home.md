# 1. Welcome to the Wall-e

*Wall-e*  is an automation script execution robot.

# 2. What is Wall-e for?
*Wall-e* is usefull tool to automate repetitive tasks like:
* navigate between of web pages getting url, clicking links, sending/getting text to/from datafields
* fulfillment of web pages forms based on Excel worksheets
* extract data from html tables into Excel worksheets


# 3. Command line arguments

```
C:\> java -jar wall-e.jar
Missing required option: f
usage: wall-e [options]
 -1,--param#1 <arg>      parameter #1 - use %1% to reference inside script
 -2,--param#2 <arg>      parameter #2 - use %2% to reference inside script
 -3,--param#3 <arg>      parameter #3 - use %3% to reference inside script
 -4,--param#4 <arg>      parameter #4 - use %4% to reference inside script
 -5,--param#5 <arg>      parameter #5 - use %5% to reference inside script
 -6,--param#6 <arg>      parameter #6 - use %6% to reference inside script
 -7,--param#7 <arg>      parameter #7 - use %7% to reference inside script
 -8,--param#8 <arg>      parameter #8 - use %8% to reference inside script
 -f,--scriptfile <arg>   script file to be executed
 -h,--help               shows usage help message
 -H,--help-command       shows script language sintax help
```


# 4. Wall-e Script Language

 Command                 | Parameter(s) | Description                              |
| ---------------------- | ------------ | ---------------------------------------- |
| **clear**              |              | Clear the content of last web element found |
| **click**              |              | Click on the last web element found         |
| **loadTableFrom**      | *tableName*, *dataSourceType*, *dataSource* | Load into *tableName* symbol data from datasource. When *dataSourceType* is `excel` Then *dataSource* is Excel filename specification. When *dataSourceType* is `htmlTable` Then *dataSource* is xPath of table web element to be loaded |
| **findElementByXPath** | *xPath*      | Find an web element on the current page using xPath expression |
| **get**                | *url*        | Get url                                       |
| **restoreTextFrom**    | *variable*   | Restore text attribute value from variable to last web element found |
| **selectOptionBy**     | *optionByType*, *optionByValue* | Select a combo-box with option. When *optionByType* is `visiableText` Then *optionByValue* is combo-box visible text to be selected. When *optionByType* is `index` Then *optionByValue* is combo-box index position to be selected. When *optionByType* is `value` Then *optionByValue* is combo-box value to be selected. |
| **sendKeys**           | *keysToSend* | Send *keysToSend* to the last web element found |
| **storeTextInto**      | *variable*   | Store into a variable the text value of last web element found |
| **wait**               | *millisecs*  | Wait millisecs amount of time                 |


# 5. Usage Examples


# 6. License
GNU GENERAL PUBLIC LICENSE - Version 3.0

# 7. References
* [[http://toolsqa.com/selenium-ide-tutorial/]]
* [[http://www.software-testing-tutorials-automation.com/p/selenium-webdriver.html]]
* [[https://github.com/uklimaschewski/EvalEx]]
* [[https://www.tutorialspoint.com/compiler_design/compiler_design_symbol_table.htm]]

----

![wall-e](https://github.com/josemarsilva/wall-e/blob/master/doc/images/wall-e.jpg) 
