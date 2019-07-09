Related pages: [[Philosophy]]

We call "architecture" the model we are proposing and which is implemented in KorraAI. A model encodes or formalizes an observed entity. Here the model focuses on certain aspects of the human behavior. These are how to choose and initiate interaction with a human subject and how the behavior changes over time and in respect to the human's responses. It also proposes ways to encode some knowledge and reactions (such as surprise) while interacting with the human subject.   

## Items Database
Below is the classification of items, often called "interactions". Each interaction usually has a category or "action group".

[[https://github.com/toncho11/KorraAI/blob/master/Images/Items.png]]

### Pure Facts
Facts are complex items. Pure Facts stored exact information such as as: age, location, binary responses to questions, etc. 
Pure facts provide information for either:
*  bot
*  user

Pure facts are currently either:
*  question about the user
*  information about the bot

#### Questions and Answers

Facts can contain: a positive response, negative or acknowledgement. In KorraAI often responses are generated using a distribution over several main phrases and each part of the text can also follow a distribution. This is done to avoid repeating the same phrase each time (especially if it is a question that can be asked several times)

```C#
            PureFacts.AddPureFact(new PureFact("UserLikesBoss", PureFactType.JokeQuestion, "Do you like your boss?", new string[] { phrases.Yes(), phrases.No() }, "", UIAnswer.Binary,
                "Seriously? Lucky you.",
                "You need to hack and land one of these self-driving cars in the living room of your boss. They will put the blame on the autopilot!"
                ));
```

Alternatively a Fact can use a function that: receives the user's response, validates it, consults other facts or/and the probabilistic models and it generates a response.
```C#
      PureFacts.AddPureFact(new PureFact("UserLikesBoss", PureFactType.JokeQuestion, "Do you like your boss?", new string[] { phrases.Yes(), phrases.No() }, "", UIAnswer.Binary,
            "Seriously? Lucky you.",
            "I do not believe you!"
          ));
```
A Fact can also accept a function that will construct the question. This is needed because for example a question can vary on the information stored in other facts.

### Uncertain Facts
The Uncertain Fact type stores variable information. Examples are: the user being tired, sleepy, in a good mood etc. The level of uncertainty is always defined in [0..1]. 
An Uncertain Fact can also be linked to:
*  the bot
*  the user

An uncertain fact is always linked to a probabilistic variable that stores the uncertainty. It usally has 3 predefined answers and each one corresponds to a predefined probability. 

```C#
new UncertainFact("UserIsTired", 
                   false, 
                   "Do you feel tired?",
                   new VarRef<FiniteDist<bool>>(() => ProbVariables.User.Tired, val => { ProbVariables.User.Tired = val; }),
                   new string[3] { "No", "A little bit", "Yes" }, new double[3] { 0.2, 0.6, 0.9 },
                   UIAnswer.MultiAnswer
                 ));
```

### Non-Facts
Non-facts are items that usually contain just a text such as: joke, sport recommendation, music suggestion, etc. It can be also non-verbal, for example the list of outfits the bot can choose from.

## Interaction loop and Main distribution

We can describe the actions performed by humans with a probabilistic distribution. When we wake up we are mostly hungry, so interactions related to food are more likely. After work interactions related to amusement are also more likely. So a bot can act accordingly. For example the bot can start offering more food suggestions in the morning, at noon and in the evening compared to when it is not the time for eating. This is equivalent to sampling from several categories and increasing the probability of "Food suggestions" around the times when the user eats. We can have several categories and we can increase or decrease the probability of taking a sample (an item, an interaction) depending on the communication with the user, the time of the day, time elapsed etc. In another example we can increase the "Suggestions" category after 10 minutes of communication. We name a "Main distribution" the top distribution that governs the principal categories used to model the bot.

Currently encoded categories:

                  MakeSuggestion  Say a joke, suggest a movie to watch, play a song
         AskUncertanFactQuestion  Ex. "Are you tired?" , how much tired can vary
    AskPureFactQuestionAboutUser  Ex. "How old are you?", an exact fact about the user
       SharePureFactInfoAboutBot  Ex. "I am 30 years old", an exact fact about the bot
          ChangeVisualAppearance  Changing clothes from time to time.
           ExpressingMentalState  Ex. "I am definitely in a good mood today!", how much happy can vary

For each category a probability can be assigned depending on the behavior we want to encode. 
The following is an example of an initial configuration:

                  MakeSuggestion  37.5% #####################################
         AskUncertanFactQuestion  0.791% 
    AskPureFactQuestionAboutUser  27.7% ###########################
       SharePureFactInfoAboutBot  31.6% ###############################
          ChangeVisualAppearance  1.19% #
           ExpressingMentalState  1.19% #

So here the encoded behavior is focused on three categories which will result in: questions that the bot asks the user, information about bot that is to be shared with the user and also the bot will make  a lot of suggestions (for example  new movie to watch). 

The following is a diagram of the interaction loop:
[[https://github.com/toncho11/KorraAI/blob/master/Images/Architecture.png]]

Once the bot is started it loads a list of its categories, probabilities for each category, items for each category. Next it builds the "Main distribution" and it samples 100 items to be used in interacting with the user. Re-sampling is an expensive operation so a certain delay is encoded between each re-sampling. Every change in the probabilistic model can request a re-sampling. So a check is performed every 5 minutes and if such a requested is made, the re-sampling is performed. 

## How to store uncertain information

### Single state
A single state can be modeled using the Bernoulli distribution.
```C#
public static FiniteDist<bool> InAGoodMood = BernoulliF(Prob(0.6)); //tuned by a natural question
```
0.6 is the required parameter of the Bernoulli distribution where 0.6 is probability of the user who interacting with bot being tired.

### Bayesian networks

We are using Probabilistic Programming (PP) to encode Bayesian networks.
Let's have a Bayesian network:
[[https://github.com/toncho11/KorraAI/blob/master/Images/JokeTellingRate.png]]

It includes three probabilistic variables. This is the equivalent C# probabilistic code.   
```C#
private static Func<bool, bool, Prob> TellJokeProb = (likesJoke, inGoodMood) => //used below in "TellJoke"
            {
                if (likesJoke && inGoodMood) return Prob(0.4);  //good mood translates to average amount of jokes
                if (likesJoke && !inGoodMood) return Prob(0.9); //not good mood requires more jokes

                return Prob(0.2); //does not like jokes, then the mood does not matter, the result is less jokes
            };
public static FiniteDist<bool> TellJoke =
            from like in User.JokeRate    //tuned by natural question
            from mood in User.InAGoodMood //tuned by natural question
            from joke in BernoulliF(TellJokeProb(like, mood))
            select joke;
```
A bot designer can set the probabilistic variables himself with some prior knowledge and adjust them alter using a connected fact that will ask the user a natural question that will be translated to the parameters of type of probabilistic variable used. Bayesian network is a compact model that allows us to ask questions for each one of the variables, no matter the direction of causality.

### Note on Probabilistic programming (PP)

*  Inference and modelling are completely separate; we can define models without caring how we're going to do inference 
*  Probabilistic inference is built-in and its intrinsic remain hidden 
*  Models can be specified in a declarative manner 
*  Models compose freely, allowing us to construct complex models from simpler ones 

Here we are using the [Probabilistic Programming library](https://github.com/joashc/csharp-probability-monad) that uses C# as base language. This library calculates an exact solution and it uses the three rules of probabilistic reference: the chain rule, the total probability rule (the law of total probability) and the Bayes’ rule. For complex Bayes networks with more dependencies and a large number of variables an exact factored or sampling algorithm should be used such as Variable Elimination and Importance Sampling.

KorraAI uses a single programming language C# for all generic code, bot control and probabilistic programming. Sometimes this is not the case and incorporating several programming languages in one project leads to many problems. 

More examples can be found in [Probabilistic Examples](Probabilistic-Examples).

## Encoding surprise

Another behavior pattern is surprise. It can be modeled by a Bayesian network where a probability of observed evidence (POE) is used to calculate the probability of the information provided by the user. We can have directly the answer of the user and we can also infer it from a model, a Bayesian network. Some inference algorithms are specifically designed for calculating POE. We can design a threshold whether the system should issue a statement expressing a surprise/disbelief or ask for confirmation.

## Handling depleted categories

While performing sampling from par example the Main distribution we can run out items for a specific category. In this case a solution is to for example set the probability of this category to 0 and continue the sampling. Unfortunately that creates a problem because after normalization the probability that was before taken by the depleted category will now go proportionally to the other categories that still have items. While this sounds logical increasing the probability of a certain category might be unwanted. KorraAI provides a place, a C# method to handle these situations. A solution is to provide new probabilities for each category once a depleted category is detected. This might be difficult to encode and manage. Another solution is to set some categories to be fixed while others are allowed to shrink or expand in therms of probability. This means that the normalization is applied to only the categories that are allowed to shrink and expand and not on all categories.

## Examples of adjusting the main distribution and speech adaptation

Once the interactions are generated additional operations are performed by the "SpeechAdaptation" module in KorraAI.

*  if the name of the user is available, the name is used for certain Suggestions "**Peter**, I suggest going out for a pizza this evening"
*  adding a distribution where in 1/3 of the cases after a joke the bot makes a pause and it says "That was joke, you got that, right?".
*  two interactions are always put together "the bot presents his/hers name" and the "bot asks about the user's name". It is because this is how it happens in real human to human conversation
*  some interactions are removed in the beginning. For example after the initial greeting it would not be very smart to play a song, this might actually bore the user, who usually has high expectations when the user starts the interaction with the bot

All these are already used in KorraAI and can be easily re-used for new bots.

## Selection of items inside a category

### Explicitly tagging items

For example some jokes are labeled as "Delayed" or "Mildly offensive". When we start a conversation with a new person usually it takes some time before we get close, so some of the jokes are to be used later in the conversation.

### Combination with or without repetition
A problem arises when we have a small list of items and a low number of samples taken. We would like to present the items in a random way with repetition. Having a repetition means that the same item can be selected more than once and thus leaving another item never used (or not selected for a long time). Also we would like to show all the items at least once, so the user can be aware that they exist. A strategy can be to first create a combination without repetition and then once the user has seen all, we switch to a combination with repetition. KorraAI provides helper methods for this strategy.

### Subgroups with different probabilities
A group of items can be divided in sub-groups. For example all "Delayed" vs "Non-delayed". Questions such as "What is your name?" or "Where do you come from?" are usually asked in the beginning when people meet for the first time before "Did you watch a movie yesterday?"

```C#
string[] group1 = { "UserName" }; //conversation should start with these
string[] group2 = { "UserAge", "UserSex" }; //conversation should continue with these
string[] group3 = { "UserLocation", "UserNationality", "UserIsMarried", "UserHasKids", "UserHasJob" }; 

    List<ItemProb<string>> itemProbs = new List<ItemProb<string>>();

    //assign probabilities 
    foreach (PureFact fact in q)
    {
          if (group1.Contains(fact.Name)) //GROUP 1 
             {
                 itemProbs.Add(new ItemProb<string>(fact.Name, Prob(0.99)));
                 break; //add only 1 item
             }
             else
             if (group2.Contains(fact.Name)) //GROUP 2
                 itemProbs.Add(new ItemProb<string>(fact.Name, Prob(0.8)));
             else
             if (group3.Contains(fact.Name)) //GROUP 3
                 itemProbs.Add(new ItemProb<string>(fact.Name, Prob(0.20)));
             else itemProbs.Add(new ItemProb<string>(fact.Name, Prob(0.06))); //all the other pure facts not in group1 and group 2
    }
```
As you can see the probabilities 0.99, 0.8, 0.20, 0.06 are assigned to each group. The advantage is that we still leave the possibility of asking a question from group 3, we just make it less probable. And this is done to make the bot less predictable and more human like.  
  
## Repeatable questions

These are questions usually that are related to uncertain information or state. Certain states can change over time. A distribution can say that a repeatable question "Are you tired" should be asked no sooner than 30 minutes.

## Cognitive distributions

The bot actor provided by KorraAI can be further adjusted by providing distributions over:
*  time between interactions, for example Normal(4.7, 1) where mean = 12, variance = 3, in seconds
*  smiles - how often the bot smiles, for example Normal(12, 3) where mean = 12, variance = 3, in seconds
*  timeout of questions

## Memory between sessions

All the items that used, should not be repeated on the next session with the bot. That is not entirely true, it actually depends on the amount of time that has elapsed between the sessions. How good is the human memory, would the human interlocutor will remember the bot's name, age, jokes said by the bot, movie suggestions. These are subject to research. KorraAI saves the already used interactions using the PersistentData class. Bot also plays music these songs are not saved for the next session.  A human can listen to a song more than one time and considering the number of songs available it seems reasonable. On the hand there is an option to activate a condition where if the time between sessions is more than 2 days, then the bot will again present himself: name, age, etc. The elapsed time, what should be re-enabled is a question if design.

## Supporting several languages

The provided example Joi is encoded in English which means that the items in each category are in English. KorraAI can speak in another language and this has already been done to some degree for French and Japanese.

Next you should continue with the [Tutorial](Tutorial).