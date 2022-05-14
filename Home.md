# Welcome to the Jex Example Plugin wiki!

## Getting Started
### Downloading Jex Client Dev Jar
To get started, we will need to download Jex and build it to get a development jar to ensure you are compatible with the latest version. 
1. Download Jex Client `git clone https://github.com/DustinRepo/JexClient.git`
2. Open the Jex Client folder and run `./gradlew build`
3. Find the file `build/libs/jex-plugin-dev.jar` in the JexClient folder and save it for later

### Setting up the project
1. Download this project. `git clone https://github.com/DustinRepo/JexExamplePlugin.git`
2. Create a folder called `lib` in the project folder and put the `jex-plugin-dev.jar` in there from earlier
3. Open `build.gradle` in Intellij as a project
4. Wait for it to load. If you don't have a run configuration go to `File -> Close Project` and re-open the project.
5. Run `Minecraft Client` run configuration

You should now have a working Jex Plugin project