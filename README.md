# Palace in JavaFX

This desktop prototype explores the opening deal of Palace. Two players get six cards in hand and three bottom cards each. The first player's hand appears on a green table. Both players' deals are also printed in the terminal, so someone studying the code can follow a card from the shuffled deck to the screen.

The prototype makes the deal visible in two different ways. On the table a card is a picture the player can click. In the terminal the same card has an ID, a numeric rank, and a suit. Following one card through those two views is a way to explore the Java model and its JavaFX controls.

![Six face-up playing cards on the green JavaFX table, below the Home, Play, Continue, and Exit buttons](docs/screenshots/dealt-hand.png)

*The first player's opening hand. The terminal also lists the three bottom cards dealt to each player.*

## From deck to table

**Play** opens the settings screen, and **Continue** deals the cards. Clicking a visible card prints its rank and suit. **Home** returns to the title. The prototype ends at the opening hand. It has no turn sequence, computer moves, or winner detection.

JavaFX draws the screens and handles mouse clicks. The Java controller connects those inputs to the deal. The game screen uses a CSV index to find an image for each card, keeping the deck's card IDs independent of the artwork. [Controller](src/main/java/Controller.java) · [Game screen](src/main/java/GameScreen.java) · [Card index](src/main/resources/cards.csv)

## Following a card from Settings to the console

![The JavaFX Settings screen with the four navigation buttons and no options to fill in](docs/screenshots/settings.png)

*The Settings screen after pressing Play. Continue is already in the navigation row.*

Start on the title screen and press **Play**. Settings has no fields to fill in. **Continue** is the action that actually deals the cards, and the shared navigation also lets you choose it directly from Home. Keep the terminal visible when you do. Its two hand lists and two bottom-card lists identify the cards by ID, rank and suit. Only the first player's hand appears as six card faces in the window.

To trace a particular card, pick a face from that hand and find its rank and suit in the terminal's first-player list. Click the face. The new line in the terminal comes from the mouse handler attached to the matching card image. The six pictures stay where they were. Compare that response with **Home**, which swaps the whole scene back to the title. A player looking for a choice of three cards to set aside has reached the boundary of this prototype. [Shared navigation](src/main/java/AScreen.java) · [Click handler and opening deal](src/main/java/Controller.java)

## What the deal contains

The deck is built from 13 ranks in four suits. Its IDs distinguish cards that share a rank, so the two of clubs and two of diamonds can both appear in a hand. On the first deal, the controller removes three bottom cards and six hand cards for each player. That accounts for 18 of the 52 cards. The table shows the six hand cards of Player 1. The terminal also identifies the other player's cards, which lets you inspect the deal even though the prototype has a single table window. [Deck](src/main/java/Deck.java) · [Player](src/main/java/Player.java)

The game screen joins the IDs in Player 1's hand to the corresponding rows in the art index. Each resulting card image carries its own click handler. For example, clicking a king reports its numeric rank of 13 and its suit. It stays in the hand after the click. The player model already has separate collections for hand, top, and bottom cards, but the opening choice of three face-up cards has not been connected to the interface. [Card view](src/main/java/CardView.java)

## Run locally

From the repository root, run `gradle run` with Gradle 8.1.1 and JDK 19. The build targets JavaFX 12. A manual launch with JDK 19 and JavaFX SDK 20.0.1 is also available. [Gradle build](build.gradle) · [Manual Windows commands](https://github.com/mikelit15/palace/blob/fba732190aff45f9ae01735579d2cb2759c7829d/README.md#run-the-prototype)
