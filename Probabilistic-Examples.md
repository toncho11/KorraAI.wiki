TODO:

Examples of what can be changed by editing the project.

GoodMood, weather, movies, sport

### Going out

Here we encode a probabilistic variable that determines how often the bot will try to convince the user to go out for a coffee, beer or just with friends.

```C#
  public static FiniteDist<bool> SuggestGoOut = from t in User.Tired
                                                from sgo in BernoulliF(Prob(t ? 0.02 : 0.06))
                                                select sgo;
```

The concept of going out depends on whether the user is tired. 'User.Tired' has some default value which is updated when the user responds the question "Do you feel tired?". In the code above we apply probabilistic inference to say that when a person is tired, then probably he has less energy and so we should push him too much to go out. When being tired we combine that with 0.02 probability that decreases the overall probability of going out compared to not being tired which will be combined with 0.06. Then 'SuggestGoOut' is used in the 'Suggestions' distributions so when sampling form it in the end we get less phrases that stimulate the user to go out with friends (just for a walk, etc).

  

