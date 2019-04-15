# The project

MindArkanoid is the practical implementation of the project MindGames. We developed a version of Arkanoid making sure that he can be controlled by player's mind: using your own body as a controller you can be in full control of the game and you can avoid every kind of issue with others physical controllers (such as joysticks).

In addition to the two weeks we had for our internship, we continued to meet once a week in the afternoon at school to finish our projecy and to make sure everything was working.
IIT allowed us to use some advanced technologies that we couldn't otherwise have used, such as the EEG helmet Emotiv Epoc+ and his own software.

# Aims of the project

We thought of a new way to play videogames: instead of controlling the videogame with a keyboard, a mouse, a joystick or any other controller, every player should be able to play just using his body, and this is beacuse we tried to implement an EEG helmet with a very simple videogame like Arkanoid.
As a result, even people with physical or mental disabilities have the possibility to enjoy a videogame without any problems.

But MindGames is not only aimed to disabled people, also players without disabilities can use this kind of videogame to train their mind to keep the focus on something or just to enjoy technologies like these and to see how they work.

# Our team

> Casale Alex (software development, bug fixes, audio component)
> Damiano Edoardo (software development, bug fixes, audio component)
> Bagnis Davide (presentation, videogame graphic, logo, poster)
> Esposito Christian (presentation, hardware testing)
> Carpinato Andrea (presentation, software and hardware testing)

# Technologies

The first and the most important technology we used is the EEG helmet Emotiv Epoc+ © (provided by IIT of Genova). This helemt is able to detect the signals origined by the brain of who is wearing it: you can easily keep an eye on your brain activity through the Emotiv software that helps you to position the helmet in the correct way and allows you to see the main signals.
We also used another function of the same helmet, namely its embedded gyroscope, that allowed us to control the movement of the paddle of Arkanoid just with the tilt of player's head.

The signals detected by the helmet are used to control the videogame (our developers used Processing to write the code): if the player loses his focous, the paddle gets invisible and at the same time he has to tilt his head to move the paddle.

