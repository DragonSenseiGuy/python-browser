# User Manual

This document provides instructions on how to use the simple Python web browser.

## Basic Usage

The browser is a command-line application that opens a graphical window to display web content.

### Starting the Application

Open your terminal or command prompt. Navigate to the folder where you saved the project files.

To open the browser and load the default page (Example Domain), type the following command and press Enter:

    python browser.py

### Navigating to a URL

To view a specific web page, you must provide the full URL when you start the program. The URL should start with `http://` or `https://`.

For example, to visit the Google homepage, type:

    python browser.py http://google.com

### Scrolling

The content of many web pages will exceed the size of the window. You can scroll down to view more content using two methods:

1.  **Mouse Wheel:** Roll your mouse wheel down to scroll the page content up.
2.  **Keyboard:** Press the 'Down Arrow' key on your keyboard to scroll down in small increments.

## Limitations

Please note that this is a basic implementation.

-   It only renders text. Images and complex layouts are not supported.
-   It does not support clicking links.
-   Advanced CSS styling and JavaScript interactivity are not functional.
-   HTML parsing is primitive and may not handle all website structures correctly.
