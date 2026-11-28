# Palace in JavaFX

This desktop prototype explores the opening deal of Palace. Two players get six cards in hand and three bottom cards each. The first player's hand appears on a green table. Both players' deals are also printed in the terminal, so someone studying the code can follow a card from the shuffled deck to the screen.

![Six face-up playing cards on the green JavaFX table, below the Home, Play, Continue, and Exit buttons](docs/screenshots/dealt-hand.png)

*The first player's opening hand. The terminal also lists the three bottom cards dealt to each player.*

## From deck to table

**Play** opens the settings screen, and **Continue** deals the cards. Clicking a visible card prints its rank and suit. **Home** returns to the title. The prototype ends at the opening hand. It has no turn sequence, computer moves, or winner detection.

JavaFX draws the screens and handles mouse clicks. The Java controller connects those inputs to the deal. The game screen uses a CSV index to find an image for each card, keeping the deck's card IDs independent of the artwork. [Controller](src/main/java/Controller.java) · [Game screen](src/main/java/GameScreen.java) · [Card index](src/main/resources/cards.csv)

## Run locally

From the repository root, run `gradle run` with Gradle 8.1.1 and JDK 19. The build targets JavaFX 12. A manual launch with JDK 19 and JavaFX SDK 20.0.1 is also available. [Gradle build](build.gradle) · [Manual Windows commands](https://github.com/mikelit15/palace/blob/fba732190aff45f9ae01735579d2cb2759c7829d/README.md#run-the-prototype)
