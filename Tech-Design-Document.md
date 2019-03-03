# **Introduction**

This page talks about the Tech Design Document for the Final Fantasy: Mystery World. All technical content about the game will be here.

# **Technical Risks**

    * **Memory Leaks:** In order to prevend them, we are going to use programs that read the code while it is being 
        executed to know where we have memory leaks. Thanks to that, we will be able to change the code and avoid memory 
        leaks.