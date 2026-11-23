# MG6
1. The entire for loop will finish during one execution of Update(). It does not run over multiple frames. If the loop takes too long, it can make the game lag because Unity has to finish the loop before moving to the next frame.


2. I noticed that the player can jump through the ceiling. This is because the code diables the entire Collider2D component whenever the velocity is greater than zero. It allows the player to pass through platforms, but also makes the player pass through the ceiling.
