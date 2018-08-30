![](https://github.com/luupeli/luupeli/blob/master/docs/images/luupeli-hotpink-logo.png)

***

### About this document

This document describes the actual final implementation of LUUPELI.

### About Luupeli

LUUPELI is a serious game which was developed from early May 2018 to late August 2018 as a 6-person software development project for the Faculty of Computer Science, University of Helsinki. 

### About the development paradigm

Luupeli was commissioned as a 1 200 development hours project, with each team member being tasked to contribute a personal total of 200 hours. Scrum methodologies were employed, with 2 week sprints and rotating scrum master duties for each sprint. The team held group gatherings twice a week, with additional communication being done via Slack and with the virtual Product Backlog set up in Google Drive. A system of online daily scrums (Slack) was employed up until August, after which daily scrums were reserved for the two weekly group gatherings only. The team was very much committed to continuous integration, with long stretches of 'private' development work within non-master branches being frowned upon.

### About the team

The team members who participated in this project are, in alphabetical order, Helena Helena Parviainen, Kerem Atak, Peppi Mattsson, Timo Leskinen, Tuomas Honkala and Ville Hänninen. 

### About the customer

The customer for this software project was Tiina Pessa-Morikawa of Faculty of Veterinary Medicine, University of Helsinki. The customer provided the development team with a rough guideline for the game. The development team met with the client every two weeks, with a rotating member of the development team acting as a product owner on the client's behalf.

### Live testing

For the final full sprint (sprint 7) our client organized a group of Veterinary Medicine faculty members to participate in a live test of the then-production build of Luupeli. The client was provided with a link to Google Form, via which the live testers could file direct feedback to the development team. About a dozen separate filings were received, which provided the development team solid information about bugs and other strange behaviours within the game. The development team spent the final days of the project solving the problems the live testers had uncovered.


***


# The Concept

Luupeli is a serious game with a purpose of teaching the user about animal anatomy, specifically the bones and the Latin names of the bones. The game features two main game modes, a Writing Game, where the user types in the Latin names, and a Multiple Choice Game, where the user tries to select the correct answer from the choices offered.

Between these two game modes there are a couple of alternative modes, namely an Exam Mode (basically a very long Writing Game) and a Mixed Game, where the user will receive a questionnaire consisting of both Writing Game type of questions and Multiple Choice Game type of questions. It should be noted, that the Writing Game is intended as the main game mode. The Writing Game's final implementation is definitely more robust and polished than the Multiple Choice Game.

Luupeli's database contains more than 200 bones with images (featuring both photographs and diagrams), divided between four different animal species (the dog, the cat, the horse, the bovine) and four body parts (the head, the torso, the front leg, the hind leg). The game's admin is offered a GUI for uploading additional bones and images. The database can also be mass updated by using a specially formatted Excel file, though this feature is rather rough in it's implementation and therefore more suitable for developer use, rather than for the teacher-admin.

While Luupeli has a serious purpose in facilitating learning  for first year veterinary students, great effort has been made to ensure that the end-user experience feels as game-like as possible. Luupeli features splashy animated graphics, music from Freesound.org, three engaging difficulty levels and a simplified game-like user interface. All the player actions are scored and should the player register an account, he or she can eventually unlock rewards such as ranks and new visual themes (or 'skins') for the game's user interface. The player can also rank his or hers progress against other players on the leaderboard.

## Some key features

- The home page welcomes the player with a fancy text scroller, featuring high scores, game credits and cheeky 'hidden' messages from developers. While there's a repeating cycle within the scroller, the most in-depth hidden messages will be shown only after several minutes of engagement.
- The player can register an account. A login is required for persistent player progression (for the rewards).
- Luupeli can technically feature any number of animals, any number of bones and any number of images per bone. Each image can be given a difficulty level (which would affect it's scoring), though this feature hasn't been made use as of yet.
- The bones in the database have several optional data fields such as alternative name and handedness (left/right). As of this moment, these additional data fields have no noticeable gameplay purpose.
- Prior to each game the player has the option to modify game settings such as the animals being quizzed (the dog, the cat, the horse, the bovine), the body parts being quizzed (head, torso, front legs, hind legs), the game length (from a set of 5 questions and up) and the general difficulty level (with 'LUU-5' being the hardest). 
- It should be noted, that the difficulty levels haven't been properly implemented into the Multi Choice Games. However, with the Writing Game, there's a noticeable difference between the difficulty levels. For example, on the easiest level, the player is gradually hinted about the correct Latin spelling. On the medium difficulty level, the player is shown the Finnish language name of the bone, though no hints for the Latin spelling. On the hardest level (LUU-5) no hints are shown and the player score is strongly penalized for giving wrong answers. The hardest difficulty level also displays an animal selection prompt under the bone image. Should the player type in the Latin name correctly AND pick the correct animal represented in the bone image, he/she will receive a major score bonus. Selecting the wrong animal is penalized, though typing in the correct Latin name is still accepted as worthy of some points.
- Generally speaking, Luupeli's scoring system strongly rewards players who can type in the answer quickly. Consequent correct answers will generate a multiplier bonus. The biggest score multipliers are generated in the hardest difficulty level, while on the easiest difficulty level the score multiplier is capped. Due to the multiplier system alone, the potential for high scores strongly correlates with the chosen difficulty level.
- After each game the player will be shown a game over screen which gives a general run-down on which bones were answered correctly and which bones were answered incorrectly.
- The TOP player can also view their progress on the high score leaderboard accessible from the game's main page. In the main page the player can also access his/hers private profile page, featuring information on the player's current rank, the current total score, the current total games and the current best scoring answers.
- Each player with an account is given a skill-based rank. This rank is based on the cumulative player score (from all played games) and the number of games played. Currently the game features ten different visual themes, of which eight are tied to unlocking new player ranks. After the last visual theme has been unlocked, the ranks only have a prestige purpose. The rankings are listed in more detail below this segment. Anonymous players (players without an account) are not ranked and can't earn any visual theme rewards.

## Parsing the correct answers

While the goal of the player is to type in the Latin names 100 % correctly, the Writing Game mode actually gives some leeway with the players' answers. Internally the game evaluates each input with a weighed 'correctness', basically the similarity of strings (the player input vs the Latin name stored in the database). This allows for slight typos to register as an almost correct answer. There is a score penalty attached to an almost correct answer.

The parser also tries to give some extra leeway with two part Latin names ('Fibula & Tibia') with the separator being disregarded in cases such as 'Fibula & Tibia'.

Generally speaking, the parser would be an area that could use additional development, as currently the correctness of the answer is measured in a rather strict and non-human language oriented way (each letter is valued the same, spaces are valued the same as letters, etc.)

## Performance considerations (animation and sound)

Some of the Luupeli's visual themes are quite cpu intensive. The most extreme example would be the 'Blood-Dragon' visual theme with it's pseudo-3D laser effects, which can't be really recommended for low-end computers or even mid-tier mobile devices. To compensate, some of the visual themes are actually doubled as separate 'heavy' and 'light' version. The 'light' version of Blood-Dragon features half as many animated background layers.

Luupeli features Creative Commons licensed sound effects and music (as discovered from Freesound.org). Implementing sound turned out to be surprisingly challenging, as there were several issues of sound playback timing (sound vs animation) and mobile performance (iPhones don't like multi channel playback from browsers!) to solve.

In the end, Luupeli's soundscape was slightly pared down in order to ensure best possible performance for various systems. For example, the get ready music jingle and a sound effect for a correct answer were both cut for performance reasons. The React-Sound library really seemed finicky to work with!

## Responsiveness

While the development team gives no guarantees as to Luupeli being playable on every possible screen-size and aspect ratio, great effort was put into making the game as responsive as the team's visual ambitions allowed.

The game basically has two main game layouts: a horizontal (for desktop) and a vertical (for mobile). The horizontal layout should be considered as the main layout of the game, as some player-feedback is sadly lost on the vertical layout.

Since the game features ten different visual layouts, some with monospace fonts, it's a given that some of the visual themes work better on smaller screens (and vertical layout) than others. As a known bug, some of the longest latin names will not fit a vertical layout, when playing on a monospace font visual theme (such as 'Fallout'). This is certainly an area, where further improvements could be done.

## The player ranks

Internally the game features 21 tiers of player rankings. The player isn't directly shown the numerical tier he/she is in, rather than just the rank's name. The following table lists the ranks and their requirements:

 | Tier | Rank |  Total Score Req'd |  Total Games Req'd | 
 |------|------|--------------------|--------------------| 
 | 0 | Luuneofyytti | n/a | n/a | 
 | 1 | Luunoviisi | 12 500 | 2* | 
 | 2 | Luuoppilas | 25 000 | 4* | 
 | 3 | Luukisälli | 60 000 | 6 | 
 | 4 | Luuntuntija | 125 000 | 8 | 
 | 5 | Luuammattilainen | 250 000 | 10 | 
 | 6 | Luuartisaani| 450 000 | 12 | 
 | 7 | Luupätijä| 750 000 | 15 | 
 | 8 | Luuekspertti| 1 250 000 | 18 | 
 | 9 | Luumestari| 2 500 000 | 22 | 
 | 10 | Luumestari, 2. dan | 5 000 000| ** | 
 | 11 | Luumestari, 3. dan | 7 500 000| ** | 
 | 12 | Luumestari, 4. dan | 10 000 000| ** | 
 | 13 | Luumestari, 5. dan | 12 500 000| ** | 
 | 14 | Luumestari, 6. dan | 15 000 000| ** | 
 | 15 | Luumestari, 7. dan | 17 500 000| ** | 
 | 16 | Luumestari, 8. dan | 20 000 000| ** | 
 | 17 | Luumestari, 9. dan | 22 500 000| ** | 
 | 18 | Luumestari, 10.dan | 25 000 000| ** | 
 | 19 | Luumestari, 11.dan | 27 500 000| ** | 
 | 20 | Luusensei | 30 000 000| ** | 

*) Tiers 1 and 2 only have requirements for either the total score or the number of games.
**) The dan ranks and Luusensei have no requirements regarding the number of games played.

