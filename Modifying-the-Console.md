* If you want to add information that the console receives: create a new class to implement **org.xper.console.ExperimentMessageHandler**. Example: org.xper.classic.TrialExperimentMessageHandler
    * The console reads data from behmsg via the ExperimentMessageHandler class. Depending on what you need to do, you might need to create a new message class. For example, I created org.xper.allen.console.SaccadeTargetMessage to draw on the console the location of a target. 

* If you want to change what is drawn on the main console screen (where the eye locations are drawn), create a new class to extend **org.xper.classic.TrialExperimentConsoleRenderer**. (Example: org.xper.allen.console.SaccadeExperimentConsoleRenderer)
    * Your new class will need a new drawCanvas() that calls the methods to draw the new elements to your console. 
    * Your new class will also need a ExperimentMessageHandler as a dependency (this can be the same new ExperimentMessageHandler in bullet point #1). 

* If you want to change what trialStatistics are shown, you need to change what trial statistics are written to behmsg. The console reads off and outputs whatever is in the "TrialStatistics" type messages in behmsg. 
    * To do this, you must first create a new TrialStatistics class. You can extend **org.xper.classic.vo.TrialStatistics** or write your own. This is this class that holds the statistics information, so put what new statistics you want in this class. Make sure the statistics have getters and setters.  
    * You also need a new ExperimentMessageDispatcher. You can extend **org.xper.classic.TrialExperimentMessageDispatcher**
    * In the new ExperimentMessageDispatcher, you will want to declare your NewTrialStatistics and override the TrialStop() method to enqueue your NewTrialStatistics.
    * Now that your NewTrialStatistics can be received by the console whenever there is a trialStop(), you actually need to update the stored values within NewTrialStatistics at the appropriate times in the experiment. 
    * You can do this by first writing new methods in your NewExperimentMessageDispatcher that modify your "NewTrialStatistics trialStat" via its setters. If you want to add your new statistics to behmsg as well, enqueue() it in that method as well. See **org.xper.classic.TrialExperimentMessageDispatcher** for many examples (i.e, eyeInBreak()). 
    * Now you need a new class to extend **org.xper.util.EventUtil**. In this new class, write new "fire...Event" methods. But to do this, you first need an **EventListener** from which to do this through. This EventListener is always implemented by your NewExperimentMessageDispatcher, but that dispatcher's superclass implements many EventListeners. Either write your own EventListener interface or simply piggy back off of one of the existing ones. Either way, you need to specify which EventListener you are going through in your NewEventUtil. You will see what I mean when you take a closer look at the methods within **org.xper.util.EventUtil**. 
    * Finally you need to call your new "fire...Event" methods in your experimental code itself. (i.e, within your version of **org.xper.util.TrialExperimentUtil**)

