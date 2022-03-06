# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
*The student should add an activity diagram here summarising the program activities*  
![Activity Diagram](https://github.com/JRL97/ConsoleApps15/blob/master/ConsoleAppProject/App02/Diagrams%20and%20Screenshots/Activity%20Diagram.PNG)
### UML Class Diagram (10 Marks)
*The student should add a full class diagram here*  
![Class Diagram](https://github.com/JRL97/ConsoleApps15/blob/master/ConsoleAppProject/App02/Diagrams%20and%20Screenshots/Class%20Diagram.PNG)
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![Starting App](https://github.com/JRL97/ConsoleApps15/blob/master/ConsoleAppProject/App02/Diagrams%20and%20Screenshots/Screenshot1.PNG)      
![Inputting Values](https://github.com/JRL97/ConsoleApps15/blob/master/ConsoleAppProject/App02/Diagrams%20and%20Screenshots/Screenshot2.PNG)  
![Outputting Results](https://github.com/JRL97/ConsoleApps15/blob/master/ConsoleAppProject/App02/Diagrams%20and%20Screenshots/Screenshot3.PNG)  
![BAME Message](https://github.com/JRL97/ConsoleApps15/blob/master/ConsoleAppProject/App02/Diagrams%20and%20Screenshots/Screenshot4.PNG)  

  
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 | 17.23 | Results are not rounded but are close to expected.  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 | 17.84 | Results are not rounded but are close to expected.  |
| 03 | Normal weight min | height = 1.625, weight = 50.0 | BMI = 18 | 18.93 | Results are not rounded but are close to expected. |
| 04 | Normal Weight max | height = 1.625, weight = 65.9 | BMI = 24 | 24.96 | Results are not rounded but are close to expected. |
| 05 | Overweight min | height = 1.625, weight = 68.2 | BMI = 25 | 25.83 | Results are not rounded but are close to expected. |
| 06 | Overweight max | height = 1.625, weight = 77.3 | BMI = 29 | 29.27 | Results are not rounded but are close to expected. |
| 07 | Obese 1 min | height = 1.625, weight = 79.5 | BMI = 30 | 30.11 | Results are not rounded but are close to expected. |
| 08 | Obese 1 max | height = 1.625, weight = 90.9 | BMI = 34 | 34.42 | Results are not rounded but are close to expected. |
| 09 | Obese 2 min | height = 1.524, weight = 81.8 | BMI = 35 | 35.22 | Results are not rounded but are close to expected. |
| 10 | Obese 2 max | height = 1.524, weight = 90.9 | BMI = 39 | 39.14 | Results are not rounded but are close to expected. |
| 11 | Obese 3 min | height = 1.524, weight = 93.2 | BMI = 40 | 40.13 | Results are not rounded but are close to expected. |
| 12 | Obese 3 max | height = 1.524, weight = 97.7 | BMI = 42 | 42.07 | Results are not rounded but are close to expected. |
| 13 | Underweight min | height = 5'4", weight = 100 | BMI = 17 | 17.23 | Results are not rounded but are close to expected. |
| 14 | Underweight max | height = 5'4", weight = 105 | BMI = 18 | 17.84 | Results are not rounded but are close to expected. |
| 15 | Normal weight min | height = 5'4", weight = 110 | BMI = 18 | 18.93 | Results are not rounded but are close to expected. |
| 16 | Normal Weight max | height = 5'4", weight = 145 | BMI = 24 | 24.96 | Results are not rounded but are close to expected. |
| 17 | Overweight min | height = 5'4", weight = 150 | BMI = 25 | 25.83 | Results are not rounded but are close to expected. |
| 18 | Overweight max | height = 5'4", weight = 170 | BMI = 29 | 29.27 | Results are not rounded but are close to expected. |
| 19 | Obese 1 min | height = 5'4", weight = 175 | BMI = 30 | 30.11 | Results are not rounded but are close to expected. |
| 20 | Obese 1 max | height = 5'4", weight = 200 | BMI = 34 | 34.42 | Results are not rounded but are close to expected. |
| 21 | Obese 2 min | height = 5'0", weight = 180 | BMI = 35 | 35.22 | Results are not rounded but are close to expected. |
| 22 | Obese 2 max | height = 5'0", weight = 200 | BMI = 39 | 39.14 | Results are not rounded but are close to expected. |
| 23 | Obese 3 min | height = 5'0", weight = 205 | BMI = 40 | 40.13 | Results are not rounded but are close to expected. |
| 24 | Obese 3 max | height = 5'0", weight = 215 | BMI = 42 | 42.07 | Results are not rounded but are close to expected. |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. A web version of the app could be made.
2. The console app only allows text output, there is no way to display a BMI chart or table. 
3. Changes could be made to the code to allow for different subgroups such as children or pregnant women. 
4. An extension that allows a user to return to the app selection screen could be added. At the moment the user is required to restart the app to choose again. 
5. BMI calculators often take into consideration additional information before providing a user with their BMI. The application could be changed to include other factors such as age, regular exercise and ethnicity into the calculation. 