Once a category is selected from the main distribution, we need to select an item from it.

Here are some possibilities: 

 * **Uniform** 

We can simply call the Random class in C#, which by default follows the Uniform distribution

 * **Devising in groups with different probability**

Here we separate the the items in 3 groups. Below we implement the logic that people first need to know the name of the person they are meeting. Next are age and sex. We boost groups 1,2,3 in decreasing order, but that does not mean it is impossible to have items from group 3 or items not included in these groups. We can, but with lower probability.

```C#
private static PureFact GetPureFactAbouUser()
        {
            var q = (from pf in PureFacts.GetList()
                     where pf.Type == PureFactType.AboutUser && pf.IsPlanned == false && pf.IsUsed == false
                     select pf).ToArray();

            if (q.Length > 0)
            {
                string[] group1 = { "UserName" }; //conversation should start with these
                string[] group2 = { "UserAge", "UserSex" }; //conversation should continue with these
                string[] group3 = { "UserLocation", "UserNationality", "UserIsMarried", "UserHasKids", "UserHasJob" }; //and then with these

                List<ItemProb<string>> itemProbs = new List<ItemProb<string>>();

                //assign probabilities 
                foreach (PureFact fact in q)
                {
                    if (group1.Contains(fact.Name)) //add only 1 item
                    {
                        itemProbs.Add(new ItemProb<string>(fact.Name, Prob(0.99)));
                        break;
                    }
                    else
                    if (group2.Contains(fact.Name))
                        itemProbs.Add(new ItemProb<string>(fact.Name, Prob(0.9)));
                    else

                    if (group3.Contains(fact.Name))
                        itemProbs.Add(new ItemProb<string>(fact.Name, Prob(0.25)));

                    else itemProbs.Add(new ItemProb<string>(fact.Name, Prob(0.05))); //all the other pure facts not in group1 and group 2
                }

                var pureFactDistF = CategoricalF(itemProbs.ToArray()).Normalize();

                var pureFactDist = pureFactDistF.ToSampleDist();

                var selectionName = pureFactDist.Sample();

                PureFact selectedPureFact = PureFacts.GetFacfByName(selectionName);

                return selectedPureFact;
            }
        }
```
 * **Permutation + uniform** 

A problem arises when we have a very small number of items n, for example 10. For example we have 10 wallpapers or 10 outfits. And then we have a very low number of samples taken from this set, for example 15. So items can be repeated, but in the same time we want to show all the items to the user. In this case the uniform distribution is not the best, because we will get one sequence, but some samples might not be selected at all for some time. So the user won't be able see some of our best wallpapers. In this case the best strategy is to permutate the items, so the user can see all of them at least one time and then allow for equal chance of selecting anyone except of course the last one selected. 