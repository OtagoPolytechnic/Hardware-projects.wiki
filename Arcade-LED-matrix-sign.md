# LED SIGN
## The physical
### Case
The case of the LED sign is made up of 4 cut down pieces of plywood, 10mm thick. The cuts weren’t straight so giving the rest of the measurements wont do any good, but I believe the long boards are 110mm x 380mm or close to it.

The boards were painted with 3 coats of black paint, layered onto the screws as well to hide all the internal ware, but also to style the exterior. 

The acrylic face (not refined down to size) is covered with plastic on both sides of the panel to give off that frosted look, if it at all becomes an issue, removing the plastic and then lightly sanding the face of the acrylic should achieve that frosted look once again.

### LED Board
The LED board itself is loosely contained within the case, between 2 carved slots inside the case. It is trusted to not come out, putting it inside was very difficult especially with how it needed to slot inside the slits, and also the L-Bracket screws that get in the way, so even if it was shaken loose the board will not be lost, would just need adjusting.

The contents of the board, consist of an 8 x 45 LED strip. 45 length-way and 8 vertically. The strips start from the top Left of the board, and snake down towards the bottom left. The strips are connected in a snake like pattern, using copper wiring. The wiring and excess of the strips are held down by tape, and then pressed down by a clear piece of acrylic.
The tape was already appearing to fall loose towards the end of the semester, so if any maintenance is done, replacing the tape and making sure exposed wires remain separated is very important.

The LED strip takes in 3 inputs; 5v power input, ground input, and a signal input. Using the top left as the start of the strip, from top to bottom the 3 inputs should be Ground, then Signal, Then Power.

## Arduino IDE Code
It pasted in sort of weird, but everything below is the code uploaded into the Arduino at present.
You may notice that we are making use of 4 different libraries, the main three are the Adafruit libraries. GFX gives us our text font, any text you can think of this has a font for, the Neopixel is what runs the LED strips normally, the NeoMatrix acts as a form of bridge between the libraries, making it easier to lay positions on the 2d matrix.
There is a base animation, a simple flame that I would want to improve, but more importantly we have the "BIT: STUDIO" text being displayed and scrolled, it also has a fancy wavey animation and colour gradient shifting. Pretty nice.


`
#include <Adafruit_GFX.h>
#include <Adafruit_NeoMatrix.h>
#include <Adafruit_NeoPixel.h>
#include <math.h>

#define PIN 6
#define WIDTH 45
#define HEIGHT 8

String message = "BIT: STUDIO";

Adafruit_NeoMatrix matrix = Adafruit_NeoMatrix(
  WIDTH, HEIGHT, PIN,
  NEO_MATRIX_TOP + NEO_MATRIX_LEFT +
  NEO_MATRIX_ROWS + NEO_MATRIX_ZIGZAG,
  NEO_GRB + NEO_KHZ800
);

// ---------------- STATES ----------------
enum Mode {
  TEXT,
  FIRE_CHASE,
  FIRE_LINGER,
  FIRE_FADE
};

Mode mode = TEXT;

// ---------------- TEXT ----------------
int scrollX;
int textWidth;
float waveT = 0;

// ---------------- FIRE ----------------
uint8_t heat[WIDTH][HEIGHT];

int fireFrame = 0;

// ---------------- FIRE UPDATE ----------------
void updateFireSmall() {

  // limit fire height (ONLY bottom 5 rows active)
  const int fireHeight = 5;

  // STEP 1: ignite bottom with gaps (break wall effect)
  for (int x = 0; x < WIDTH; x++) {

    if (random(0, 100) < 85) {
      heat[x][HEIGHT - 1] = random(120, 255);
    } else {
      heat[x][HEIGHT - 1] = 0; // creates holes in flame
    }
  }

  // STEP 2: propagate upward with sideways spread
  for (int y = HEIGHT - 2; y >= HEIGHT - fireHeight; y--) {
    for (int x = 0; x < WIDTH; x++) {

      int spread =
        heat[x][y + 1] +
        heat[max(0, x - 1)][y + 1] +
        heat[min(WIDTH - 1, x + 1)][y + 1];

      heat[x][y] = (spread / 3);

      // stronger decay = shorter flame
      heat[x][y] = max(0, heat[x][y] - 22);

      // extra randomness = breaks “wall”
      heat[x][y] += random(-10, 10);
    }
  }

  // STEP 3: kill everything above fire zone
  for (int y = 0; y < HEIGHT - fireHeight; y++) {
    for (int x = 0; x < WIDTH; x++) {
      heat[x][y] = 0;
    }
  }
}

// ---------------- FIRE DRAW ----------------
void drawFireSmall() {

  for (int x = 0; x < WIDTH; x++) {
    for (int y = 0; y < HEIGHT; y++) {

      uint8_t v = heat[x][y];

      if (v < 20) continue;

      uint32_t color = matrix.Color(v, v / 4, 0);

      matrix.drawPixel(x, y, color);
    }
  }
}

// ---------------- TEXT DRAW ----------------
void drawText() {

  matrix.fillScreen(0);

  for (int i = 0; i < message.length(); i++) {

    int x = scrollX + (i * 6);
    int y = (sin(waveT + i * 0.5) * 2);

    int r = (sin(waveT + i * 0.2) * 127) + 128;
    int g = (sin(waveT + i * 0.3 + 2) * 127) + 128;
    int b = (sin(waveT + i * 0.4 + 4) * 127) + 128;

    matrix.setTextColor(matrix.Color(r, g, b));
    matrix.setCursor(x, y);
    matrix.print(message[i]);
  }

  waveT += 0.2;
}

// ---------------- SETUP ----------------
void setup() {

  matrix.begin();
  matrix.setBrightness(40);
  matrix.setTextWrap(false);

  textWidth = message.length() * 6;
  scrollX = WIDTH;

  randomSeed(analogRead(0));
}

// ---------------- LOOP ----------------
void loop() {

  matrix.fillScreen(0);

  switch (mode) {

    case TEXT:

      drawText();
      matrix.show();

      scrollX--;

      if (scrollX < -textWidth) {
        mode = FIRE_CHASE;
        fireFrame = 0;
      }
      break;

    case FIRE_CHASE:

      updateFireSmall();
      drawFireSmall();
      matrix.show();

      fireFrame++;

      if (fireFrame > 60) {
        mode = FIRE_LINGER;
        fireFrame = 0;
      }
      break;

    case FIRE_LINGER:

      updateFireSmall();
      drawFireSmall();
      matrix.show();

      fireFrame++;

      if (fireFrame > 80) {
        mode = FIRE_FADE;
        fireFrame = 0;
      }
      break;

    case FIRE_FADE:

      for (int x = 0; x < WIDTH; x++) {
        for (int y = 0; y < HEIGHT; y++) {
          heat[x][y] = max(0, heat[x][y] - 25);
        }
      }

      drawFireSmall();
      matrix.show();

      fireFrame++;

      if (fireFrame > 50) {
        mode = TEXT;
        scrollX = WIDTH;
      }
      break;
  }

  delay(40);
}
`