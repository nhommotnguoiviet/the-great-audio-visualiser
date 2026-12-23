# The Great Audio Visualiser
## What it is
basically its an audio visualiser (duh) that turns frequency into something that can be seen visually.
## How to use it
theres already a default song i made (very bad) loaded in, or you can choose your own file, or use the microphone.

note that you can only use the microphone while the song isnt playing and vice versa
## How it works
so you give it sound from a song or your mic and it splits it up into its frequencies. 

there is two circles:
- the left one is bass
- the right one is treble

the edge of each circle is the frequencies wrapped around it. the louder a frequency is the more it spikes out, and the whole circle gets bigger as the part of the song gets loud. the treble one also has some extra ripples (cause it looks cool).

they spin while playing, and if theres a sudden jump in loudness like a big bass drop they spin the other direction.

every few milliseconds the circle leaves a copy of its shape behind that grows outwards until its off the screen. the colours slowly go around the rainbow. the fourth wave is black since it looks coolerse

its all in one file (index.html) with no libraries or anything.
## How to run it
open this link to test it out yourself: https://nhommotnguoiviet.github.io/the-great-audio-visualiser/

## Cool demonstration
![alt text](demo.png)