# Prototype Testing Checklist

## Prototype
The first-room browser prototype demonstrates the opening note, library clue, four-digit desk lock, brass key, and hidden door.

## Test Cases
| Test | Steps | Expected result | Status |
|---|---|---|---|
| Start screen | Open `index.html` | Bedroom and note appear | Passed |
| Read note | Select **Read the note** | Note text appears and library becomes available | Passed |
| Library access | Select **Enter the library** after reading note | Library scene appears | Passed |
| Find clue | Select **Inspect the marked book** | Number 0412 is added to inventory | Passed |
| Wrong code | Enter a number other than 0412 | Desk stays locked and a retry message appears | Passed |
| Correct code | Enter 0412 | Desk opens and brass key is added to inventory | Passed |
| Hidden door | Select **Go to the hidden door**, then **Use the brass key** | Door opens and completion message appears | Passed |
| Restart | Select **Play again** | Game returns to the beginning with an empty inventory | Passed |

## Classmate Feedback
A classmate played the prototype and gave positive feedback. The gameplay and puzzle steps were clear, and no problems were reported.

## Changes Based on Testing
No major changes were needed based on the play-test and classmate feedback. The current first-room puzzle flow was kept.

## Testing Summary
All eight listed test cases were reported as passed, and classmate feedback was positive. This testing covers the first-room prototype only, not a complete finished game.
