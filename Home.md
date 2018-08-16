*The wiki is currently under construction.*

# Welcome to the RLLib wiki!

The Rayman Legends Library is a C++ library that provides features to manipulate various assets from the game of the same name. Here you will find tutorials to learn how to use the library, as well as documentation about what's going on under the hood.

The goal of this project is to develop back end functions and provide an interface for front end applications (GUI editors for example), hiding the implementation details. That way, this library can be developed independently of the potential editors that are built using it.

## Quick history

The first steps of this project have actually been made back in 2014, when it was discovered a way of moving the objects in a level by changing specific values in the game files. A demo of what could have been a level editor was unveiled as a [video on YouTube](https://youtu.be/F2HO20MT6iA), gaining the attention of a few people. It never went further than that, mostly because I didn't have the required programming skill, but also because the features of the editor would have been very limited.

As time went by, people kept asking me if anything new had been done, or if they could at least have a look at the source code. But there's never been an actual source code, just bunch of dirty, undocumented, incomplete, ineffective lines of code scattered across various files. Sharing that would have just been counterproductive.

This is why 4 years later I finally started developing something real. In fact, I didn't choose to directly make a level editor but a library instead. That way, I separate the responsibilities of the back end and front end development, meaning that anyone using this library could make his own graphic editor (which somehow frees me from this task).