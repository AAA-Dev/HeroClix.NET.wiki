# 01/16/2018

* **Post holiday(s) update**
  * It's now 2018! So a few holidays have passed us by since the last update. Halloween, Thanksgiving, Christmas, and New Years took up a lot of my time but I'm getting back into this side-project again.

    At this time most of the work contributed to this HeroClix.NET has been inside of the branch labeled "CharacterSupport" which is tied directly to the Character Support Project(check out the Roadmap for a high level break down of all the work to be done for that project). Here is a list of the features that have been completed so far for this EPIC:

       * FEATURE - Non Functional Information
       * FEATURE - Functional Information
          1. Keywords
          2. Combat Symbols
          3. Combat Values
          4. Tokens

    In my Roadmap, I tried to list all of the nonfunction/functional information that I would need to include but HeroClix is a complicated game, so as I'm creating more, I'm realizing what else needs to be added which slows down development somewhat. 

    The Combat Values and the Tokens features are the big stand outs here since they required the most amount of work and testing to ensure that the classes created are organized and that the behavior is correct. The goal for loading character information into the program is to eventually support reading XML files which would list the character's information, Combat Values, and powers on each click and the XML file would be used to generate a HeroClixCharacter class. That work has to wait though until characters and powers/abilities have been fleshed out more.

    The next step from here is to fill out class information for StandardHeroClixCharacter.cs and create a Bystander class for those 1-click characters. Then I can complete the Factories that will help create those objects.

    Stay tuned for more HeroClix.NET updates in the next few weeks!

***

# 10/04/2017
* **Completed the first EPIC(Map Grid)!**
  * It's been about a month since I started this project and I am now code-complete for first Phase 1 Epic. Unit tests have been created and all of them are passing. 

    The next Epic to take on for Phase 1 work will be Single-Base Characters and Objects. This Epic is going to take a little bit longer to power through and there are some pretty important features to ensure are tested thoroughly.

    With this Epic I plan to update the Milestones as the various features are completed on the Road Map.

    The groundwork for characters and objects was laid during the creation of the map objects (everything under the GameElements folder) so I'll start expanding and building those classes out soon.

    Time to start planning out the 'Character Support' project and creating User Stories!