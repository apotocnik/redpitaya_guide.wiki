Required packages

    sudo apt-get install python-numpy
    sudo apt-get install python-matplotlib
    sudo apt-get install python-tk


To make Matlab-like history search on key up or down copy the following code in the .profile

    bind '"\e[A":history-search-backward'
    bind '"\e[B":history-search-forward'
