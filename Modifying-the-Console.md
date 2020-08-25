* If you want to add information that the console receives: create a new class to implement **org.xper.console.ExperimentMessageHandler**. Example: org.xper.classic.TrialExperimentMessageHandler
    * The console reads data from behmsg. Depending on what you need to do, you might need to create a new message class. For example, I created org.xper.allen.console.SaccadeTargetMessage to draw on the console the location of a target. 

* If you want to change what is drawn on the main console screen (where the eye locations are drawn), create a new class to extend **org.xper.classic.TrialExperimentConsoleRenderer**. (Example: org.xper.allen.console.SaccadeExperimentConsoleRenderer)
    * Your new class will need a new drawCanvas() that calls the methods to draw the new elements to your console. 
    * Your new class will also need a messageHandler as a dependency (this can be the same new messageHandler in bullet point #1). 

