Our Simon says machine parts list:

(1) Piezo buzzer

(3) LEDs

(3) 1k resistors

(1) bread board

(1) Arduino Uno

(3) pushbuttons

Various patch cords

The Simon says machine project was relatively straightforward. Our group met several times to finalize our hardware layout and the code, and there were relatively few issues. The Simon says machine works by flashing a series of lights and waiting for the user to repeat the light sequence correctly. If the user inputs the correct sequence, the lights flash and a longer light sequence flashes and the user is challenged to repeat it again. If the user inputs the wrong sequence, the lights flash twice and the game is restarted. Each light is accompanied by a tone from a piezo electric buzzer, which sounds when the lights flash, weather automatically or when a button is pressed. It also plays a “losing tone” when the user inputs the wrong sequence.

I’ve included a diagram of the board made using TinkerCAD:

