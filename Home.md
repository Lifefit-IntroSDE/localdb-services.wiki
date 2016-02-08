Welcome to the localdb-services wiki!

Local database services handle all requests related to accessing data in local database. Below is the list of the exposed methods that can be accessed by other application/services through its WSDL. 

1. readPerson(int personId)  

2. authenticateUser(String email, String password)  

3. getPeopleList()  

4. getMeasureTypeList(String param1)  

5. getMeasureByName(String measureName)  

6. getPersonGoal(int personId)  

7. updatePersonGoal(Goal goal, int personId)  

8. savePersonGoal(Goal goal, int personId)  

9. updatePersonHealthMeasure(LifeStatus lifeStatus, int personId)  

10. savePersonHealthMeasure(LifeStatus lifeStatus, int personId)  

11. deletePersonHealthMeasure(LifeStatus lifeStatus, int personId)  

12. getHealthMeasureHistory(int personId, int measureId)  

13. saveHealthMeasureHistory(HealthMeasureHistory healthMeasureHistory)  

14. getPersonHealthMeasureById(int personId, int measureId)  

15. getAPIConfigByName(String apiName)  
