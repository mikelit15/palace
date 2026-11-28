# Palace in JavaFX

This desktop prototype deals a hand of Palace to two players. You can see the first player's six cards on the table, inspect both deals in the terminal, and click a card to print its rank and suit. The prototype stops at the deal. Card placement, computer turns, and winner detection are unfinished.

![Six face-up playing cards on the green JavaFX table, below the Home, Play, Continue, and Exit buttons](docs/screenshots/dealt-hand.png)

*The first player's opening hand. The terminal also lists the three bottom cards dealt to each player.*

## Run the prototype

The [Gradle build](build.gradle) targets JavaFX 12 and compiles with Gradle 8.1.1 and JDK 19. From the repository root, run `gradle run` to launch the application. You need a local Gradle installation because this project has no Gradle wrapper.

You can also run it directly with a JDK and the JavaFX SDK. These PowerShell commands use the combination tested on Windows, JDK 19 and JavaFX SDK 20.0.1. Set the first line to the SDK's `lib` directory on your computer. Both `javac` and `java` must be on your path.

```powershell
$fx = 'C:\path\to\javafx-sdk-20.0.1\lib'
$classes = New-Item -ItemType Directory -Force -Path './out'
$sources = (Get-ChildItem './src/main/java/*.java').FullName
javac --module-path $fx --add-modules javafx.controls,javafx.fxml,javafx.swing -d $classes.FullName $sources
java --module-path $fx --add-modules javafx.controls,javafx.fxml,javafx.swing -cp "out;src/main/resources" View
```

## Deal a hand

1. From the green **Palace** screen, click **Play** to open Settings. This screen has no options to configure.
2. Click **Continue** to deal. The game displays six cards and prints each player's hand and bottom cards to the terminal.
3. Click a card. The terminal prints its numerical rank and suit name. **Home** returns to the title screen and **Exit** closes the app.

The [controller](src/main/java/Controller.java) handles dealing and card clicks. The [game screen](src/main/java/GameScreen.java) matches card IDs to images using the [card index](src/main/resources/cards.csv). Keep the resources directory on the classpath when running outside Gradle.
