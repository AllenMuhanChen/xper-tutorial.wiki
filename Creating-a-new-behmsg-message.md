1. If your new message will have Xml, write a new Message class that will be serialized into the actual behmsg xml. See org.xper.classic.vo.SlideEvent for a template 
2. Write a NewEventListener interface for your message if you're going to be writing brand new events. If you're merely modifying already existing events, then you can just implement an existing EventListener interface (i.e, org.xper.classic.SlideEventListener)
3. Write a new EventUtil  (org.xper.util.EventUtil). 
4. If you haven't already previously, Write a new MessageDispatcher by extending org.xper.classic.TrialExperimentMessageDispatcher (you need to extend to gain access to enqueue() method). Only make a new MessageDispatcher if you've never made one before. If you're adding a 2nd, 3rd, etc. message, have your existing NewMessageDispatcher implement the NewEventListener interface for your message. 
5. Have your MessageDispatcher implement the new EventListener interface for your new Message if you created a new one. 
6. Update Your NewExperimantState by adding a field include your new List<? extends NewEventListener>. Make sure it has getters and setters
7. Update your config class:
* create a method that returns a List <NewEventListener>. To your List<NewEventListener>, add Your NewMessageDispatcher casted to your NewEventListener
* in experimentState(), set the List<? extends NewEventListener> to the method in the bullet above
