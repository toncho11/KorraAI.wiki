```C#
public interface IKorraAIModel
    {
        string Name { get; }

        string Version { get; }

        void Init();

        event EventHandler ContextLoaded;

        KorraAISampler GetSampler();

        ModelContext GetContext();

        IDistributions GetCognitiveDist();

        /// <summary>
        /// Allows to change behavior based on: the time that has passed or if a pure or uncertain fact has been updated (by for example user's response)
        /// </summary>
        /// <param name="timeSinceStart"></param>
        /// <param name="pureFactUpdated"></param>
        /// <param name="uncertainFactUpdated"></param>
        /// <returns></returns>
        bool ModelUpdate(TimeSpan timeSinceStart, bool pureFactUpdated, bool uncertainFactUpdated); 

        /// <summary>
        /// Here you can modify the response to the user (for special cases)
        /// </summary>
        /// <param name="fact"></param>
        void BeforeAnalyseUserResponse(PureFact fact);

        /// <summary>
        /// It gives access to all upcoming interactions
        /// Here you can insert a new interaction or modify existing one (for special cases)
        /// </summary>
        /// <param name="interactions"></param>
        void InspectNextInteraction(ref Queue<CommItem> interactions);

        /// <summary>
        /// Describes how distributions change while performing sampling and a certain category is depleted from items
        /// </summary>
        /// <returns></returns>
        bool AdjustProbVariablesDuringPlanning();
    }
```

The methods of the interface are called to control the bot. For example GetCognitiveDist() supplies the distributions that will be used to control things like how often the bot smiles, the different time-outs, etc. And methods like InspectNextInteraction() act like hooks, they allow you to modify or to add code logic before or after an interaction. 