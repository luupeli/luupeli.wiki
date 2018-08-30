### About this document

This document is based on the game ideas pitched to our customer during our first group meeting (early May 2018). Some of the ideas stuck, others got altered and the rest, such as the multiplayer plans, simply got cut.

# The Concept

Luupeli is a serious game with a purpose of teaching the user about animal anatomy, especially bones and their Latin names. The game will consist of multiple-choice questionnaires, free-form answer questionnaires and a singleplayer/multiplayer game mode, where the user's knowledge of animal anatomy can be applied in a more engaging manner. 

The exact nature and scope of the game mode is still open for debate.

Our primary goal is to offer Luupeli as a teaching tool for the dog's anatomy. The client does hope, though, that anatomies of the cat, the cow and the horse would also be offered.

The game's visualization would be primarily be based in photography and anatomical diagrams provided by the client. We might make use of a 3D skeleton model, should a suitable one be available for this project.

## Some key features

- Luupeli's primary unit of teaching is a bone.
- Some bones are more relevant than others. The client can offer us some more insight on thi.
- A bone can be a part of a larger bone structure consisting of other interconnecting bones.
- A bone can also have specific sub-features ("details"), some of which are more important than others.
- The player should be able to name the bone in Latin (perhaps in Finnish as well?)
- The naming can be done as a multiple-choice questionnaire (easier) or as a free-form answer (more difficult).
- It's vital that the player learns the Latin names of the bones. That's the absolute main purpose of Luupeli.
- The game will have different difficulty levels.
- In regards of a single bone, the diffuculty level might be affected by:
  * The distinct features of the bone
  * The bone's visual similarity to other bones
  * The complexity of the bone structure the bone is part of
  * The quality , lighting and/or angle of the photo
  * The linquistic complexity of the bone's name
- The more difficult tbe bone, the more points the user should receive for a correct answer.
- Incorrect - but close enough - answers should provide some points as well.
- The player should be offered a chance to retry and correct an incorrect answer (but perhaps only once).

## Additional ideas being thrown around after meeting the client

- A multiplayer mode where each player takes turns to recreate a skeleton out of unidentified bones. The basic concept could be similar to classic "Hangman".
- With lower difficulty levels the player could be offered a retry after a wrong answer. Lower difficulty levels might also be more forgiving for "close enough" answers (in regards of the Latin spelling).
- The Latin spelling should probably be checked as case-sensitive.
- The system should be eventually proofed against SQL injections (rather obviously...)
- Using real names probably shouldn't be a requirement for user registration.
- The UI should as simple as possible and only show buttons which are relevant regarding to the user status (a guest, logged in, game-in-progress etc).
- The game should probably feature some sort of achievements (identified a "rare" bone, earned a perfect score on each difficulty level etc.)
- It would probably be a good idea to do some research on the viability of libraries which could streamline the SQL queries. A good lib candidate already found?

## User Interface Simulation

On May 21st 2018 the devteam ran a whiteboard user interface simulation. While at that point we could only make educated guesses about the final scope of the game - and therefore the game's user interface needs - the simulation did end up having surprisingly noticeable influence on the final product.

![](https://github.com/luupeli/luupeli/blob/master/docs/images/ui_simulation.jpg)
[Link to fullsize image](https://github.com/luupeli/luupeli/blob/master/docs/images/ui_simulation.jpg)

## Choosing a database, from PostgreSQL to MongoDB

The game was originally planned to feature a standard SQL database for the bones and images. The original database plan is described in more detail [here](https://github.com/luupeli/luupeli/wiki/Project-history-(May-2018):-A-plan-for-SQL-database).
