The interactions of the bot with user are added as "items". An item can be a question, a statement, a joke, a move proposal, etc. The items ca be:

* Non-facts
* Facts
  * Pure fact
  * Uncertain fact

Non-facts are simple and they contain a single interaction. They are used for example for the Movie suggestions, Music playback, Sports suggestions, etc. They contain usually contain a text to say or network link.

Facts are much more complicated. Here are some of the features they contain:

* Text of the question (optional)
* Text of the Positive Response
* Text of the Negative Response
* Response of the user
* A function that is processing the response
* A function that constructs and/or validates an answer
* A linked probabilistic variable 


Facts linked to prob variables and questions

Update is usally requested 

New item is selected.