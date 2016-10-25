Fall 2016 CSE 2040 Group Project (Open CV) Members: Liandra, Abdul, Zhi, Ilya
I don't know github readme format

    Install git

    go into/create your future parent directory of opencv repo

    git clone where is address of our team repository

    After repository is downloaded go to it and make sure it's the same(ls, tree)

    create a text file named after you and add some text to it

    echo 'it's my first commit!' >>

    add that to git tracking

    git add

    make a commit

    git commit -m ' commit'

    push your commit to master branch

    git push origin master

Note: if you have troubles with our remote repo url use:

git remote set-url URL
Building opencv

mkdir build

cd build

cmake -D BUILD_EXAMPLES=ON ../

after success

make

make install i just want to check..

