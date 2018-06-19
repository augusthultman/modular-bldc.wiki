The idea is to connect multiple cards in parallel to get higher power output.

To get all the cards to sync, there is a communication stackable header on each card.
Suggestion: 
1. Use a standard serial protocol to send commands 
2. check for ack from each slave unit
3. Send a pulse for "activation" of the command, to make sure all are synced.
4. The activation pulse is a separate dedicated pin with hardware interrupt.