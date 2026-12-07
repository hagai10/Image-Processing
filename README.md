# Image Processing

Java desktop app (Swing) for applying filters to an image. Second year project, 2022.

You enter a Facebook profile name, the app opens it with Selenium, takes the profile picture and shows it next to an edited copy. Then you can apply filters on the copy.

Filters: grayscale, mirror, negative, sepia, lighter, darker, contrast, color shift left/right, eliminate red.

## Credits

Team project. Most of the code was written by Yossi Biton ([Yosi7708](https://github.com/Yosi7708)), with a small part by Mordechai David.

My part:
- Color shift left/right filters (the pixel loops in `Actions.java`)
- `isSimilarColor` - checks if two colors are close by comparing the RGB differences
- Wiring the filter buttons and showing an error dialog when something fails (`ButtonsPanel.java`)

## Tech

- Java 17, Swing
- Selenium (ChromeDriver)
- Maven

## Running

Open the project in IntelliJ and run `Window_main`. You need Chrome installed and a ChromeDriver that matches your Chrome version.
