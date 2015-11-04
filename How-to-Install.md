# How to install gv4j
1. `git clone --depth=50 --branch=master git://github.com/twyatt/gv4j.git twyatt/gv4j`
2. `cd twyatt/gv4j`
3. `git checkout -qf 301c442691f0c3ca329bd3921ddcff5045d368e7`
4. `export TERM=dumb`
5. `java -XMx32m -version`
6. `javac -J-Xmx32m -version`
7. `./gradlew assemble`
8. `./gradlew check`
9. Now, the library is in `twyatt/gv4j/build/libs`. You can copy this to your `libs` directory for your project.
10. Be sure to install the dependencies: `gson`, `guava`, `jsoup`, `okhttp`, and `okio`. 