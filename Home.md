# **GameEngine Class Documentation**

`GameEngine` is an abstract class that provides a framework for developing 2D games with a unified interface for both desktop and Nintendo 3DS platforms. It abstracts the rendering and input handling functionalities, allowing for cross-platform game development.

The `GameEngine` class is then implemented by the classes `DesktopEngine` and `n3DSEngine` with specific implementation details tailored to each platform. Depending on which one you use, it affects how the game engine interacts with the underlying system's graphics and input handling, allowing for cross-platform development while ensuring compatibility with desktop or Nintendo 3DS environments.

## **Class Definition**

```cpp
class GameEngine {
public:
    // Constructor
    GameEngine(const char* title);

    // Virtual destructor
    virtual ~GameEngine();

    // Pure virtual methods to be implemented by derived classes
    virtual bool gameIsRunning() = 0;
    virtual void startDrawing() = 0;
    virtual void clearBackground(RGB_Color color) = 0;
    virtual void drawRect(Point p, double width, double height, RGB_Color fill) = 0;
    virtual void drawLine(Point start, Point end, RGB_Color color) = 0;
    virtual void drawTriangle(Point p1, Point p2, Point p3, RGB_Color fill) = 0;
    virtual void drawQuad(Point p1, Point p2, Point p3, Point p4, RGB_Color fill) = 0;
    virtual void endDrawing() = 0;
    virtual void freeResources() = 0;
    virtual void terminateGame() = 0;
    virtual void startDrawingLowerScreen() = 0;
    virtual void endDrawingLowerScreen() = 0;

    // Loads an image into the game engine and returns an id for drawing
    virtual int loadImage(const string& filename) = 0;
    // Draws an image given its id
    virtual void drawImage(int id, Point p, double width, double height) = 0;

    // Loads a font into the game engine and returns an id for drawing
    virtual int loadFont(const string& filename) = 0;
    // Draws text given a string and a font
    virtual void drawText(int id, const string& text, Point p, bool center, double fontSize, double spacing,
                          RGB_Color color) = 0;

    virtual void scanInput() = 0;
    virtual const vector<Key> getReleasedKeys() = 0;
    virtual const vector<Key> getHeldKeys() = 0;
    virtual Point getTouchHeldPosition() = 0;
    virtual Point getTouchReleasedPosition() = 0;
    virtual Point getTouchDragged() = 0;

    virtual double getDeltaTime() = 0;
    virtual int getScreenWidth() = 0;
    virtual int getScreenHeight() = 0;
};
```

## **Constructor**

### `GameEngine(const char* title)`

- **Description**: Initialises a new instance of the `GameEngine` class with the specified title for the game window or application.
- **Parameters**:
  - `title`: A C-string representing the title of the game window.

## **Destructor**

### `~GameEngine()`

- **Description**: destructor to ensure proper cleanup in derived classes.

## **Pure Methods**

These methods must be implemented by derived classes to define specific behavior for different platforms.

### `bool gameIsRunning()`

- **Description**: Checks if the game or application is still running.
- **Returns**: `true` if the game is running; otherwise, `false`.

### `void startDrawing()`

- **Description**: Prepares the game engine for drawing operations. Typically called before any drawing functions.

### `void clearBackground(RGB_Color color)`

- **Description**: Clears the screen with the specified background color.
- **Parameters**:
  - `color`: An `RGB_Color` object specifying the color to clear the background with.

### `void drawRect(Point p, double width, double height, RGB_Color fill)`

- **Description**: Draws a filled rectangle on the screen.
- **Parameters**:
  - `p`: The top-left corner of the rectangle as a `Point`.
  - `width`: The width of the rectangle.
  - `height`: The height of the rectangle.
  - `fill`: An `RGB_Color` object specifying the fill color of the rectangle.

### `void drawLine(Point start, Point end, RGB_Color color)`

- **Description**: Draws a line between two points.
- **Parameters**:
  - `start`: The starting point of the line.
  - `end`: The ending point of the line.
  - `color`: An `RGB_Color` object specifying the color of the line.

### `void drawTriangle(Point p1, Point p2, Point p3, RGB_Color fill)`

- **Description**: Draws a filled triangle.
- **Parameters**:
  - `p1`, `p2`, `p3`: The vertices of the triangle.
  - `fill`: An `RGB_Color` object specifying the fill color of the triangle.

### `void drawQuad(Point p1, Point p2, Point p3, Point p4, RGB_Color fill)`

- **Description**: Draws a filled quadrilateral.
- **Parameters**:
  - `p1`, `p2`, `p3`, `p4`: The vertices of the quadrilateral.
  - `fill`: An `RGB_Color` object specifying the fill color of the quadrilateral.

### `void endDrawing()`

- **Description**: Finalises the drawing operations. Typically called after all drawing functions.

### `void freeResources()`

- **Description**: Frees any resources allocated by the game engine, such as images and fonts.

### `void terminateGame()`

- **Description**: Terminates the game or application. This method may include closing the game window and performing cleanup operations.

### `void startDrawingLowerScreen()`

- **Description**: Prepares the game engine to draw on the lower screen (specific to platforms with multiple screens, like the Nintendo 3DS).

### `void endDrawingLowerScreen()`

- **Description**: Finalises drawing operations on the lower screen.

### `int loadImage(const string& filename)`

- **Description**: Loads an image file into the game engine and returns an identifier for the image.
- **Parameters**:
  - `filename`: The path to the image file.
- **Returns**: An integer ID for the image.

### `void drawImage(int id, Point p, double width, double height)`

- **Description**: Draws an image using its ID.
- **Parameters**:
  - `id`: The ID of the image to draw.
  - `p`: The position to draw the image.
  - `width`: The width of the image.
  - `height`: The height of the image.

### `int loadFont(const string& filename)`

- **Description**: Loads a font file into the game engine and returns an identifier for the font.
- **Parameters**:
  - `filename`: The path to the font file.
- **Returns**: An integer ID for the font.

### `void drawText(int id, const string& text, Point p, bool center, double fontSize, double spacing, RGB_Color color)`

- **Description**: Draws text on the screen using the specified font.
- **Parameters**:
  - `id`: The ID of the font to use.
  - `text`: The string of text to draw.
  - `p`: The position to draw the text.
  - `center`: A boolean indicating if the text should be centered.
  - `fontSize`: The size of the font.
  - `spacing`: The spacing between characters.
  - `color`: An `RGB_Color` object specifying the color of the text.

### `void scanInput()`

- **Description**: Scans and updates the current state of input devices (e.g., keyboard, touchscreen).

### `const vector<Key> getReleasedKeys()`

- **Description**: Returns a list of keys that were released since the last scan.
- **Returns**: A vector of `Key` objects representing released keys.

### `const vector<Key> getHeldKeys()`

- **Description**: Returns a list of keys that are currently being held down.
- **Returns**: A vector of `Key` objects representing held keys.

### `Point getTouchHeldPosition()`

- **Description**: Returns the position of a touch that is currently being held down (specific to touch-enabled platforms).

### `Point getTouchReleasedPosition()`

- **Description**: Returns the position where a touch was released (specific to touch-enabled platforms).

### `Point getTouchDragged()`

- **Description**: Returns the position of a touch that is currently being dragged (specific to touch-enabled platforms).

### `double getDeltaTime()`

- **Description**: Returns the time elapsed since the last frame, which can be used for frame-rate independent movement and timing.

### `int getScreenWidth()`

- **Description**: Returns the width of the screen or window in pixels.

### `int getScreenHeight()`

- **Description**: Returns the height of the screen or window in pixels.
