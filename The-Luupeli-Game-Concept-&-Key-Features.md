![](https://github.com/luupeli/luupeli/blob/master/docs/images/luupeli-hotpink-logo.png)

### About this document

This document describes the actual final implementation of LUUPELI.

### About Luupeli

LUUPELI is a serious game which was developed from early May 2018 to late August 2018 as a 6-person software development project for the Faculty of Computer Science, University of Helsinki. 

### About the team

The team members who participated in this project are, in alphabetical order, Helena Helena Parviainen, Kerem Atak, Peppi Mattsson, Timo Leskinen, Tuomas Honkala and Ville Hänninen. 

### About the customer

The customer for this software project was Tiina Pessa-Morikawa of Faculty of Veterinary Medicine, University of Helsinki.

# The Concept

Luupeli is a serious game with a purpose of teaching the user about animal anatomy, specifically the bones and the Latin names of the bones. The game features two main game modes, a Writing Game, where the user types in the Latin names, and a Multiple Choice Game, where the user tries to select the correct answer from the choices offered.

Between these two game modes there are a couple of alternative modes, namely an Exam Mode (basically a very long Writing Game) and a Mixed Game, where the user will receive a questionnaire consisting of both Writing Game type of questions and Multiple Choice Game type of questions. It should be noted, that the Writing Game is intended as the main game mode. The Writing Game's final implementation is definitely more robust and polished than the Multiple Choice Game.

Luupeli's database contains more than 200 bones with images (featuring both photographs and diagrams), divided between four different animal species (the dog, the cat, the horse, the bovine) and four body parts (the head, the torso, the front leg, the hind leg). The game's admin is offered a GUI for uploading additional bones and images. The database can also be mass updated by using a specially formatted Excel file, though this feature is rather rough in it's implementation and therefore more suitable for developer use, rather than for the teacher-admin.

While Luupeli has a serious purpose in facilitating learning  for first year veterinary students, great effort has been made to ensure that the end-user experience feels as game-like as possible. Luupeli features splashy animated graphics, music from Freesound.org, three engaging difficulty levels and a simplified game-like user interface. All the player actions are scored and should the player register an account, he or she can eventually unlock rewards such as ranks and new visual themes (or 'skins') for the game's user interface. The player can also rank his or hers progress against other players on the leaderboard.

# 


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
