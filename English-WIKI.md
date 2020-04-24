# GDL API Function List
* [C++/Aduino Example Tutorial](#C++/Aduino示例教程)
* [References](#参考)
    * [begin](#begin)
    * [drawPixel](#drawPixel)
    * [fillScreen](#fillScreen)
    * [drawFastVLine](#drawFastVLine)
    * [drawFastHLine](#drawFastHLine)
    * [drawRect](#drawRect)
    * [fillRect](#fillRect)
    * [drawCircle](#drawCircle)
    * [drawCircleHelper](#drawCircleHelper)
    * [fillCircle](#fillCircle)
    * [fillCircleHelper](#fillCircleHelper)
    * [drawTriangle](#drawTriangle)
    * [fillTriangle](#fillTriangle)
    * [drawRoundRect](#drawRoundRect)
    * [fillRoundRect](#fillRoundRect)
    * [drawBitmap](#drawBitmap)
    * [drawXBitmap](#drawXBitmap)
    * [drawGrayscaleBitmap](#drawGrayscaleBitmap)
    * [drawRGBBitmap](#drawRGBBitmap)
    * [drawChar](#drawChar)
    * [getTextBounds](#getTextBounds)
    * [getRotation](#getRotation)
    * [getCursorX](#getCursorX)
    * [getCursorY](#getCursorY)
    * [setTextSize](#setTextSize)
    * [setFont](#setFont)
    * [setRotation](#setRotation)
    * [setCursor](#setCursor)
    * [setTextColor](#setTextColor)
    * [setTextWrap](#setTextWrap)
    * [width](#width)
    * [hight](#hight)
    * [cp437](#cp437)
* [UI](#UI)
    * [begin](#begin)
    * [setTheme](#setTheme)
    * [setGestureArea](#setGestureArea)
    * [draw](#draw)
    * [drawString](#drawString)
    * [refresh](#refresh)
    * [endInput](#endInput)
    * [getGestureArea](#getGestureArea)
    * [creatKeyPad](#creatKeyPad)
    * [creatButton](#creatButton)
    * [creatText](#creatText)
    * [creatSlider](#creatSlider)
    * [creatSwitch](#creatSwitch)
    * [creatTableview](#creatTableview)
    * [creatBar](#creatBar)
* [Touch](#Touch)
	
	
# C++/Arduino Example Tutorial
```C++
    #include "DFRobot_GDL.h"

    #define TFT_DC  2
    #define TFT_CS  3
    #define TFT_RST 4

    DFRobot_ST7789_240x240_HW_SPI screen(/*dc=*/TFT_DC,/*cs=*/TFT_CS,/*rst=*/TFT_RST);

    void setup() {
         Serial.begin(115200);
         screen.begin();
    }

    void loop(){
        ///Set font size to 4, font range 1-4
        screen.setTextSize(2);
        //Set screen color 
        screen.fillScreen(COLOR_RGB565_BLACK);
        screen.setFont(&FreeMono12pt7b);//Set font to FreeMono12pt7b
        screen.setCursor(/*x=*/10,/*y=*/120);
        //Set text color 
        screen.setTextColor(COLOR_RGB565_LGRAY);
        //Set to text auto-wrap mode, true=Auto-wrap, false=No auto-wrap
        screen.setTextWrap(true);
        screen.print("HelloWorld!");
        delay(500);
    }
```
* **Note:** In `ino`file, we have different constructors for various ICs and screens with different resolution: different MCUs define different pins. These functions can be directly called. All other parameters determine the connection of display.



# References

## begin
*  **C Prototype:**

```C++
void DFRobot_GDL::begin()
```

* **Description:** Initialize screen and specify transmission rate
* **Parameter:** none
* **Return Value:** none 

## drawPixel	
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::drawPixel(int16_t x, int16_t y, uint16_t color)
```

* **Description:** draw a pixel at`(x, y)`
* **Parameter:**
	* `x`: x-coordinate of the pixel
	* `y`: y-coordinate of the pixel
	* `color`: pixel color, RGB565 format
* **Return Value:** none


## fillScreen	
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::fillScreen(uint16_t color)
```

* **Description:** this is screen clear function:`color` is in RGB565 format
* **Parameter:** 
	* `color`: color to fill the screen, RGB565 format
* **Return Value:** none

## drawFastVLine	
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::drawFastVLine(int16_t x, int16_t y, int16_t h, uint16_t color)
```

* **Description:** function to draw vertical line fast；taking the `(x, y)` as a starting point, draw a vertical line with height`h`
* **Parameter:**
    * `x`: x-coordinate of the starting point of the vertical line
    * `y`: y-coordinate of the starting point of the vertical line 
    * `h`: the height of the vertical line  
	* `color`: the color of the vertical line, RGB565 format 
* **Return Value:** none


## drawFastHLine	
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::drawFastHLine(int16_t x, int16_t y, int16_t h, uint16_t color)
```

* **Description:** function to draw horizontal line fast: taking the `(x, y)` as a starting point, draw a horizontal line with length `h`
* **Parameter:**
    * `x`: x-coordinte of the starting point of the horizontal line 
    * `y`: y-coordinate of the starting point of the horizontal line 
    * `h`: horizontal line length
	* `color`: the horizontal line color, RGB565 format 
* **Return Value:** none 

## drawRect	
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::drawRect(int16_t x, int16_t y, int16_t w, int16_t h, uint16_t color)
```

* **Description:** draw a hollow rectangle at `(x, y)` with width `w` and height `h`
* **Parameter:**
    * `x`: x-coordinate of the starting point of the rectangle
    * `y`: y-coordinate of the starting point of the rectangle 
    * `w`: rectangle width 
    * `h`: rectangle height 
	* `color`: rectangle color, RGB565 format 
* **Return Value:** none


## fillRect	
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::fillRect(int16_t x, int16_t y, int16_t w, int16_t h, uint16_t color)
```

* **Description:** draw a filled rectangle at `(x, y)` with width`w` and height `h`
* **Parameter:**
    * `x`: x-coordinate of the starting point of the rectangle
    * `y`: y-coordinate of the starting point of the rectangle
    * `w`: rectangle width 
    * `h`: rectangle height 
	* `color`: rectangle color, RGB565 format 
* **Return Value:** none


## drawCircle	
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::drawCircle(int16_t x0, int16_t y0, int16_t r, uint16_t color)
```

* **Description:** draw a circle outline at`(x0, y0)` with radius `r`; The diameter`2*r+1`; `color` to draw with.
* **Parameter:** 
	* `x0`,`y0`: center point 
	* `r`: Radius of circle: Radius = `r`
	* `color`: define the color 
* **Return Value:** none
	

## drawCircleHelper
* **C++/Arduino Prototype:**

```C++
void GDFRobot_GDL::drawCircleHelper(int16_t x0, int16_t y0, int16_t r, uint8_t cornername,uint16_t color)
```

* **Description:** `drawCircleHelper` draw a quarter-circle at`(x0, y0)` with radius `r`, used to do circles and roundrects.
`cornername` mask bit for making quarter-circles, multiple combinations. 
* **Parameter:**
	*  `x0`,`y0`: circle center point
	* `r`: Radius of circle: Radius = `r`
	* `cornername`:Mask bit＃1 or bit ＃2 to indicate which quarters of the circle we are doing.  
	* `color`: circle color, RGB565 format 
* **Return Value:** none


## fillCircle	
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::fillCircle(int16_t x0, int16_t y0, int16_t r, uint16_t color)
```

* **Description:** draw a filled circle at`(x0, y0)` with radius `r`. The diameter`2*r+1`, `color` to draw with.
* **Parameter:**
	* `x0`,`y0`: circle center point 
	* `r`: Radius of circle: Radius = `r`
	* `color`: circle color, RGB565 format
* **Return Value:** none


## fillCircleHelper	
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::fillCircleHelper(int16_t x0, int16_t y0, int16_t r, uint8_t cornername,int16_t delta, uint16_t color)
```	

* **Description:** `fillCircleHelper` draw a filled quarter-circle at `(x0, y0)` with radius `r`, used to do circles or roundRects. 
`cornername` mask bit for making quarter-circles, multiple combinations. 
* **Parameter:**
    * `x0`,`y0`: circle center point
	* `r`: Radius of circle :Radius = `r`
	* `cornername`: Mask bit ＃1 or bit ＃2 to indicate which quarters of the circle we are doing. 
	* `color`: circle color, RGB565 format
* **Return Value:** none

 
## drawTriangle	
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::drawTriangle(int16_t x0, int16_t y0, int16_t x1, int16_t y1,int16_t x2, int16_t y2, uint16_t color)
```

* **Description:** draw a hollow triangle, 16-bit. `x0/y0`,`x1/y1`,`x2/y2` are the three vertexes of the triangle.
* **Parameter:**
    * `x0`: X0 vertex x-coordinate
    * `y0`: y0 vertex y-coordinate	
	* `x1`: X1 vertex x-coordinate
	* `y1`: y1 vertex y-coordinate
	* `x2`: X2 vertex x-coordinate
	* `y2`: y2 vertex y-coordinate
	* `color`: triangle color, RGB565 format
* **Return Value:** none

  
## fillTriangle	
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::fillTriangle(int16_t x0, int16_t y0, int16_t x1, int16_t y1,int16_t x2, int16_t y2, uint16_t color)
```  

* **Description:** draw a filled triangle, 16 bit. `x0/y0`,`x1/y1`,`x2/y2` are the three vertexes of the triangle.
* **Parameter:**
    * `x0`: X0 vertex x-coordinate
    * `y0`: y0 vertex y-coordinate
	* `x1`: X1 vertex x-coordinate
	* `y1`: y1 vertex y-coordinate
	* `x2`: X2 vertex x-coordinate
	* `y2`: y2 vertex y-ccordinate
	* `color`: triangle color, RGB565
* **Reture Value:** none

## drawRoundRect	
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::drawRoundRect(int16_t x0, int16_t y0, int16_t w, int16_t h,int16_t radius, uint16_t color)
```

* **Description:**  draw a hollow round Rectangle at `x`/`y`（top-left）with width `w` and height `h`. Some parts of the frame can be displayed outside of the boundary.
Corner round radius: r. Requirements: `w>=2*(r+1)` and `h>=2*(r+1)`. If `w` or `h` is smaller than `2*(r+1)`, define the function r.
* **Parameter:**
    * `x`: top left corner x coordinate
    * `y`: top left corner y coordinate
	* `w`: round rectangle width
	* `h`: round rectangle heigth
	* `r`: Radius of corner rounding
	* `color`: round rectangle color, RGB565 format.
* **Return Value:** none


  
## fillRoundRect	
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::fillRoundRect(int16_t x0, int16_t y0, int16_t w, int16_t h,int16_t radius, uint16_t color)
```  

* **Description:**  draw a filled round rectangle at `x`/`y` （top left） with width `w` and height `h`. Some parts of the frame can be dislayed outside of the boundary. 
Corner round radius: r. Requirements: `w>=2*(r+1)` and `h>=2*(r+1)`. If `w` or `h` is smaller than `2*(r+1)`, define the function r.
* **Parameter:**
    * `x`: top left corner x-coordinate
    * `y`: top left corner y-coordinate	
	* `w`: round rectangle width
	* `h`: round rectangle height
	* `r`: Radius of corner rounding 
	* `color`: round rectangle color, RGB565.
* **Return Value:** none


## drawBitmap
* **C++/Arduino Prototype:**

```C++
void DFRobot_GDL::drawBitmap(int16_t x, int16_t y, const uint8_t bitmap[],int16_t w, int16_t h, uint16_t color)

void DFRobot_GDL::drawBitmap(int16_t x, int16_t y, const uint8_t bitmap[],int16_t w, int16_t h, uint16_t color, uint16_t bg)

void DFRobot_GDL::drawBitmap(int16_t x, int16_t y, uint8_t *bitmap,int16_t w, int16_t h, uint16_t color)

void DFRobot_GDL::drawBitmap(int16_t x, int16_t y, uint8_t *bitmap,int16_t w, int16_t h, uint16_t color, uint16_t bg)
```

* **Description:** `drawBitmap` overload multiple functions. Draw a monochrome bitmap at the specified `x`, `y` position. Some parts of the bitmap may not be displayed within the boundary.
The `bitmap` is a bitmap specified by an array or pointed to the beginning pointer of the bitmap. `w` and ` h` are the height and width of the bitmap; `color` 16-bit 5-6-5 color to draw pixels with, and` bg` 16-bit 5-6-5 color to draw 
background with.
* **Parameter:**
    * `x`: X position
    * `y`: Y position
    * `bitmap`: bitmap array or pointer to the start of the bitmap
    * `w`: the width of the bitmap
    * `h`: the height of the bitmap
    * `color`: draw 16-bit 5-6-5 monochrome picture color
    * `bg`: draw a 16-bit background color of 5-6-5
* **Return value:** none


## drawXBitmap 
* C++/Arduino prototype:
 
```C++
void DFRobot_GDL::drawXBitmap(int16_t x, int16_t y, const uint8_t bitmap[],int16_t w, int16_t h, uint16_t color)
```
* **Description:** `drawXBitmap` draw PROGMEM-resident XBitMap Files (*.xbm), exported from GIMP. Usage: Export from GIMP to *.xbm, rename *.xbm to *.c and open in the editor. C Array can be directly used with this function. There is no RAM-resident version of this function; if generating bitmaps in RAM, use the format defined by drawBitmap() and call that instead.
Draw a monochrome bitmap at the specified `x`,` y` position (top left corner of the bitmap). Some parts of the bitmap may not be displayed within the display boundary. The bitmap is specified by an array of `bitmap` or. `w`,` h` are the height and width of the bitmap; `color` draws the color of the 16-bit 5-6-5 monochrome image.
* **Parameter:**
    * `x`: X position
    * `y`: Y position
    * `bitmap`: array of bitmap
    * `w`: the width of the bitmap
    * `h`: the height of the bitmap
    * `color`: draw 16-bit 5-6-5 monochrome picture color
* **Return value:** none


## drawGrayscaleBitmap
* **C++/Arduino Prototype:**
    
```C++
void DFRobot_GDL::drawGrayscaleBitmap(int16_t x, int16_t y, const uint8_t bitmap[],int16_t w, int16_t h)

void DFRobot_GDL::drawGrayscaleBitmap(int16_t x, int16_t y, uint8_t *bitmap,int16_t w, int16_t h)

void DFRobot_GDL::drawGrayscaleBitmap(int16_t x, int16_t y,const uint8_t bitmap[], const uint8_t mask[],int16_t w, int16_t h)

void DFRobot_GDL::drawGrayscaleBitmap(int16_t x, int16_t y,uint8_t *bitmap, uint8_t *mask, int16_t w, int16_t h)
```
* **Explanation:** `drawGrayscaleBitmap` overloads multiple functions, it aims to draw a progmemeresident 8-bit image (grayscale) at the specified position (x, y).
Especially suitable for 8-bit display devices, such as IS31FL3731; no subtractive color / expansion. Draw an 8-bit bitmap at the specified `x`,` y` position (upper left corner of the bitmap). Some parts of the bitmap may not be within the display boundary. The bitmap is specified by the array as `bitmap` or a pointer to the start of the bitmap;` mask` is a byte array with a masked bitmap. `w`,` h` are the height and width of the bitmap.
* **Parameter:**
    * `x`:X position。
    * `y`:Y position。
    * `bitmap`:grayscale bitmap array or pointer to the start of grayscale bitmap。
    * `mask`:byte array with masked bitmap。
    * `w`:the width of the bitmap。
    * `h`:the height of the bitmap。
* **Return value:** None

## drawRGBBitmap
* **C++/Arduino prototype:**

```C++
void DFRobot_GDL::drawRGBBitmap(int16_t x, int16_t y, const uint16_t bitmap[],int16_t w, int16_t h)

void DFRobot_GDL::drawRGBBitmap(int16_t x, int16_t y, uint16_t *bitmap,int16_t w, int16_t h)

void DFRobot_GDL::drawRGBBitmap(int16_t x, int16_t y,const uint16_t bitmap[], const uint8_t mask[],int16_t w, int16_t h)

void DFRobot_GDL::drawRGBBitmap(int16_t x, int16_t y,uint16_t *bitmap, uint8_t *mask, int16_t w, int16_t h)
```
* **Explanation:** `drawRGBBitmap` has multiple functions overloaded. Draw a 16-bit image (RGB 5/6/5) where the ram resides at the specified `x`,` y` position (upper left corner of the bitmap); used for 16-bit display device; no color restoration is performed. Some parts of the bitmap may not be within the display boundary. 
The bitmap is specified by the array as `bitmap` or a pointer to the start of the bitmap;` mask` is a byte array with a masked bitmap. `w`,` h` are the height and width of the bitmap.
* **Parameter:**
    * `x`:X position。
    * `y`:Y position。
    * `bitmap`:bitmap array or pointer to the start of the bitmap.。
    * `mask`:it is a byte array with a mask bitmap。
    * `w`:the width of the bitma。
    * `h`:the height of the bitmap。
* **Return value:** None


## drawChar
* **C++/Arduino prototype:**

```C++
void DFRobot_GDL::drawChar(int16_t x, int16_t y, unsigned char c, uint16_t color,uint16_t bg, uint8_t size)

void DFRobot_GDL::drawChar(int16_t x, int16_t y, unsigned char c, uint16_t color,uint16_t bg, uint8_t size_x,uint8_t size_y)
```
* **Explanation:** `drawChar` is designed to draw a character, it is also overloaded. Draw the character at the specified `x`,` y` position (the upper left corner of the character). 
`size` is to set the font magnification level. `size_z` and` size_y` are designed to customize the enlargement level of the font's length and width.
* **Parameter:**
    * `x`:X position。
    * `y`:Y position。
    * `c`:8-bit character index character (similar to ascii)。
    * `color`:draw the character color of 16-bit 5-6-5
    * `bg`:Draw a 16-bit background color of 5-6-5。
    * `size`:font enlargement level (level 1-6), 1 is the" original "size.
    * `size_z`:The font magnification level is on the x-axis (level 1-6), 1 is the" original "size.
    * `size_y`:the font magnification level is on the y-axis (level 1-6), 1 is the" original "size.
* **Return value:** None

## getTextBounds
* **C++/Arduino prototype:**

```C++
void DFRobot_GDL::getTextBounds(const char *string, int16_t x, int16_t y,int16_t *x1, int16_t *y1, uint16_t *w, uint16_t *h)

void DFRobot_GDL::getTextBounds(const __FlashStringHelper *s, int16_t x, int16_t y,int16_t *x1, int16_t *y1, uint16_t *w, uint16_t *h)

void DFRobot_GDL::getTextBounds(const String &str, int16_t x, int16_t y,int16_t *x1, int16_t *y1, uint16_t *w, uint16_t *h)
```

* **Explanation:** The help program `getTextBounds` is used to determine the size of the string with the current font / size. Pass the string and cursor position, return the UL angle and W, H. It has also been reloaded.
* **Parameter:**
    * `string`:ascii string to be measured.
    * `s`:flash ascii string to be measured.
    * `str`:measure ascii strings (as arduino string () class).。
    * `x`:Current cursor X.
    * `y`:current cursor y.
    * `x1`:boundary X coordinate, set by function.
    * `y1`:boundary y coordinate, set by function.
    * `w`:border width, set by function.
    * `h`:border height, set by function
* **Return value:** None

## getRotation
* **C prototype:**

```C++
uint8_t getRotation(void)
```

* **Explanation:** `getRotation` gets the rotation setting of the display. Used to determine the current display direction, 0 to 3 corresponds to 4 basic rotations.
* **Parameter:** None
* **Return value:** 0-3; corresponds to 4 basic rotations.

Parameter  | Description
--------:| :-----------
0          | No rotation, horizontal
1          | Rotate 90 degrees clockwise
2          | Rotate 180 degrees clockwise
3          | Rotate 270 degrees clockwise

## getCursorX
* **C prototype:**

```C++
int16_t getCursorX(void)
```

* **Description:** `getCursorX` gets the position of the text cursor X.
* **Parameter:** None
* **Return value:** The position of the text cursor X.

## getCursorY
* **C prototype:**

```C++
int16_t getCursorY(void)
```

* **Explanation:** `getCursorY`获取文本光标Y的位置。
* **Parameter:** None
* **Return value:** The position of the text cursor Y.


## setTextSize
* **C++/Arduino原型:**

```C++
void DFRobot_GDL::setTextSize(uint8_t s)

void DFRobot_GDL::setTextSize(uint8_t sx, uint8_t sy)
```

* **Explanation:** `setTextSize` is used to set the" zoom in "size of text. `size` is to set the font magnification level; the length and width are set by the function. `sx` and` sy` are designed to customize the enlargement level of the font's length and width.
* **Parameter:**
    * `s`:the desired text size. 1 is the default 6x8, 2 is 12x16, 3 is 18x24, and so on.
    * `sx`:The width of the text required for sx is enlarged horizontally on the x-axis. 1 is the default.
    * `sy`:sx required text width magnification horizontally on the y-axis. 1 is the default.
* **Return value:** None
   
## setFont
* **C++/Arduino prototype:**

```C++
void DFRobot_GDL::setFont(const GFXfont *f = NULL)
```

* **Description:** `setFont` is intended to set the font display when printing (), which can be customized or default. `size` is to set the font magnification level; the length and width are set by the function. `sx` and` sy` are designed to customize the enlargement level of the font's length and width.
* **Parameter:**
    * `f`:pointer to the font structure, pointing to GFXfont or gdl_Font_t.

* **Return value:** None

## setRotation
* **C++/Arduino prototype:**

```C++
void DFRobot_GDL::setRotation(uint8_t r)
```

* **Description:** Set the rotation direction, `r` is valid for 0,1,2,3.
* **Parameter:**
    * `r`:The rotation direction of the font. <br>

Parameter | Description 
--------:| :-----------
0        | No rotation, horizontal
1        | Rotate 90 degrees clockwise
2        | Rotate 180 degrees clockwise
3        | Rotate 270 degrees clockwise

* **Return value:** None

## setCursor
* **C prototype:**

```C++
void setCursor(int16_t x, int16_t y)
```

* **Explanation:** `setCursor` sets the cursor position.
* **Parameter:**
    * `x`:X coordinate (pixels).
    * `y`:Y coordinate (pixels).

* **Return value:** None

## setTextColor
* **C prototype:**

```C++
void setTextColor(uint16_t c)

void setTextColor(uint16_t c, uint16_t bg)
```

* **Explanation:** `setTextColor` sets the text font color and transparent background or sets the text font color to customize the background color. For a "transparent" background, the background and foreground are set to the same color instead of using separate logos.
* **Parameter:**
    * `c`:Set 16-bit 5-6-5 color to draw text.
    * `bg`:Set 16-bit 5-6-5 color to draw background / fill.

* **Return value:** None

## setTextWrap
* **C prototype:**

```C++
void setTextWrap(uint16_t c)
```

* **Explanation:** `setTextColor` sets whether the text is too long for the screen width to automatically wrap (otherwise cut).
* **Parameter:**
    * `c`: `true` is used for word wrapping, and `false` is used for cropping.

* **Return value:** None

## width
* **C prototype:**

```C++
int16_t width(void)
```

* **Explanation:** `width` gets the display width, taking into account the current rotation.
* **Parameter:** None
* **Return value:** Width (in pixels).

## hight
* **C prototype:**

```C++
int16_t hight(void)
```

* **Explanation:** `hight` gets the display length, taking into account the current rotation.
* **Parameter:** None
* **Return value:** Length (in pixels).

## cp437
* **C prototype:**

```C++
void cp437(boolean x=true)
```

* **Explanation:** `setTextColor` enables (or disables) the code page 437 compatible character set. There is a longest error in glcdfont.c-1 character (# 176, 'light shade' block) is missing-this removes the index of each character behind it. But many codes are character indexes written with error codes. By default, the library uses the "wrong" behavior of the original file and the old sketches still work. Use 'true' to use the correct CP437 character value in your code.
* **Parameter:**
    * `c`:true = enable (new behavior), false = disable (old behavior).

* **Return value:** None

# UI
# C ++ / Aduino example tutorial
```C ++
#include "DFRobot_UI.h"
#include "Arduino.h"
#include "DFRobot_GDL.h"
#include "DFRobot_Touch.h"

/* M0 */
#if defined ARDUINO_SAM_ZERO
#define TFT_DC 7
#define TFT_CS 5
#define TFT_RST 6
#define TOUCH_CS A3
/* ESP32 and ESP8266 */
#elif defined (ESP32) || defined (ESP8266)
#define TFT_DC D3
#define TFT_CS D4
#define TFT_RST D5
#define TOUCH_CS D6
/* AVR series motherboard */
#else
#define TFT_DC 2
#define TFT_CS 3
#define TFT_RST 4
#define TOUCH_CS 5
#endif

// Touch constructor to construct the touched object
DFRobot_Touch_XPT2046 touch (/* cs = */ TOUCH_CS);
// Screen constructor, the object that constructs the screen
DFRobot_ILI9341_240x320_HW_SPI screen (/* dc = */ TFT_DC, /* cs = */ TFT_CS, /* rst = */ TFT_RST);

/**
 * @brief UI constructor
 * @param gdl screen object
 * @param touch touch object
 */
DFRobot_UI ui (& screen, & touch);

uint8_t value1 = 0;
uint8_t value2 = 0;
uint8_t value3 = 0;
// Callback function of progress bar bar1
void barCallback1 (DFRobot_UI :: sBar_t & obj) {
    // Automatically make the progress bar value +1 every time;
   delay (50);
    obj.setValue (value1);
if (value1 <100) value1 ++;
}
// Callback function of progress bar bar2
void barCallback2 (DFRobot_UI :: sBar_t & obj) {
    // Automatically make the progress bar value +1 every time;
    delay (50);
    obj.setValue (value2);
if (value2 <100) value2 ++;
The
}
// The callback function of the progress bar bar3
void barCallback3 (DFRobot_UI :: sBar_t & obj) {
    // Automatically make the progress bar value +1 every time;
    delay (50);
    obj.setValue (value3);
if (value3 <100) value3 ++;
}
void setup ()
{
  
  Serial.begin (9600);
  // ui initialization
  ui.begin ();
  ui.setTheme (DFRobot_UI :: MODERN);

  // Display the string on the screen
  ui.drawString (/* x = */ 33, /* y = */ screen.height () / 5 * 4, "Page of loading", COLOR_RGB565_WHITE, ui.bgColor, /* fontsize = */ 2, /* Invert = */ 0);
  // Create a progress bar control
  DFRobot_UI :: sBar_t & bar1 = ui.creatBar ();
  /** User-defined progress bar parameters */
  bar1.setStyle (DFRobot_UI :: COLUMN);
  bar1.fgColor = COLOR_RGB565_GREEN;
  bar1.setCallback (barCallback1);
  ui.draw (& bar1, /* x = */ 33, /* y = */ screen.height () / 5 * 3);
  
  DFRobot_UI :: sBar_t & bar2 = ui.creatBar ();
  /** User-defined progress bar parameters */
  bar2.setStyle (DFRobot_UI :: CIRCULAR);
  bar2.setCallback (barCallback2);
  ui.draw (& bar2, /* x = */ 120, /* y = */ screen.height () / 5 * 2);

  DFRobot_UI :: sBar_t & bar3 = ui.creatBar ();
  /** User-defined progress bar parameters */
  bar3.fgColor = COLOR_RGB565_BLUE;
  bar3.setStyle (DFRobot_UI :: BAR);
  bar3.setCallback (barCallback3);
  ui.draw (& bar3, /* x = */ (screen.width ()-bar3.width) / 2, /* y = */ screen.height () / 5 * 1);
}


void loop ()
{
  // Refresh all controls
  ui.refresh ();
}
```
* **Explanation:** 
    * `DFRobot_UI ui(&screen, &touch)`UI constructor can pass in screen and touch objects.
    * `DFRobot_UI ui(&screen, NULL)`UI constructor can only pass in screen objects, other objects are empty.


## begin 
* **C++ prototype:**

```C++
void DFRobot_UI::begin()
```

* **Explanation:** The `begin` initialization function initializes the parameters used by the UI.
* **Parameter:** None。
* **Return value:** None。

## setTheme
* **C++ prototype:**

```C++
void DFRobot_UI::setTheme(eTheme_t the)
```

* **Explanation:** `setTheme` sets the UI theme function and initializes the parameters used by the UI. `the` is eTheme_t type data and contains two themes.
* **Parameter:** 
    * `the`:CLASSIC is a classic theme, MODERN is a popular theme.
* **Return value:** None

## setGestureArea
* **C++ prototype:**

```C++
void DFRobot_UI::setGestureArea(uint16_t x,uint16_t y,uint16_t width,uint16_t height)
```

* **Explanation:** `setGestureArea` sets the gesture recognition area for touch.
* **Parameter:** 
    * `x`:the x coordinate of the start position of the recognition area.
    * `x`:the y coordinate of the start position of the recognition area.
    * `width`: the width of the recognition area.
    * `height`:the height of the recognition area.
* **Return value:** None

## draw
* **C++ prototype:**

```C++
void DFRobot_UI::draw(sObject_t *obj,uint16_t posx = 0,uint16_t posy = 0,uint16_t width = 0,uint16_t height = 0)
```

* **Explanation:** Drawing control.
* **Parameter:** 
    * `obj`:control object
    * `posx`: the x coordinate of the control
    * `posy`: the y coordinate of the control
    * `width`: the width of the control
    * `height`: the height of the control
* **Return value:** None

## drawString
* **C++ prototype:**

```C++
void DFRobot_UI::drawString(int16_t x, int16_t y, char  *c, uint16_t color, uint16_t bg, uint8_t size, boolean mode)
```

* **Explanation:** draw string. Start drawing the string `c` at (` x, y`).
* **Parameter:** 
    * `x`: the x coordinate of the string to be drawn on the screen
    * `y`: the x coordinate of the string to be drawn on the screen
    * `c`: pointer to character array
    * `color`: font color
    * `bg`: font background color
    * `size`: font size
    * `mode`:font display mode. `0`: normal display;` 1`: color inversion
* **Return value:** None

## refresh
* **C++ prototype:**

```C++
void DFRobot_UI::refresh()
```

* **Explanation:** `refresh` refreshes the screen.
* **Parameter:** None
* **Return value:** None

## endInput
* **C++ prototype:**

```C++
void DFRobot_UI::endInput()
```

* **Explanation:** `endInput` makes the text box stop input.
* **Parameter:** None
* **Return value:** None

## getGestureArea
* **C prototype:**

```C++
eGestures_t getGestures()
```

* **Explanation:** `getGestureArea` gets gestures.
* **Parameter:** None
* **Return value:** `eGestures_t` type data represents different gestures.

Return parameter | Description
-----------: | :-----------
DUPGLIDE     | Swipe up
DDOWNGLIDE   | Swipe down
DLEFTGLIDE   | swipe left
DRIGHTGLIDE  | swipe right
DLONGPRESSDE | Long press on the screen
DSINGLECLICK | Click on the screen
DDOUBLECLICK | Double tap the screen
NONE         | No gesture

## creatKeyPad
* **C prototype:**

```C++
sKeyPad_t &creatKeyPad()
```

* **Explanation:** `creatKeyPad` creates a numeric keyboard on the screen.
* **Parameter:** None
* **Return value:** The address of the numeric keyboard object.

## creatButton
* **C prototype:**

```C++
sButton_t &creatButton()
```

* **Explanation:** `creatButton` creates a button control on the screen.
* **Parameter:** None
* **Return value:** The address of the button object.

## creatText
* **C prototype:**

```C++
sTextBox_t &creatText()
```

* **Explanation:** `creatText` creates a text box control on the screen.
* **Parameter:** None
* **Return value:** The address of the text box object.

## creatSlider
* **C prototype:**

```C++
sSlider_t &creatSlider()
```

* **Explanation:** `creatSlider` creates a slider control on the screen.
* **Parameter:** None
* **Return value:** The address of the slider object.。

## creatSwitch
* **C prototype:**

```C++
sSwitch_t &creatSwitch()
```

* **Explanation:** `creatSwitch` creates a switch control on the screen.
* **Parameter:** None
* **Return value:** The address of the switch object.。

## creatTableview
* **C prototype:**

```C++
sTableview_t &creatTableview()
```

* **Explanation:** `creatTableview` creates a form view control on the screen.
* **Parameter:** None
* **Return value:** The address of the form view object.。

## creatBar
* **C prototype:**

```C++
sBar_t &creatBar()
```

* **Explanation:** `creatBar` creates a progress bar on the screen.
* **Parameter:** None
* **Return value:** The address of the progress bar object.

# Touch
## Touch constructor
* DFRobot_Touch_GT911
    * **Explanation:** Constructor of touch chip GT911
    * **Usage:**
```C++
// Touch constructor to construct the touched object
DFRobot_Touch_GT911 touch(/*cs=*/TOUCH_CS);
```

* DFRobot_Touch_XPT20466
    * **Explanation:** Constructor of touch chip XPT2046
    * **Usage:**
```C++
// Touch constructor to construct the touched object
DFRobot_Touch_XPT2046 touch(/*cs=*/TOUCH_CS);
```
