The comparespace component drives the compare UI of the two messages.

The logic for the compare tool can be found: `src/messageReader/compareMessages/messageCompare.ts`
The algorithm to compare two messages is roughly as follows:

1. Order messages so the longest is always `message1`.
2. Create two pointers, one at the beginning of each message.
3. Compare the current segment header
4. If they are the same, move both pointers down one segment and move to the next step.
5. If they are different, move the pointer on the right message down one segment and check again.
6. If the bottom of the right list is reached, move the left pointer down one and reset the right pointer.
7. Repeat steps 3-6 until match is found.
8. When a match is found, note the number of times each side had to reset.
9. Move each pointer down one segment and go back to step 3.
10. When a pointer reaches the end of the message note how many segment remain on the other message.


A comparison of these two sets of segments:

* MSH --- MSH
* PID --- PID
* PV1 --- FT1
* FT1 --- PD1
* IN1 --- GT1

Should result in:

* MSH --- MSH
* PID --- PID
* PV1 --- N/A
* FT1 --- FT1
* IN1 --- N/A
* N/A --- PD1
* N/A --- GT1