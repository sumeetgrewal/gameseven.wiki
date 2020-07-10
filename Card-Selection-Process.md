## Card Selection Process

CLIENT Check if you can build a card 
    - Required Resource Cost/Chain Cost? 
    - Need to purchase resource? Does neighbour have and can I afford it? - Need to store other player resource quantities on client

CLIENT Select a card (POST to game/play)

SERVER Receive selected card

SERVER Once all cards received, for each card:
    - Check if card is in hand
    - Validate resource/chain cost of building
    - Validate purchase request if applicable

SERVER Execute purchase/build 

SERVER Send players object to all clients

SERVER Send each client their own updated state

CLIENT Update state.players and personal game state