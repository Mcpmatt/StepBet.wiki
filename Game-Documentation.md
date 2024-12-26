# Game Documentation

Details the implementation of each casino game, including both frontend mechanics and backend integration.

## Blackjack

### Frontend Implementation
* Game interface built with Matter.js
* Hosted on GitHub Pages
* Token betting interface
* Game state management: Each time the game starts, values are initialized from the token value passed through URL parameters

```javascript 
// Starting game board values
var cardsInDeck;

$( document ).ready(function() {
  getCards();
  cardsInDeck = cards;
  //	Get initial tokens from URL parameter instead of LocalStorage
  const urlParams = new URLSearchParams(window.location.search);
  currentChipBalance = parseInt(urlParams.get('tokens')) || 500;
  updateVisibleChipBalances();
  // Initialize cash out button if at welcome/game over screen and params exist
  if (urlParams.get('cloudFunction') && urlParams.get('uid') && 
	($("#welcome").is(":visible") || $("#game-over").is(":visible"))) {
  	enableButton(cashOutButton, () => {
  		if (confirm(`Cash out ${currentChipBalance} tokens?`)) {
			cashOut();
            	}
        });
    } else {
        disableButton(cashOutButton);
    }
});
```

### Backend Integration

* Cash Out Function: Parses data and Cloud Function URL from URL parameters passed through the WebView Widget to be posted back to Firebase.

```javascript
var cashOut = function() {
    // Get the cloud function URL and user ID from URL parameters
    const urlParams = new URLSearchParams(window.location.search);
    const cloudFunctionUrl = urlParams.get('cloudFunction');
    const userId = urlParams.get('uid');
    const finalBalance = currentChipBalance;

    // Disable button during processing to prevent double-clicks
    disableButton(cashOutButton);
    
    Materialize.toast('Attempting cash out...', 2000);
    Materialize.toast(`Amount: ${finalBalance} tokens`, 2000);

    fetch(cloudFunctionUrl, {
        method: 'POST',
        mode: 'cors', // Explicitly set CORS mode
        headers: {
            'Content-Type': 'application/json',
            'Accept': 'application/json'
        },
        body: JSON.stringify({
            uid: userId,
            finalBalance: finalBalance,
	    has_cashed_out: true, //Update Firebase Conditional
	    betsPlaced: betsPlaced,
            totalBetAmount: totalBetAmount
        })
    })
    .then(response => {
        if (!response.ok) {
            return response.text().then(text => {
                Materialize.toast(`Server error: ${text}`, 3000);
                throw new Error(text);
            });
        }
        return response.json();
    })
    .then(data => {
        if (data.success) {
            Materialize.toast('Success! Tokens added to your account.', 2000);
	    currentChipBalance = 0; //Reset Chip Balance upon successful Cash Out
	    // Reset tracking variables
            betsPlaced = 0;
            totalBetAmount = 0;
	    updateVisibleChipBalances();
            setTimeout(() => {
                window.location.href = 'fitness305casino://cash-out-complete';
            }, 2000);
        }
    })
    .catch(error => {
        Materialize.toast(`Error: ${error.message}`, 3000);
	enableButton(cashOutButton, cashOut);
    });
};

```

### Custom Actions

[Screenshots/code of custom actions in FlutterFlow]

### Plinko
### Frontend Implementation

* Physics-based gameplay using Matter.js
* Hosted on GitHub Pages
* Token betting system
* Real-time physics calculations

### Backend Integration

* Similarly to Blackjack, URL parameters provide the token betting amount, amongst other values, and the Cloud Function for Firebase POSTs.

```javascript
<script lang="ts">
  import { onMount } from 'svelte';
  import { balance, isCashingOut, cashOutError, betsPlaced, totalBetAmount } from '$lib/stores/game';  // Import from your store

  let showCashOut = false;

  onMount(() => {
    const urlParams = new URLSearchParams(window.location.search);
    const tokenParam = urlParams.get('tokens');
    if (tokenParam) {
        const parsedBalance = parseInt(tokenParam, 10);
        $balance = parsedBalance;
    }
    // Check if we should show cash out button
    showCashOut = Boolean(urlParams.get('cloudFunction') && urlParams.get('uid'));
  });

  async function handleCashOut() {
    const urlParams = new URLSearchParams(window.location.search);
    const cloudFunctionUrl = urlParams.get('cloudFunction');
    const userId = urlParams.get('uid');

    // Floor the final balance before sending
    const finalBalance = Math.floor($balance);
    const finalBetAmount = Math.floor($totalBetAmount);
    const finalBetsPlaced = Math.floor($betsPlaced);

    if (!cloudFunctionUrl || !userId) {
      $cashOutError = 'Missing required parameters for cash out';
      return;
    }

    $isCashingOut = true;
    $cashOutError = null;

    try {
      const response = await fetch(cloudFunctionUrl, {
        method: 'POST',
        mode: 'cors',
        headers: {
          'Content-Type': 'application/json',
          'Accept': 'application/json'
        },
        body: JSON.stringify({
          uid: userId,
          finalBalance: finalBalance,   // Will always be a whole number
          has_cashed_out_plinko: true,
          betsPlaced: finalBetsPlaced,
          totalBetAmount: finalBetAmount
        })
      });

      if (!response.ok) {
        throw new Error(await response.text());
      }

      const data = await response.json();
      
      if (data.success) {
        $balance = 0;
        window.location.href = 'fitness305casino://cash-out-complete';
      } else {
        throw new Error('Cash out failed');
      }
    } catch (error) {
      $cashOutError = error instanceof Error ? error.message : 'Cash out failed';
    } finally {
      $isCashingOut = false;
    }
  }
```

## Mines
### Frontend Implementation

* Native implementation in FlutterFlow
* Custom actions for game logic
* Direct database integration

### Game Logic
* Each of the following actions control the game logic of Mines

#### Custom Actions

* cashOut:

```javascript
// Automatic FlutterFlow imports
import '/backend/backend.dart';
import '/flutter_flow/flutter_flow_theme.dart';
import '/flutter_flow/flutter_flow_util.dart';
import '/custom_code/actions/index.dart'; // Imports other custom actions
import '/flutter_flow/custom_functions.dart'; // Imports custom functions
import 'package:flutter/material.dart';
// Begin custom action code
// DO NOT REMOVE OR MODIFY THE CODE ABOVE!

Future cashOut() async {
  // Calculate and cast to integer first to get clean number
  //int winAmount = (FFAppState().currentBet * FFAppState().currentMultiplier).round();

  FFAppState().update(() {
    FFAppState().isGameActive = false;
    //FFAppState().currentBet = 0;
    FFAppState().isRevealed = List.filled(25, true);
    //FFAppState().winAmount = winAmount;
  });
}
```

* handleCardTap:

```javascript
// Automatic FlutterFlow imports
import '/backend/backend.dart';
import '/flutter_flow/flutter_flow_theme.dart';
import '/flutter_flow/flutter_flow_util.dart';
import '/custom_code/actions/index.dart'; // Imports other custom actions
import '/flutter_flow/custom_functions.dart'; // Imports custom functions
import 'package:flutter/material.dart';
// Begin custom action code
// DO NOT REMOVE OR MODIFY THE CODE ABOVE!

Future handleCardTap(int position) async {
  if (!FFAppState().isGameActive) {
    return;
  }

  List<bool> newRevealed = List<bool>.from(FFAppState().isRevealed);
  newRevealed[position] = true;

  if (FFAppState().isBomb[position]) {
    FFAppState().update(() {
      FFAppState().isRevealed = List.filled(25, true);
      FFAppState().isGameActive = false;
      //FFAppState().currentBet = 0;
      FFAppState().bombHit = true;
      FFAppState().winAmount = 0;
    });
  } else {
    // First calculate the new multiplier
    double newMultiplier =
        FFAppState().currentMultiplier * FFAppState().multiplierIncrement;

    // Then calculate win amount using the new multiplier
    int winAmount = (FFAppState().currentBet * newMultiplier).round();

    FFAppState().update(() {
      FFAppState().isRevealed = newRevealed;
      FFAppState().currentMultiplier = newMultiplier;
      FFAppState().winAmount = winAmount;
    });
  }
}
```

* initializeGame:

```javascript
// Automatic FlutterFlow imports
import '/backend/backend.dart';
import '/flutter_flow/flutter_flow_theme.dart';
import '/flutter_flow/flutter_flow_util.dart';
import '/custom_code/actions/index.dart'; // Imports other custom actions
import '/flutter_flow/custom_functions.dart'; // Imports custom functions
import 'package:flutter/material.dart';
// Begin custom action code
// DO NOT REMOVE OR MODIFY THE CODE ABOVE!

Future initializeGame() async {
  List<bool> initialBombList = List.filled(25, false);
  List<bool> initialRevealedList = List.filled(25, false);

  FFAppState().update(() {
    FFAppState().isBomb = initialBombList;
    FFAppState().isRevealed = initialRevealedList;
    FFAppState().currentMultiplier = 1.0;
    FFAppState().isGameActive = false;
    FFAppState().currentBet = 0;
    FFAppState().mineCount = 1; // Default to 1 mine
    FFAppState().bombHit = false;
  });
}
```

* makeBet:
 
```javascript
// Automatic FlutterFlow imports
import '/backend/backend.dart';
import '/flutter_flow/flutter_flow_theme.dart';
import '/flutter_flow/flutter_flow_util.dart';
import '/custom_code/actions/index.dart'; // Imports other custom actions
import '/flutter_flow/custom_functions.dart'; // Imports custom functions
import 'package:flutter/material.dart';
// Begin custom action code
// DO NOT REMOVE OR MODIFY THE CODE ABOVE!

import 'dart:math' as math;

Future makeBet(int betAmount, int mineCount) async {
  List<bool> bombList = List.filled(25, false);
  List<int> bombPositions = [];

  while (bombPositions.length < mineCount) {
    int randomPosition = math.Random().nextInt(25);
    if (!bombPositions.contains(randomPosition)) {
      bombPositions.add(randomPosition);
      bombList[randomPosition] = true;
    }
  }

  // New balanced multiplier calculation
  double multiplierIncrement;
  if (mineCount == 24) {
    multiplierIncrement = 50.0; // Extreme risk = extreme reward
  } else {
    // Base multiplier starts very small and scales up with mine count
    // 1 mine: ~1.1x
    // 5 mines: ~1.5x
    // 10 mines: ~2.5x
    // 15 mines: ~5x
    // 20 mines: ~15x
    multiplierIncrement = 1.0 + (mineCount * 0.1) + math.pow(mineCount / 10, 2);
  }

  FFAppState().update(() {
    FFAppState().isBomb = bombList;
    FFAppState().isRevealed = List.filled(25, false);
    FFAppState().currentBet = betAmount;
    FFAppState().multiplierIncrement = multiplierIncrement;
    FFAppState().currentMultiplier = 1.0;
    FFAppState().isGameActive = true;
    FFAppState().mineCount = mineCount;
    FFAppState().bombHit = false; // Reset bombHit at start of new game
  });
}
```
